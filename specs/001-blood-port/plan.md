# Implementation Plan: Blood port of the Scala 3 chapters

**Branch**: `session/brazen-dunlin-42l7` (feature `001-blood-port`) | **Date**: 2026-12-31 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/001-blood-port/spec.md`

## Summary

Port `scalaland_scala3_enum`, `_trait`, `_func` and `_generic` (about 350 lines and
19 tests) to Blood under `blood/`, file for file. The enum chapter is a spike that
confirms the real syntax; its findings are written into [research.md](research.md)
before the other three chapters start. A separate CI job checks the Blood code.

## Technical Context

**Language/Version**: Blood, latest release of `anomalyco/blood` at install time (v0.0.28 on 2026-12-31), pinned as `toolchain: "0.0.28"` in `blood/package.blood`. Scala 3.9.0 side is read-only.

**Primary Dependencies**: Blood `std` only. No packages expected.

**Storage**: N/A

**Testing**: `blood test`, tests in `*_tests.blood` next to the code. Scala side keeps ScalaTest.

**Target Platform**: macOS 15+ arm64 for local work, Linux x86-64 (`ubuntu-latest`) in CI. Both need Clang 16+.

**Project Type**: library (no `main`), one package with four namespaces.

**Performance Goals**: all Blood tests in under one minute (SC-005).

**Constraints**: no change to sbt build, Scala sources or existing workflows (FR-014). Toolchain install needs the authors' go-ahead. Blood is pre-alpha with no backward compatibility.

**Scale/Scope**: 14 Scala source files, 19 tests, about 350 lines.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | How |
|---|---|---|
| I. Close to the Scala 3 source | Pass | Same file names, type names and order; deviations commented |
| II. One Blood test per ScalaTest case | Pass | 19 tests mapped in [contracts/test-map.md](contracts/test-map.md) |
| III. Name every gap | Pass | Gap list in research.md, mirrored by `// GAP:` comments and the README |
| IV. Verify before asserting | Pass | research.md separates "Documented" from "Confirmed"; every decision has a Confirmed line checked against Blood 0.0.28, except CI (D13), which has not run |
| V. Every listing compiles | N/A here | Belongs to feature 002; this feature supplies the tested code |
| VI. Swedish prose source | N/A here | |
| VII. Record the Blood version | Pass | Recorded in the package; CI installs exactly that version |
| VIII. Scala build untouched | Pass | Only new files, a new workflow file and a README section |

No violations; Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
specs/001-blood-port/
├── plan.md
├── research.md          # mappings: documented vs. confirmed, and the gap list
├── data-model.md        # types per chapter
├── quickstart.md        # install, run, add a chapter
├── contracts/
│   └── test-map.md      # the 19 ScalaTest cases and their Blood tests
└── tasks.md
```

### Source Code (repository root)

```text
blood/
├── package.blood                 # package manifest, Blood version
├── enums/                        # scalaland_scala3_enum   (namespace scalaland.enums)
│   ├── Avatar.blood
│   ├── CreatureFeature.blood
│   ├── DieRoll.blood
│   ├── MagicalItem.blood
│   ├── Profession.blood
│   ├── Race.blood
│   └── Avatar_tests.blood
├── traits/                       # scalaland_scala3_trait  (namespace scalaland.traits)
│   ├── Avatar.blood
│   ├── Profession.blood
│   ├── Race.blood
│   └── Avatar_tests.blood
├── func/                         # scalaland_scala3_func   (namespace scalaland.func)
│   ├── Avatar.blood
│   ├── OpaqueTypes.blood
│   └── Avatar_tests.blood
└── generic/                      # scalaland_scala3_generic (namespace scalaland.generic)
    ├── Ability.blood
    ├── Attackable.blood
    ├── Avatar.blood
    └── Avatar_tests.blood
.github/workflows/blood.yml       # new, separate job
README.md                         # new section only
```

**Structure Decision**: one Blood package under `blood/`, one directory and
namespace per chapter. `enum` and `trait` are keywords, so those two namespaces are
plural (`enums`, `traits`); the other two keep their Scala suffix. The spike confirmed that Blood accepts
UpperCamel file names and that a directory need not match its namespace
(`other/B.blood` holding `namespace spike.elsewhere` compiled in the scratch
project). Code is wrapped at 72 columns, because the book quotes it (with comments
stripped) and a Kindle cannot scroll sideways; comments are wrapped at the same
width only for consistency; a signature may break
before `needs`, `fails` and `requires`.

## Phases

1. **Spike (US1)**: install Blood, create the package, port the enum chapter, six
   tests green. Fill the "confirmed" column of research.md and correct this plan.
2. **Remaining chapters (US2)**: traits, func, generic, in that order, each green
   before the next.
3. **Gaps and README (US3)**: gap comments, gap list, side-by-side example.
4. **CI (US4)**: `blood.yml` running `blood check`, `blood lint`, `blood test`.

## Complexity Tracking

No violations.
