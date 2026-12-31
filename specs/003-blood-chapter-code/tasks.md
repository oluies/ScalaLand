---
description: "Task list for Blood code for chapters with no Scala original"
---

# Tasks: Blood code for chapters with no Scala original

**Input**: Design documents from `specs/003-blood-chapter-code/`

**Prerequisites**: plan.md, spec.md, research.md; the chapter order (feature 002, T011), decided 2026-12-31.

**Tests**: required (Constitution II, the rule for code with no Scala original).

## Format: `[ID] [P?] [Story] Description`

## Phase 1: Setup

- [x] T001 Confirm with the compiler the constructs the units need and record them in specs/003-blood-chapter-code/research.md

## Phase 2: User Story 1 - chapters can quote tested code (Priority: P1) 🎯 MVP

**Independent Test**: `blood test` in blood/ passes, and the book's listing gate resolves a marker into each unit.

- [x] T002 [P] [US1] Write blood/basics/basics.blood and blood/basics/basics_tests.blood (chapter 2: expressions, `match`, loops, text, tuples)
- [x] T003 [P] [US1] Write blood/ownership/ownership.blood and blood/ownership/ownership_tests.blood (chapter 3: borrow, `mut`, `move`, `clone`)
- [x] T004 [P] [US1] Write blood/collections/collections.blood and blood/collections/collections_tests.blood (chapter 9: `Vec`, `Map`, closures)
- [x] T005 [P] [US1] Write blood/testing/testing.blood and blood/testing/testing_tests.blood (chapter 10: chosen layers, seeds, drawn input)
- [x] T005b [P] [US1] Write blood/intro/hello.blood with its tests (chapter 1: what `blood new` writes)
- [x] T006 [US1] Get `blood check`, `blood lint` and `blood test` green for the whole package, with every line at most 72 columns
- [x] T007 [US1] Check that every public function in the five units is called from a test, and that each claim the finished chapters make about this code has a test. Done 2026-12-31 against the eleven written chapters: 22 public functions (2 intro, 7 basics, 4 ownership, 8 collections, 1 testing) and one layer, all called from tests; the test of `hello` asserts on the captured output
- [x] T008 [US1] Confirm from the book repository that a listing marker into each unit resolves. Done: the book's listing gate passes, including markers into all five units

## Phase 3: User Story 2 - ported code and book code can be told apart (Priority: P2)

- [x] T009 [US2] Extend the namespace table in README.md with the five units, the chapter each serves, and that they have no Scala counterpart; correct the test count there

## Phase 4: Polish

- [x] T010 Confirm feature 001 is untouched: 19 tests in its four directories (6, 4, 5, 4), same files as before
- [ ] T011 If a chapter turns out to need an example that is not here, add it to the unit of that chapter with a test, never by hand in the book

## Dependencies & Execution Order

- T001 → T002–T005 (independent of each other) → T006 → T007–T010.
- T007 and T008 finish only when the chapters that use the units are written (feature 002).
