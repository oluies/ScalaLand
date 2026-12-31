# Implementation Plan: Blood code for chapters with no Scala original

**Branch**: `session/brazen-dunlin-42l7` (feature `003-blood-chapter-code`) | **Date**: 2026-12-31 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/003-blood-chapter-code/spec.md`

## Summary

The chapter order was decided on 2026-12-31 (`../ScalaBook-bloodland/BLOODLAND_PLAN.md`).
Five of its eleven chapters need Blood code that the four ported packages do not
have: getting started (1), basics (2), ownership (3), collections (9) and tests (10). Each gets a
directory and namespace of its own under `blood/`, with tests, written in Blood's
own naming style.

## Technical Context

**Language/Version**: Blood 0.0.28, the pin of feature 001 (`blood/package.blood`).

**Primary Dependencies**: Blood `std`. The testing unit uses `scalaland.enums.DieRoll` from feature 001.

**Storage**: N/A

**Testing**: `blood test`; tests in `<unit>_tests.blood` beside the code.

**Target Platform**: as feature 001.

**Project Type**: library; five more namespaces in the existing package.

**Performance Goals**: all Blood tests together under one minute (SC-005).

**Constraints**: the four ported directories gain no files (FR-002); lines at most 72 columns (FR-005); the CI job definition does not change (FR-008).

**Scale/Scope**: five units, about 220 lines of code, each with tests.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | How |
|---|---|---|
| I. Close to the Scala 3 source | N/A | There is no Scala source for this code; it uses ScalaLand's world and names (FR-003) |
| II. Tests | Pass | The rule for code with no Scala original: every public function is called from a test, and each claim a chapter makes has a test |
| III. Name every gap | N/A | Nothing is ported here |
| IV. Verify before asserting | Pass | Every construct was compiled before this plan was written; see [research.md](research.md) |
| V. Every listing compiles | Pass | The units are the tested source the book's listings are pulled from |
| VI. Swedish prose source | N/A | |
| VII. Record the Blood version | Pass | Same pin as 001 |
| VIII. Scala build untouched | Pass | Only new files under `blood/`, and the README table |

No violations; Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
specs/003-blood-chapter-code/
├── plan.md
├── research.md      # what the compiler confirmed, and one refusal
└── tasks.md
```

No data model or contracts: the units are small examples with no shared model, and
their interface to the book is the listing-marker contract of feature 002.

### Source Code (repository root)

```text
blood/
├── intro/         # chapter 1   namespace scalaland.intro
│   └── hello.blood          (code and its two tests in one file)
├── basics/        # chapter 2   namespace scalaland.basics
│   ├── basics.blood
│   └── basics_tests.blood
├── ownership/     # chapter 3   namespace scalaland.ownership
│   ├── ownership.blood
│   └── ownership_tests.blood
├── collections/   # chapter 9   namespace scalaland.collections
│   ├── collections.blood
│   └── collections_tests.blood
└── testing/       # chapter 10  namespace scalaland.testing
    ├── testing.blood
    └── testing_tests.blood
```

**Structure Decision**: one directory and namespace per chapter that needs code,
named after the chapter, one source file and one test file each (the intro unit
keeps its tests in the same file, as `blood new` does). Files and functions
are snake_case (FR-010 default); the ported units keep their Scala names. The unit
for chapter 10 is `testing`, since a namespace called `tests` would read like a test
directory.

## Complexity Tracking

No violations.
