# Consumer Feedback

**Purpose:** Consolidated, unambiguous record of consumer feedback on `@art-js/records` (and adjacent `@art-md/*`, `@art-lib/fs-records` scope), the proposals it produced, the critiques of those proposals, and the consuming architects' replies. This document is the **evidence layer**: what consumers asked for, what they do today, and what was claimed. Decisions live in [`../libs/records/knowledge/adr/helpers.art`](../libs/records/knowledge/adr/helpers.art); the normative helper contract lives in [`../libs/records/knowledge/design/helpers.md`](../libs/records/knowledge/design/helpers.md).

**Status:** Reconsolidated. Supersedes the intermediate feedback documents (`consumer-feedback-helper-analysis.md`, `consumer-feedback-typed-records-analysis.md`, `consumer-feedback-helper-analysis-critique.md`, `consumer-feedback-typed-records-analysis-critique.md`, `consumer-feedback-summary.md`), which are deleted in the same change; git history retains them. Original digest items are preserved under their original numbering in §3 and §8 so earlier references stay resolvable.

**Consumers:** Art Works (Workspace CLI) and Project Management (Commons indexer spike). Replying architects: `peer-architect` (Commons spike side) and `art-works-architect`, by envelope (§7).

## 1. Adoption baseline (original item 1)

Production adoption works through the published facade. The Workspace CLI reads and writes all record kinds (repository, namespace, package, project, checkout) through `@art-js/records@0.2.1` on `@art-md/codec@0.0.7`, shipped as `@art-works/workspace-cli@0.3.4`: create, field update in place, and save round-trip markdown files cleanly across 359 tests. The Commons spike (step 1 of iteration `adopt-art-md-record-parser`, no porting yet) likewise parses in-memory record text with the same versions. Proven loaders in the Art Works checkout, under `cli/workspace/src/private/resources/`: `repository/loadRepositoryRecords.ts`, `namespace/loadNamespaceRecords.ts`, `package/loadPackageRecords.ts`, `project/loadProjectRecords.ts`, `checkout/loadCheckoutRecords.ts`, and the write path `checkout/upsertCheckoutRecord.ts`; adoption commit `bb1894d`, release `87a373e`.

Both consumers reached behavioural equivalence only by retaining local helpers on top of the facade. The actionable baseline both consumers agree on: additions must be **additive around the existing accessors, not a breaking replacement**, and adapters should become thin wiring, not re-implementations.

**Sources:** Art Works (Workspace CLI); Project Management (Commons spike).

## 2. Evidence oracles — exactly what was measured, and its limits

The two consumers' equivalence evidence rests on **different routes and different oracles**. Conflating them was the main source of ambiguity in the intermediate documents; they are kept separate here and must stay separate in the conformance gates of [`design/helpers.md`](../libs/records/knowledge/design/helpers.md).

### 2.1 Commons oracle (62 fields)

- Route measured: `getFieldMarkdownByLabel` **plus the retained consumer helpers** `parseScalar`, `parseListItem`, `readList`, `readBoolean`, `toBool`. The 62/62 exact-match result belongs to that combination — **not** to any proposed upstream helper, which has never been measured against the corpus.
- Oracle: _both_ current Commons parsers (the two-parser oracle is part of the evidence and must not be compressed to one parser).
- The text-accessor route (`getFieldText`) scored 61/62 against the same oracle because it strips mid-text inline backticks; only whole-value backtick stripping matched 62/62.
- The corpus values and parser sources are **not reproduced in this repository**; they live with the spike, recorded in `checkouts/management/_backlog/3-now/plan-refine-indexer-and-update-registry/plan.md` (Management `b4a91b4`), whose Phase 4 gap table is the conformance fixture source for any helper release.
- **Expiry:** the measured route depends on the `…ByLabel` accessors, which `plan-obscured-field-repair` (READY, "Replace the unreleased label-addressed surface with a copy-on-write repair flow") is scheduled to remove. The 62/62 evidence therefore expires with that API and must be re-measured through the surviving `getFieldMarkdown(name)` route before the accessors are removed (see the gating decision in §7).

### 2.2 Art Works oracle (loader migration)

- Route in production today: `getFieldText`. The loaders were migrated in `bb1894d` from local `readValue` helpers to the proxy + `getFieldText` route with tests unchanged; Art Works does not use `getFieldMarkdownByLabel`.
- Exact equivalence through a future markdown-route helper is **unattainable by design** for fields whose values contain mid-text backticks: the text route strips them, the markdown route preserves them. Any migration of a field from `getFieldText` to a markdown-route helper is a deliberate, per-field delta that must be named and reviewed — not a regression and not exact equivalence.
- Art Works never calls `@art-md/parser` directly (codec + primitives types only), so parser-level surfaces remain unverified from that side. Absence of a report is not confirmation (original item 12, §8).

