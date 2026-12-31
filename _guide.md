# Guide: Art JS

> Host and manage the Art JS packages and tools, and their knowledge.

Monorepo containing the Art JS knowledge and library source code.

## Recommended Reading

Agents SHOULD scan these files for relevant clarifications when faced with ambiguity or omissions that may result from missing definitions.

- `_guide.md` — this file: system overview, layout, setup, verification.
- `knowledge/index.md` — repository-level knowledge.

## Repository Layout

```
_records/      — repository, namespace, and license records
knowledge/     — repository-level knowledge
cli/             — CLI packages
libs/            — library packages
tests/           — integration test packages
```

## Projects

| Project         | Guide                           |
| --------------- | ------------------------------- |
| Art JS (root)   | `_guide.md`                     |
| Bin             | `cli/bin/_guide.md`             |
| Dev Server      | `cli/dev-server/_guide.md`      |
| Watcher         | `cli/watcher/_guide.md`         |
| Bundler         | `libs/bundler/_guide.md`        |
| Program         | `libs/program/_guide.md`        |
| Validator       | `libs/validator/_guide.md`      |
| Records         | `libs/records/_guide.md`        |
| Language Server | `cli/language-server/_guide.md` |
| Tools           | `cli/tools/_guide.md`           |
| Records Tests   | `tests/records/_guide.md`       |

## Records Management

Records are co-located with the resources they describe in `_records/` directories:

- **Repository:** `_records/repository.art`
- **Namespace:** `_records/namespace.art`
- **License:** `_records/license.art`

The project record lives on the planning side: `artificials/plan/js/_records/project.art`.

## Knowledge References

This repository maintains knowledge references at:

- `knowledge/index.md` — Repository-level knowledge.
- `libs/records/knowledge/index.md` — Records package knowledge (overview and design).

## Conventions

This repository follows strict conventions.

Read the convention indexes listed below and follow them when planning and executing work.

The following conventions apply to all packages in this repository:

- `./node_modules/@noodlestan/conventions-typescript/art/index.md` — TypeScript conventions.
- `./node_modules/@noodlestan/conventions-unit-tests/art/index.md` — Unit Test conventions.

In case of ambiguity or conflict applying conventions, follow links from the convention indexes to extended convention files and read the examples there for what to follow and what to avoid.

### Roadmapping and Planning Work

Planning artefacts for this repository are maintained in the `artificials` repository at `plan/js/`, with its own `_roadmap/` and `_backlog/`. Do not add planning artefacts to this repository.

## Operating Instructions

### Operating Instructions: Setting Up

**Instructions:**

Run from the repository root (monorepo):

```bash
npm ci # to install dependencies.
```

### Operating Instructions: Verifying Completion

**Instructions:**

Runs automatically on pre-commit hook (from the repository root):

```bash
npm run ci # lint, test and build
npm run peer:check # enforces Noodlestan commons conventions
```
