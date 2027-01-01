# Knowledge: Records

## Documents

| Document                   | Purpose                                                                                                                     |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| [overview.md](overview.md) | Overview of `@art-js/records`: records and fields summarised separately, use cases with fixture ids, flow, and dependencies |

## Design Documents

| Document                                                   | Purpose                                                                                                                                                                                                                        |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [design/records.md](design/records.md)                     | Records design: consumer API, complete usage recipes, contracts, fidelity, and limitations                                                                                                                                     |
| [design/fields.md](design/fields.md)                       | Fields design: set/read surface, the copy-on-write repair flow and its two helpers (`getObscuredFields`, `renameObscuredField`), automatic form, field forms, and the field-name contract                                      |
| [design/integration-tests.md](design/integration-tests.md) | Fixture-driven integration-test suite: case anatomy, runner behavior, and operating instructions                                                                                                                               |
| [design/helpers.md](design/helpers.md)                     | Helpers design/spec: standalone pure readers and writers over returned markdown — outcome contract, scalar/list/key:value/heading grammars, sentinel composition, writers and round-trip properties, conformance gates (0.3.0) |

## Architecture Decision Records

| Document                           | Purpose                                                                                                                                                                                                                                                                                       |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [adr/records.art](adr/records.art) | Records design decisions: provider shape, collection type, unified handle, injected codec, placement, save fidelity                                                                                                                                                                           |
| [adr/fields.art](adr/fields.art)   | Field decisions: naming, index resolution, rename, automatic form, the string-write route, the read model, and the copy-on-write repair flow (`__section` snapshot, `getObscuredFields`, `renameObscuredField`, `replaceRecordSection`)                                                       |
| [adr/helpers.art](adr/helpers.art) | Helper decisions: standalone helpers with the records core frozen, markdown-string route scoped to record-shaped values, additive packaging in `@art-js/records`, tagged outcomes and per-item collection (Proposed, pending Gate 0 spike), consumer-owned vocabularies, typed layer deferred |
