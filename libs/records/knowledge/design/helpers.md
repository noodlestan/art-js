# Design: Helpers

**Status:** Spec — ready for planning. This document is the single normative home for the helper suite's names and contracts (the `fields.md` precedent: the design doc is the spec of record, plans derive from it). One decision it rests on — the tagged-outcome contract — is `Proposed` in [`../adr/helpers.art`](../adr/helpers.art) pending the opening prototype spike (Gate 0, [Conformance Gates](#conformance-gates) below); everything else herein is settled. Consumer evidence and oracles: [`../../../../knowledge/feedback/consumer-feedback.md`](../../../../knowledge/feedback/consumer-feedback.md). [fields.md](fields.md) documents the underlying field surface and remains authoritative for everything helpers read through.

**Purpose:** Specify the complete consumer helper suite for `@art-js/records`: pure readers that convert the markdown a record returns into typed values, pure writers that convert typed values back into markdown a consumer can set, the outcome contract both share, and the conformance gates that prove the suite deletes — rather than duplicates — the helpers consumers currently retain locally.

**Scope:** This document owns the standalone helper module exported from `@art-js/records`: scalar, boolean, number, list, key:value-list, heading, and sentinel readers; their writer inverses; and the outcome types. It does not own the record handle surface ([fields.md](fields.md)), the records model ([records.md](records.md)), record semantics or vocabularies of any kind, the typed-records layer (deferred, see Decisions), or filesystem discovery (Art Lib scope). Helpers are specified for **record-shaped field values** — single-field markdown as returned by `getFieldMarkdown` for the scalar, heading, and list fields as authored in records — not arbitrary CommonMark documents.

## Usage

