# Feature Specification: Blood code for chapters with no Scala original

**Feature Branch**: `session/brazen-dunlin-42l7` (feature directory `specs/003-blood-chapter-code`)

**Created**: 2026-12-31

**Status**: In progress. The chapter list was decided on 2026-12-31; see plan.md.

**Input**: User description: "Add feature 003 for chapter code that has no Scala original, with its own test rule, leaving 001 at its 19 tests."

## User Scenarios & Testing *(mandatory)*

Feature 001 ports four Scala 3 packages. The book needs more than that: some chapters
have no Scala 3 sibling package to port from, and need Blood code written for the
book, in the same world of avatars, races and professions. With the decided chapter list those are
getting started, basics, ownership, collections and tests.

### User Story 1 - A chapter that needs code beyond the four packages can quote tested code (Priority: P1)

An author writing, say, the collections chapter needs examples the ported packages
do not have: filtering a party of avatars, summing their hitpoints, looking one up
by name. The examples exist as Blood files with tests, and the chapter pulls its listings from
them exactly as the ported chapters do.

**Why this priority**: without it, such a chapter would have hand-typed listings,
which Constitution V forbids.

**Independent Test**: for one chapter from the agreed list, its code directory
exists, its tests pass, and the book's listing gate accepts listings drawn from it.

**Acceptance Scenarios**:

1. **Given** a chapter in the agreed list that needs Blood code beyond the four ported packages, **When** its code is written, **Then** it lives in its own directory and namespace under `blood/`, apart from the four ported ones.
2. **Given** that code, **When** the Blood tests run, **Then** every public function is exercised and every behaviour the chapter claims has a test that would fail if the claim were false.
3. **Given** a listing marker pointing into that directory, **When** the book's listing gate runs, **Then** it resolves like any other.

---

### User Story 2 - A reader can tell ported code from code written for the book (Priority: P2)

A reader comparing Scala and Blood knows which Blood files have a Scala file beside
them and which do not, from the layout and from the README.

**Independent Test**: the README's table lists each new namespace with the chapter
it serves and says it has no Scala counterpart.

**Acceptance Scenarios**:

1. **Given** the README, **When** the reader looks up a namespace, **Then** it is marked either as a port of a named Scala package or as written for a named chapter.

---

### Edge Cases

- A chapter's example fits naturally in one of the four ported packages: it still goes in the new directory. The ported directories mirror their Scala packages file for file and nothing is added to them.
- The same helper is needed by two chapters: it is written once, in the first chapter's namespace, and used from there.
- A Blood release changes syntax: this code follows the same pin and upgrade route as feature 001.
- The chapter list changes after code is written: code for a dropped chapter is removed, not left untested or unquoted.
- An example the compiler must refuse is not part of this feature. It is written in the chapter itself and checked by the book's listing gate (feature 002, `contracts/listing-marker.md` and task T005a).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The feature MUST cover the Blood code needed by every chapter in the agreed chapter list that is not served by feature 001, and no other code.
- **FR-002**: Each such chapter MUST have its own directory and namespace under `blood/`, named after the chapter. The four directories of feature 001 MUST NOT gain files.
- **FR-003**: The code MUST use the world and the names of ScalaLand (avatar, race, profession, stats, dice, magical items) and MAY use the ported types, so examples build on what the reader has seen.
- **FR-004**: Every public function MUST be exercised by at least one Blood test, and every behaviour a chapter's prose claims MUST have a test that would fail if the claim were false.
- **FR-005**: Code lines MUST fit the listing width set for the book (72 columns unless feature 002 changes it).
- **FR-006**: Examples the compiler refuses are out of scope here: they belong to feature 002, inline in the chapter, checked by its listing gate.
- **FR-007**: The README MUST list each new namespace, the chapter it serves, and that it has no Scala counterpart.
- **FR-008**: The existing Blood CI job MUST cover the new code without change to its definition.
- **FR-009**: Feature 001's scope and success criteria (four packages, 19 tests, one Blood file per Scala file) MUST stay as they are.
- **FR-010**: Function and file naming MUST follow one stated rule for this code. With no Scala name to keep, the default is Blood's own convention (snake_case functions and files), unless the authors decide to keep the Scala style for consistency.

### Key Entities

- **Chapter code unit**: a directory and namespace serving one chapter; its files, tests, and the listings the chapter draws from it.
- **Claim**: a statement in a chapter's prose about what code does, tied to the test that backs it.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Every Blood listing in the book that is meant to compile resolves to code from feature 001 or from this feature. A chapter with no new Blood code needs no code unit.
- **SC-002**: 100% of public functions in the new code are called from at least one test.
- **SC-003**: Every chapter that needs Blood code beyond the four ported packages has a code unit whose tests pass.
- **SC-004**: Feature 001's test count is unchanged at 19, and its four directories have the same files as before.
- **SC-005**: All Blood tests together still run in under one minute.

## Assumptions

- The chapter list was decided on 2026-12-31 (`../ScalaBook-bloodland/BLOODLAND_PLAN.md`). Five chapters need Blood code that is not in the four packages: getting started, basics, ownership, collections and tests. Two were added to the proposal's three: ownership, because the ported code has no function that changes its caller's value, and getting started, so that the code `blood new` writes is quoted from tested source. The failures and services chapters are prose over the ported code.
- Naming (FR-010) is the authors' call; the default stated there applies if they do not decide.
- Blood version and upgrade route are those of feature 001.
