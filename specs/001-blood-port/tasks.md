---
description: "Task list for the Blood port of the Scala 3 chapters"
---

# Tasks: Blood port of the Scala 3 chapters

**Input**: Design documents from `specs/001-blood-port/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/test-map.md

**Tests**: required (Constitution II). Each chapter's tests are written from the test map before its code is called done.

**Organization**: by user story. US1 is the spike and blocks US2.

## Format: `[ID] [P?] [Story] Description`

## Phase 1: Setup

- [x] T001 Get the authors' go-ahead, then install the latest Blood release with the official installer after reading it, and record `blood --version` in specs/001-blood-port/research.md (D1)
- [x] T002 Create the package with `blood new` in blood/ and adjust blood/package.blood (library, name `scalaland`, recorded Blood version)
- [x] T003 [P] Add Blood's store and build outputs to .gitignore, after seeing what `blood new` and `blood test` create

## Phase 2: Foundational (syntax questions that block every chapter)

- [x] T004 Answer the open questions in specs/001-blood-port/research.md that need only the toolchain: user `trait`/`impl` syntax (D10), custom `Show` (D3), std random API (D6), whether a refined `type` alias is nominal (D8), integer `max` (D12), file-name and namespace rules (plan.md, Structure Decision), whether a test can observe a trap (D5). Use `blood guide`, `blood map --sig`, `blood show --docs` and throwaway files in the scratchpad; write each answer under "Confirmed"
- [x] T005 Correct specs/001-blood-port/plan.md (structure, names) and specs/001-blood-port/contracts/test-map.md for what T004 found

**Checkpoint**: the mappings the enum chapter needs are confirmed by the compiler.

## Phase 3: User Story 1 - enum chapter, the spike (Priority: P1) 🎯 MVP

**Goal**: `scalaland_scala3_enum` in Blood, file for file, six tests green.

**Independent Test**: `blood test` in blood/ runs the six enums tests and all pass, twice in a row.

- [x] T006 [US1] Write the six tests from contracts/test-map.md (1–6) in blood/enums/Avatar_tests.blood, with a fixed dice layer; they fail to compile until the types exist
- [x] T007 [P] [US1] Port CreatureFeature, CreatureFeatureSet and Death in blood/enums/CreatureFeature.blood
- [x] T008 [P] [US1] Port the DieRoll service with Live and Fixed layers in blood/enums/DieRoll.blood
- [x] T009 [US1] Port Race with generateFeatures in blood/enums/Race.blood (needs T007, T008)
- [x] T010 [US1] Port Profession with climb, weaponAttack, magicAttack in blood/enums/Profession.blood (needs T008)
- [x] T011 [P] [US1] Port MagicalItem and MagicalItemList in blood/enums/MagicalItem.blood (needs T007)
- [x] T012 [US1] Port Avatar with the factory, derived stats, withX and addItem in blood/enums/Avatar.blood
- [x] T013 [US1] Get `blood check`, `blood lint` and `blood test` green for blood/enums/
- [x] T014 [US1] Write the spike's findings into specs/001-blood-port/research.md (Confirmed lines, gap table) and update BLOODLAND_PLAN.md where a mapping turned out different

**Checkpoint**: the spike is done. Feature 002 can start its spike chapter.

## Phase 4: User Story 2 - trait, func and generic chapters (Priority: P2)

**Goal**: the remaining three chapters, 13 tests green.

**Independent Test**: `blood test` runs 19 tests, all pass.

### traits

- [x] T015 [US2] Write tests 7–10 in blood/traits/Avatar_tests.blood
- [x] T016 [P] [US2] Port Stats and Race in blood/traits/Race.blood
- [x] T017 [P] [US2] Port Profession in blood/traits/Profession.blood
- [x] T018 [US2] Port Avatar with attackDamage in blood/traits/Avatar.blood and get the chapter green

### func

- [x] T019 [US2] Write tests 11–15 in blood/func/Avatar_tests.blood
- [x] T020 [US2] Port Strength, Wisdom, Charisma and Hitpoints as distinct types in blood/func/OpaqueTypes.blood
- [x] T021 [US2] Port the BattleSystem service with its default and Brutal layers, and Avatar with attack and fresh, in blood/func/Avatar.blood, and get the chapter green

### generic

- [x] T022 [US2] Write tests 16–19 in blood/generic/Avatar_tests.blood
- [x] T023 [P] [US2] Port Ability and perform in blood/generic/Ability.blood, as the nearest honest form
- [x] T024 [P] [US2] Port the Attackable trait and its integer instance in blood/generic/Attackable.blood
- [x] T025 [US2] Port Avatar, its Attackable instance and the generic attack in blood/generic/Avatar.blood and get the chapter green

**Checkpoint**: 19 of 19.

## Phase 5: User Story 3 - what did not translate (Priority: P3)

- [x] T026 [US3] Go through blood/ and make every deviation carry `// Scala: ...` and every gap `// GAP: ...`, matching the gap table in specs/001-blood-port/research.md one to one
- [x] T027 [US3] Add a "Blood" section to README.md: one Scala 3 / Blood side-by-side example, the namespace mapping, how to run the tests, the gap list

## Phase 6: User Story 4 - CI (Priority: P3)

- [x] T028 [US4] Add .github/workflows/blood.yml: path filter on blood/**, install the recorded Blood version with checksum verification, run `blood check`, `blood lint`, `blood test`
- [x] T029 [US4] Confirm that no existing workflow file, build.sbt, project/ or src/ file changed (`git diff --stat master`), and that `sbt test` still reports 37 green

## Phase 7: Polish

- [ ] T030 [P] Run the tests twice and time them against SC-005 and SC-006; note the figures in specs/001-blood-port/quickstart.md
- [x] T031 Check specs/001-blood-port/quickstart.md by following it from a clean shell
- [ ] T032 Re-sync BLOODLAND_PLAN.md with the finished state

## Status (2026-12-31)

- T001–T028 done. 19 of 19 tests green; `blood check` and `blood lint` clean.
- T028: `.github/workflows/blood.yml` is written but has never run, because nothing is pushed.
- T029 done: `git diff master` is empty for `build.sbt`, `project/`, `src/` and the three existing workflows, and `sbt test` reports 37 succeeded.
- T030 partly done: two consecutive runs give 19 of 19, and a fully cached `blood test --all-reaching` takes 0.25 s. A cold run was not timed.
- T031 done for the run steps: `blood test`, `blood check` and `blood lint` pass from an empty environment with only `~/.blood/bin` added to PATH. The install step was run once, from a downloaded copy of the installer.
- T032 is kept current as part of each commit.

## Dependencies & Execution Order

- Setup → Foundational → US1 → US2 → US3. US4 can start once US1 is green.
- Within US2 the three chapters are independent of each other, but are done in the order traits, func, generic so each can reuse what the previous one confirmed.
- T001 is the only task that needs a person: installing a toolchain from the network.

## Implementation Strategy

MVP is US1. Stop there, write the findings down, and only then plan the details of US2: the spike exists to change this list.