Examples assume a record handle extracted as in [records.md — Usage](records.md#usage) and read through `getFieldMarkdown` (the proxy accessor returns the same markdown). Readers are pure string functions: they accept whatever markdown string the consumer already has and never touch the record.

```ts
import {
  toList,
  toNumber,
  toScalar,
  toKeyValueList,
  parseHeading,
  createSentinelScalarReader,
} from '@art-js/records';

const engines = toList(record.getFieldMarkdown('engines'), toScalar);
// engines.status: 'missing' | 'empty' | 'ok' | 'partial' | 'invalid'

const ports = toList(record.getFieldMarkdown('ports'), toNumber);
// ports.status === 'ok'  ->  ports.items: number[]

const heading = parseHeading(record.name);
// heading.status === 'ok'  ->  heading.value: { kind: string; name: string }

const owner = createSentinelScalarReader(['—', '-', 'none'])(record.getFieldMarkdown('owner'));
// owner.status === 'ok'  ->  owner.value: string | null  (null = sentinel)
```

Reading through `getFieldText` is a different, lossy route and stays available unchanged for fields whose consumers want text semantics; helpers deliberately do not read through it. Per field, a consumer uses exactly one route — mixing `getFieldText` and markdown-route helpers on the same field is a migration decision, not a composition (see [Conformance Gates](#conformance-gates), Gate 2).

## Outcome Contract

Readers never throw for unconvertible values and never collapse distinct situations into one `undefined`. Every scalar-style reader returns:

```ts
export type Outcome<T> =
  | { status: 'missing' } // input was undefined — the field is absent
  | { status: 'empty' } // input was present but empty (see per-helper definition)
  | { status: 'invalid'; raw: string } // present, unconvertible; raw is the original input
  | { status: 'ok'; value: T };
```

`invalid` always carries the original input unchanged, so consumers can keep the raw text (for example an invalid boolean kept as a string for findings) without a second read. List readers return the list-specific contract in [List Readers](#list-readers). Sentinel-null is a distinct composed outcome — `ok` with value `null` from the sentinel reader — never `missing` or `empty`.

## Scalar Readers

All scalar readers accept `string | undefined` markdown and first apply the scalar grammar below (via `toScalar` internally for `toBoolean`/`toNumber`); `missing` and `empty` propagate unchanged.

### `toScalar(markdown) → Outcome<string>`

A code-span stripper for record-shaped, single-line values — not a general markdown-to-text conversion. Markup that is not a whole-value code span is preserved verbatim (emphasis markers, mid-text backticks, multiple spans).

1. Input `undefined` → `missing`. Input whose trimmed form is empty → `empty`.
2. Let `trimmed` be the input with leading/trailing whitespace removed. If `trimmed` contains a line break (`\n` or `\r`) → `invalid` with the original input as `raw`. (A multi-line code span is therefore `invalid`: record scalars are single-line by scope.)
3. Whole-value code span: if `trimmed` starts with a run of `N ≥ 1` backticks and ends with a run of exactly `N` backticks, and the content between them contains no run of `N` backticks, the value is that content — with one leading and one trailing space removed when both are present and the content is not all spaces (the CommonMark padding rule, scoped). An empty content (input consisting of two identical fences, minimum ` `` `) yields `ok` with value `''`.
4. Otherwise the value is `trimmed` unchanged. This includes mid-text backticks, multiple spans, escaped backticks (a leading `\` means no span opens), and tilde fences (not recognised; backtick fences only).

| Input                                 | Result                                                                                                  |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `` `art-js` ``                        | `ok` `'art-js'`                                                                                         |
| ` `a`b` ` (double fence)              | `ok` ``'a`b'``                                                                                          |
| `` `a` and `b` ``                     | `ok` ``'`a` and `b`'`` (preserved)                                                                      |
| `_a_`                                 | `ok` `'_a_'` (preserved; not a scalar reader in the text sense)                                         |
| `` `a``b` `` malformed run            | `invalid` is **not** produced — falls through to rule 4 as literal text, unless a line break is present |
| `` `a\nb` `` (line break inside span) | `invalid` (rule 2, by scope)                                                                            |
| fenced code block, multi-line         | `invalid` (rule 2)                                                                                      |
| `` \`x\` `` (escaped)                 | `ok` ``'\`x\`'`` unchanged (no general unescape in v1)                                                  |
| `''` / whitespace only                | `empty`                                                                                                 |
| `undefined`                           | `missing`                                                                                               |

### `toBoolean(markdown) → Outcome<boolean>` and `createBooleanReader(options)`

Default accepted spellings, matched against the `toScalar` value exactly, case-insensitively: `true` and `false`. Anything else is `invalid`. Commons' retained `readBoolean`/`toBool` coerce case-insensitively; the default preserves that, and `createBooleanReader({ trueValues?, falseValues?, caseInsensitive? })` (defaults: `['true']`, `['false']`, `true`) returns a reader with consumer-chosen spellings. A value appearing in both sets, or an empty spelling, is a definition error: the factory throws `TypeError` at creation. Reads never throw.

### `toNumber(markdown) → Outcome<number>`

Accepts only a finite decimal matching `-?(0|[1-9][0-9]*)(\.[0-9]+)?([eE][+-]?[0-9]+)?` against the `toScalar` value, converted with `Number(...)`, with `-0` normalised to `0`. Rejected as `invalid`: empty (already `empty`), `NaN`, `Infinity`/`-Infinity`, hex, a leading `+`, leading zeros (`01`), a leading or trailing decimal point, thousand separators, trailing junk, and overflow to infinity (e.g. `1e999`). Version-like scalars (`0.1.0`) are `invalid` by this grammar and stay strings unless a consumer deliberately applies this reader — number conversion is always opt-in per field, never a scalar default.

## List Readers

### `toList(markdown, itemReader) → ListOutcome<T>`

```ts
export type ListOutcome<T> =
  | { status: 'missing' } // input undefined
  | { status: 'empty' } // input present but empty ('' -> [])
  | { status: 'invalid'; raw: string } // unmodelled shape (below); raw = original input
  | { status: 'ok'; items: T[] } // every item converted
  | { status: 'partial'; items: ItemResult<T>[] }; // per-item outcomes, none dropped

export type ItemResult<T> =
  | { index: number; raw: string; status: 'ok'; value: T }
  | { index: number; raw: string; status: 'invalid' | 'empty' };
```

Splitting rules, in order:

1. Input `undefined` → `missing`. Input whose trimmed form is empty → `empty` (this is the `''` → `[]` case; mapping `empty`/`missing` to `[]` in a loader is consumer policy, below).
2. Normalise `CRLF` and `CR` line endings to `LF` **before** splitting.
3. Blank lines (empty after trimming) are ignored and do not affect item indexes.
4. Each remaining line must be a top-level item: `^(?:[-*+]|[0-9]+[.)])(?:\s+(.*))?$` — a `-`, `*`, `+`, or ordered marker, followed by whitespace and the item text, or by end-of-line (empty item text). The item's `raw` is the captured item text; `index` counts items only.
5. Any other non-blank line — a plain-text line, an indented continuation, a nested item — is a shape v1 does not model: the whole result is `invalid` with the original input as `raw`. Nested lists are never flattened. A fenced code block is `invalid` by this rule (its lines are not items), so code content starting with `- ` can never masquerade as items.

Failure policy: item conversion failures never discard sibling items. If every item is `ok`, the result is `ok`; if any item is `invalid` or `empty`, the result is `partial` carrying an `ItemResult` for **every** item — valid items retained with values, failures located by index with their raw item text. (Example: a `Dependencies` block whose `Runtime:` item has an empty value yields `partial` — the `Dev:` items survive with values, the empty item is located, instead of the whole field collapsing to `undefined`.) The item reader is any scalar reader (`toScalar`, `toBoolean`, `toNumber`, `parseHeading`, a sentinel reader, or a consumer function), which is what makes `toList(markdown, toNumber)` and `toList(markdown, toBoolean)` one mechanism instead of a combinatorial API.

### `toKeyValueList(markdown, valueReader) → ListOutcome<{ key: string; value: T }>`

Splits the block by the `toList` rules, then splits each item text on its **first** `:` only, so values may contain colons (`Node: >= 22` → key `Node`, value `>= 22` under `toScalar`). The key is the text before the colon, trimmed; it must be non-empty. The value text after the colon goes to `valueReader` (which trims via the scalar grammar). An item with no colon, an empty key, or an empty value (`Runtime:`) is an `empty`/`invalid` item in a `partial` result — never a silently dropped or whole-field failure. Keys are simple labels in both consumers' corpora; a key containing a colon is out of scope and splits at the first colon by definition.

### `parseHeading(heading) → Outcome<{ kind: string; name: string }>`

Splits the whole heading on the **first** `": "` (colon + single space) only — the authored `Kind: Name` form both consumers hand-split today. The kind is the text before it and must be non-empty and already trimmed (`Repository : Foo` is `invalid`, kind would carry a trailing space); the name is the text after it, trimmed, and must be non-empty. No `": "`, an empty kind, or an empty name → `invalid` with the original heading as `raw`; `undefined` → `missing`; `''` → `empty`. A heading without `": "` is not a `Kind: Name` heading and is never guessed at. `parseHeading` splits and nothing more: it asserts no kind taxonomy.

## Sentinel Reader

`createSentinelScalarReader(sentinels) → (markdown: string | undefined) => Outcome<string | null>` composes over `toScalar`:

1. Propagate `missing`/`empty`/`invalid` from `toScalar` unchanged.
2. If the `ok` value **exactly equals** a configured sentinel (matched on the pre-unescape value), return `ok` with value `null`.
3. Otherwise return `ok` with the value unescaped: every occurrence of `\-` replaced by `-`. This is the only escape/unescape pair in v1 (see Writers), and the ordering is load-bearing: `\-` does not match the `-` sentinel, so it unescapes to the literal string `'-'` instead of becoming null. `None.` does not match a `none` sentinel (exact, case-sensitive matching) and stays the string `'None.'`.

Duplicate or empty sentinel words are definition errors: the factory throws `TypeError` at creation. The sentinel vocabulary itself is consumer-supplied configuration — Commons' `—`/`-`/`none` set is a domain rule, not a library default (ADR decision 5). The sentinel reader composes with presence checks and with `toList` as an item reader; it replaces neither.

## Writers

Writers return markdown suitable for `setFieldMarkdown` or the proxy setter (both parse through the codec and let automatic form choose block vs inline). A writer returns `undefined` for an unrepresentable value — never a throw, never broken markdown — and list writers are all-or-nothing: if any item fails, the whole writer returns `undefined` and the caller sets nothing. Callers must check for `undefined` before setting; that check is what makes a failed encode leave the record untouched.

| Writer                   | Signature                                                                           | Contract                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------ | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `toMarkdownScalar`       | `(value: string) => string \| undefined`                                            | Wraps the value in a code span: fence length = longest backtick run in the value + 1, with one space of padding inside both fences when the value starts or ends with a backtick or a space. Empty value → ` `` ` (two backticks). Value containing a line break → `undefined`. Pipes and other markup characters are safe inside the span. The caller decides wrapping (e.g. per-field `symbol` format) — there is no token-shape heuristic. |
| `toMarkdownText`         | `(value: string) => string \| undefined`                                            | Escaped literal text, deliberately minimal in v1: a value starting with `-` is returned with that hyphen escaped (`\-…`); every other value is returned unchanged. Line break → `undefined`. No other character is escaped — its inverse is the sentinel reader's `\-` unescape and nothing else. For literal text needing more, consumers use `toMarkdownScalar` (symbol safety) or the `setFieldValue` construct route.                     |
| `toMarkdownBoolean`      | `(value: boolean) => string`                                                        | `'true'` / `'false'`. Shares the item-writer slot with list/key:value writers.                                                                                                                                                                                                                                                                                                                                                                |
| `toMarkdownNumber`       | `(value: number) => string \| undefined`                                            | `String(value)` with `-0` normalised to `'0'`; non-finite values → `undefined`.                                                                                                                                                                                                                                                                                                                                                               |
| `toListMarkdown`         | `(items: readonly T[], itemWriter) => string \| undefined`                          | One `- item` line per entry, joined with `\n`, no trailing newline. Empty array → `''`. Any item writer returning `undefined`, or any written item containing a line break, → `undefined` for the whole list.                                                                                                                                                                                                                                 |
| `toKeyValueListMarkdown` | `(items: readonly { key: string; value: T }[], valueWriter) => string \| undefined` | `- Key: value` lines, joined with `\n`. A key that is empty, untrimmed, contains a `:` or a line break, or a value writer returning `undefined` → `undefined` for the whole list. The faithful reconstruction `readList` needs for write-back.                                                                                                                                                                                                |
| `toHeading`              | `(heading: { kind: string; name: string }) => string \| undefined`                  | `Kind: Name`. Kind must be non-empty, trimmed, and contain no `": "`; name must be non-empty, trimmed, and line-break-free; otherwise `undefined`. Inverse of `parseHeading`.                                                                                                                                                                                                                                                                 |

### Round-trip properties (normative)

Records fidelity is structural (whole-document serialisation), not byte-identical, so round-trips are promised at **item level**, per pair:

- `toScalar(toMarkdownScalar(v))` is `ok` with value `v` for every line-break-free `v` — including values containing backticks, pipes, or leading `-`.
- The sentinel scalar reader applied to `toMarkdownText(v)` is `ok` with value `v` for every line-break-free `v` (the `\-` pair) — with any sentinel set that does not contain `v` itself.
- `toList(toListMarkdown(items, w), r)` is `ok` with items equal to the originals whenever `r` inverts `w` per item; likewise `toKeyValueList`/`toKeyValueListMarkdown` and `parseHeading`/`toHeading` for valid headings. Line endings and item markers may be normalised by a round trip; items may not change.

## Worked Consumer Rewrites (illustrative)

Workspace CLI loader (policy: missing list → `[]`, bad items skipped — applied _around_ the outcomes, not baked into helpers):

```ts
const engines = toList(record.getFieldMarkdown('engines'), toScalar);
const engineNames =
  engines.status === 'ok'
    ? engines.items
    : engines.status === 'partial'
      ? engines.items.filter(i => i.status === 'ok').map(i => i.value)
      : engines.status === 'missing' || engines.status === 'empty'
        ? [] // CLI policy: absent/empty list reads as []
        : []; // 'invalid' shape: loader warning path (CLI policy)
```

Commons indexer (policy: partial items become findings; invalid boolean kept as its raw string):

```ts
const deps = toKeyValueList(record.getFieldMarkdown('dependencies'), toScalar);
if (deps.status === 'partial') {
  for (const item of deps.items) {
    if (item.status !== 'ok') findings.push({ index: item.index, raw: item.raw });
  }
}
```

In both rewrites the retained local conversion helpers are deleted; what remains is configuration (which readers, which sentinels) and the consumer's own mapping policy.

## Conformance Gates

The suite is not done when it compiles; it is done when it deletes duplication. Release `0.3.0` (additive on the `0.2.x` line, no existing behaviour change) is gated on:

- **Gate 0 — prototype spike (gates ADR decision 4).** Before implementation iterations proceed, prototype the outcome contract against one Commons-shaped adapter (key:value `partial` → findings) and one CLI-shaped adapter (list loader + one write-back). Metric: the local helpers in those paths are deleted and the remaining consumer code is configuration/policy only, with compiling examples against the shipped `ArtRecord` types (reads via `getFieldMarkdown`, never the `unknown` proxy index). If the metric fails, revise the ADR contract before building the rest.
- **Gate 1 — Commons corpus (gates accessor expiry).** Replay the 62-field corpus through `getFieldMarkdown(name)` plus the shipped helpers, at exact equivalence against both Commons parsers. `plan-obscured-field-repair` must not remove the `…ByLabel` accessors until this gate passes on a shipped release; helper development itself must not depend on `…ByLabel` or `__section`, so it can proceed before or after the repair plan lands.
- **Gate 2 — CLI loaders.** Loader tests pass against the migrated reads; fields intentionally staying on `getFieldText` are untouched, and every field migrated to a markdown-route helper with a text-route delta (mid-text backticks) is named in the delta list reviewed with the consumer. No field mixes routes.
- **Gate 3 — records core untouched.** The existing records test suite and fixtures pass **unmodified**; the reserved-name set is unchanged by this work; the diff is additive exports only. Any change to an existing accessor's behaviour fails the release regardless of helper correctness.

The case tables in this document are the minimum conformance set; fixture ids are assigned by the plan following [`integration-tests.md`](integration-tests.md).

## Non-Goals (v1)

- Typed records / `Structure` views — deferred (ADR decision 6); helpers stay record-agnostic so they can become its phase 0 unchanged.
- General CommonMark parsing (multi-line scalars, tilde/indented fences as spans, emphasis stripping, general escape handling) — out of scope by the record-shaped scoping decision; unmodelled shapes are `invalid`, never guessed.
- Nested/continuation list semantics — `invalid` whole-value in v1 (see List Readers).
- Record-bound adapters (e.g. a `readListField(record, name, reader)` helper) — dropped for v1: pure-string helpers keep working across the copy-on-write repair surface unchanged, and adapters are one-liners at the call site. Revisit only if Gate 0 shows call-site wiring dominating.
- Vocabularies beyond the narrow defaults (boolean `true`/`false`, number grammar): sentinel sets, boolean spellings, enums, required rules, diagnostics, kind taxonomies — consumer-owned (ADR decision 5).
- Any change to existing records behaviour, handle members, or the `…ByLabel` surface (its removal is the repair plan's, gated by Gate 1).

## Decisions

Recorded in [`../adr/helpers.art`](../adr/helpers.art): (1) standalone helpers, core frozen; (2) markdown-string route, record-shaped scope; (3) additive packaging in `@art-js/records`, this document as single normative home; (4) tagged outcomes and per-item collection — **Proposed** pending Gate 0; (5) vocabularies and consumer policy consumer-owned; (6) typed records layer deferred, helpers are its phase 0. Evidence, oracles, and the architects' replies: [`../../../../knowledge/feedback/consumer-feedback.md`](../../../../knowledge/feedback/consumer-feedback.md).