### 2.3 Shared limits

- No measurement exists of any _proposed_ helper (`toScalar`, `toList`, `toKeyValueList`, sentinel reader, writers) against either oracle.
- No writer round-trip evidence exists at all; writers were predictions in the analysis.
- There is no evidence in the intermediate documents that the consumers' helpers are pure string functions; the Management plan names them, their source is not quoted in this repository.

## 3. Requested capabilities (original items 2–9)

| Item | Request                                                                                                                                                                                   | Source(s)          |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| 2    | Scalar reader (markdown in): strip only whole-value backticks, preserve mid-text backticks — the 62/62 route — so each consumer stops reimplementing `parseScalar`                        | Commons; Art Works |
| 3    | List reader: CRLF-aware raw-block splitting plus item parsing (`parseListItem` equivalent), including empty `''` → `[]`                                                                   | Commons; Art Works |
| 4    | `readList` equivalent: `{key, value}` items with faithful reconstruction for write-back. `getFieldValue` returns one `list` construct (`Construct[]`) with no key:value semantics         | Commons; Art Works |
| 5    | Boolean and number readers over the string-only facade values, with explicit consumer-chosen coercion; accepted spellings and failure behaviour to be defined                             | Commons; Art Works |
| 6    | Heading parser: whole `Kind: Name` heading → `{kind, name}`. `extract()` returns every section, `record.name` is the whole heading, kind routing is consumer-side in both consumers today | Commons; Art Works |
| 7    | Sentinel/null mapping in the helper suite including the `\-` unescape. Open at request time: built-in default vocabulary vs consumer-supplied mapping                                     | Commons            |
| 8    | Composable validators wired around the readers (required, enum, item-shape) failing with field context consumers can map to their diagnostics                                             | Commons            |
| 9    | Packaging/naming decision (producer's call): additions to `@art-js/records` vs sibling helper package (and, for any part, `@art-md/constructs` scope)                                     | Both               |

Off-facade requests (original items 10–12) and the reply process (item 13) are routed in §8; they are not helper work.

## 4. What each consumer does today (local semantics, verbatim substance)

### 4.1 Commons (retained local helpers on top of the facade)

- `parseScalar`: whole-value backtick strip only, over the markdown accessor.
- Sentinel mapping: `—`/`-`/`none` → null; `None.` stays a string; `\-` is unescaped to a literal hyphen (it does _not_ become the `-` sentinel).
- `readBoolean`/`toBool`: case-insensitive coercion.
- `parseListItem` plus CRLF-aware splitting and item-prefix stripping; empty `''` → `[]`.
- `readList`: key:value reconstruction local to Commons.
- Local heading `Kind: Name` split.
- Release requirement: missing field, empty list, sentinel-null, and invalid boolean are **four separately depended-on outcomes** — missing → `undefined`, empty list → `[]`, sentinel → null, invalid boolean stays a string for findings.

### 4.2 Art Works (Workspace CLI loaders today)

- Reads strings with `getFieldText` (post-`bb1894d`), splits blocks, strips item prefixes, routes kind by splitting `record.name` — hand-stripping `"Kind: "` in five loaders.
- Loaders skip bad/empty lines **per item**; a missing list is treated as `[]`.
- All-string fields: boolean/number readers are unused here.
- Write side hand-builds strings; the CLI keeps a local rule ("tolerate backticked values on read, write non-backticked or deliberately backticked") in its own parking lot.
- Depends on **absent** (→ omit optional field) vs **empty** (→ default/warn) being distinct; collapsing them changes behaviour.

## 5. Consumer policy divergences — not library decisions

These disagreements are between the consumers' _local policies_. A helper contract that bakes in either side recreates duplication under a shared name; the contract must return enough information for each consumer to apply its own policy (§6, ADR decision 5 in [`adr/helpers.art`](../libs/records/knowledge/adr/helpers.art)).

| Question                | Commons policy today                                    | Art Works policy today                               |
| ----------------------- | ------------------------------------------------------- | ---------------------------------------------------- |
| Scalar read route       | Markdown route (62/62)                                  | Text route `getFieldText` (lossy, production-proven) |
| Missing list field      | Distinguishable from empty (`undefined` vs `[]`)        | Treated as `[]`                                      |
| Bad list item           | Surfaced as a finding with context; valid siblings kept | Skipped per item; valid siblings kept                |
| Invalid boolean         | Stays a string for findings                             | Unused (all-string fields)                           |
| Missing vs empty scalar | Must stay distinct                                      | Must stay distinct (omit vs default/warn)            |

## 6. Proposals considered (candidate shape — not decisions)

**Helper suite analysis (author: `art-js-architect`).** The feedback asks for a consumer-side conversion layer over the markdown (secondarily text) values the facade already returns: pure helpers turning a returned markdown string into scalar/boolean/number/list/key:value/heading and back to markdown for writing. It explicitly does **not** ask the records core to change what the default accessor, `getFieldMarkdown`, `getFieldText`, or `getFieldValue` return, and proposes no new `ArtRecord` members — standalone exported helpers, following the `getObscuredFields`/`renameObscuredField` precedent. Candidate readers: `toScalar`, `toBoolean`, `toNumber`, `toList(markdown, itemReader)`, `toKeyValueList`, `parseHeading`, sentinel reader. Candidate writers: `toMarkdownScalar`, `toMarkdownText`, `toListMarkdown`, `toKeyValueListMarkdown`, `toHeading`. Readers return `undefined` for "cannot convert" (never throw); lists are all-or-nothing; writers sequenced second. Deliberately not standardised: sentinel vocabularies and boolean spellings beyond defaults, enum sets, required/item-shape rules, diagnostics formats, kind taxonomies, nested list semantics. Packaging: additive exports from `@art-js/records`, sibling package only as fallback.

**Critique of the helper analysis — verdict: adopt with amendments.** Direction upheld (standalone pure helpers, markdown route, core untouched, composition over combinatorial API, deferred vocabularies). Blocking amendments: H-1 input route asserted not analysed (markdown string vs `getFieldValue()` constructs never compared; records has no runtime `@art-md/codec` dependency); H-2 `toScalar` as specified cannot be a pure string function claiming general code-span stripping; H-3 62/62 misattributed (belongs to ByLabel + retained helpers; ByLabel scheduled for removal); H-4 `undefined` conflates missing/empty/invalid/sentinel-null — needs a tagged result; H-5 all-or-nothing lists discard valid items and diagnostics; H-6 writer safety underspecified (fence construction, escape asymmetry, newline in items); H-7 reserved-name counts stale (15 reserved in `constants.ts` today incl. the five `…ByLabel` twins, 10 in `fields.md` and after repair; free-function adapters cost zero reserved names regardless); H-8 examples did not type-check (`ArtRecord` index signature is `unknown`; read via `getFieldMarkdown`). Counterexample set retained in the design doc's conformance tables.

**Resolution pointers:** every H-item is resolved in [`design/helpers.md`](../libs/records/knowledge/design/helpers.md) (normative contract, §9) per ADR decisions 1–5 in [`adr/helpers.art`](../libs/records/knowledge/adr/helpers.art). The reply classification in §7 records which flags were already decided by the proposal, which were genuine spec pins, and which were consumer policy (§5).

## 7. Architects' replies to the helper proposal (envelopes, helpers scope only)

Both replies endorse the scope/packaging shape (standalone pure helpers in `@art-js/records`, additive `0.3.0`, no accessor behaviour change, vocabularies consumer-owned). "Red" in both replies means _must be pinned before planning_, not _direction rejected_.

**`peer-architect` (Commons spike side).** Red: H-3 accessor expiry — do not expire `getFieldMarkdownByLabel` until shipped helpers are re-measured through `getFieldMarkdown(name)` at exact equivalence; re-measurement is a gating step. H-1 input route — markdown-string as the primary route per helper with case tables; constructs (one `list` construct, same item strings, no kv semantics) and text accessors (lose whole-vs-mid-text backtick distinction) are not equivalent routes. H-4 result contract — tagged result required; invalid carries the raw value, never throws by default. Yellow: H-2 pin `toScalar` grammar for record-shaped values only (single-line, variable-length fence wrapping the whole trimmed value, padding/escape rules; invalid outside it); H-5 per-item outcomes or `{onInvalid:'collect'}` (nested lists → invalid in v1 correct, no flattening); H-6 writer round-trip tables pinned before freezing (backticks in content, newline rejection, escape pair limited to `\-`); `toNumber` opt-in only (`0.1.0` stays a string), never a scalar default; boolean/sentinel defaults as proposed are fine, overrides consumer-owned.

**`art-works-architect` (Workspace CLI).** Red: scalar contract — pin `toScalar` grammar with case table and state explicitly how it relates to `getFieldText` (two readers disagreeing by route is a blocking ambiguity); missing/empty/invalid tagged result (blocking, agreed); evidence re-measurement (blocking — their oracle is the `bb1894d` migration, per §2.2); list failure policy + writer round-trip case tables before planning (our loaders skip per-item and treat missing list as `[]`; writers must round-trip value-with-backticks/pipes through `getFieldMarkdown` → `toScalar`). Yellow: `parseHeading` welcome, split on first `": "` only; sentinel mapping consumer-configured is the right call, compose with presence checks; constructs route only with proven key:value case tables; `toBoolean`/`toNumber` unused here, no objection; diagnostics/kind taxonomies/nested lists consumer-owned, agreed.

## 8. Routing of non-helper items (original items 10–13)

| Item | Substance                                                                                                                                    | Route                                                                                                                                                                                                                                                                            |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 10   | `create()` does not mkdir parent directories; `FSRecordFile` construction hand-rolled, no exported helper in `@art-lib/fs-records@0.0.4`     | **Art Lib**, not Art JS/MD. Source: Art Works                                                                                                                                                                                                                                    |
| 11   | Discovery `gitignore: true` drops gitignored files; gitignored record directories need `gitignore: false` — consumers must know to configure | **Art Lib** (`@art-lib/fs-records`). Source: Art Works                                                                                                                                                                                                                           |
| 12   | Art Works never calls `@art-md/parser` directly; parser-level surfaces unverified from that side                                             | Recorded as an evidence limit (§2.2). Source: Art Works                                                                                                                                                                                                                          |
| 13   | Reply requested: adoption plan, priorities, deliberate non-standardisation; spike gap table to be shared with drift flagged early            | Processed: helper enquiries sent by envelope to `art-works-architext` and `commons-architect` (helpers scope, short red/yellow flags requested); replies recorded in §7; authoring architect (`art-js-architect`) notified with the summary pointer. Sources: Commons; Art Works |

## 9. Typed records layer — deferred, with its open decisions preserved

A second analysis proposed a typed layer inside `@art-js/records`: consumer-owned TypeScript `Structure` instances + `defineStructure` factory + `createTypedRecord(record, structure)` returning a typed view whose per-field getters/setters bake in the helpers, validation returned as issues (field name, label, code, raw markdown) for consumers to map to their diagnostics, phased 0 = helpers, 1 = read-only view, 2 = validation/writes, 3 = grouped types, 4 = `.art` derivation + module-scope resolution under the Art Modules milestone. Its critique also returned **adopt with amendments** (T-1…T-9), notably: T-1 the label-mapping diagnosis was factually wrong — `labelToName` derives `packageManager`/`packageFile` correctly from `PackageManager`/`PackageFile`; the real asymmetry is `nameToLabel` on _write_ (`Package Manager:`), and `License.Short` derives `licenseShort` but is not a field at all (no colon); T-2 package home is an open Art Modules milestone decision, not settled; T-3 the TypeScript DSL needs a prototype and a `.art` mapping table; T-4 the conformance-fixture mitigation needs extraction machinery and two-way coverage; T-5/T-6 the shared result contract, `undefined`-setter and enum rules, and view lifecycle under `replaceRecordSection` (copy-on-write repair) are unspecified; T-7 metadata-collision guard misses `then`/`__proto__`/`Object.prototype` names; T-8 the Repository worked example contradicts the example record; T-9 phasing not executable as written.

**Status: deferred.** The typed layer is out of scope for the helper work; phase 0 of that layer _is_ the helper suite, so the helper contract decisions gate it. The deferral and the seam it must preserve ("structure in, typed view out" — the engine never discovers structures) are recorded as a decision in [`adr/helpers.art`](../libs/records/knowledge/adr/helpers.art). When resumed, T-1…T-9 above are the entry checklist; nothing in this section is a settled design.

## 10. References

- Field contract: [`../libs/records/knowledge/design/fields.md`](../libs/records/knowledge/design/fields.md); records overview: [`../libs/records/knowledge/overview.md`](../libs/records/knowledge/overview.md).
- Decisions: [`../libs/records/knowledge/adr/helpers.art`](../libs/records/knowledge/adr/helpers.art). Normative contract: [`../libs/records/knowledge/design/helpers.md`](../libs/records/knowledge/design/helpers.md).
- Commons spike gap table + 62-field corpus: `checkouts/management/_backlog/3-now/plan-refine-indexer-and-update-registry/plan.md` (Management `b4a91b4`).
- Art Works adoption: commit `bb1894d`, release `87a373e`; loaders under `cli/workspace/src/private/resources/` in the Art Works checkout.
- Accessor-expiry dependency: `plan-obscured-field-repair` (READY); Art Modules milestone: `milestone-art-modules` (DRAFT skeleton).
