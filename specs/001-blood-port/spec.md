# Feature Specification: Blood port of the Scala 3 chapters

**Feature Branch**: `session/brazen-dunlin-42l7` (feature directory `specs/001-blood-port`)

**Created**: 2026-12-31

**Status**: Draft

**Input**: User description: "Port the four Scala 3 chapter packages of ScalaLand and their smoke tests to the Blood language, under `blood/`, as close to the Scala 3 source as Blood allows."

## User Scenarios & Testing *(mandatory)*

The readers are Scala programmers who learn Blood through the book. The authors are
the second audience: they need code the book can quote and trust.

### User Story 1 - Read the enum chapter in both languages (Priority: P1)

A reader opens the Scala 3 enum chapter (`Race`, `Profession`, `CreatureFeature`,
`MagicalItem`, `Avatar`, `DieRoll`) and the Blood version next to it. Every type and
method in the Scala file has a counterpart with the same name in a file with the
same name, in the same order, and the Blood tests pass.

**Why this priority**: This chapter is the spike. It is the one most likely to port
cleanly, and it settles the real syntax that every other chapter depends on.

**Independent Test**: Run the Blood tests for the enum chapter; six tests, one per
ScalaTest case, all pass with dice rolls made deterministic.

**Acceptance Scenarios**:

1. **Given** an Elf Thief created through the factory, **When** its stats are read, **Then** they come from the race's dice formula and hitpoints are twice the strength.
2. **Given** an avatar, **When** `withStrength` is applied, **Then** the original is unchanged and a new avatar carries the new value.
3. **Given** an avatar, **When** hitpoints are set to 0, **Then** the operation fails with a death failure that names the avatar.
4. **Given** an avatar with a magical item that modifies strength, **When** strength is read, **Then** it is base plus modifier and the other features are unaffected.
5. **Given** each profession, **When** `climb`, `weaponAttack` and `magicAttack` are called, **Then** every profession is handled and a missing case would be rejected at compile time.

---

### User Story 2 - Read the trait, func and generic chapters in both languages (Priority: P2)

The reader does the same for the remaining three chapters: composition of race and
profession, opaque stat types with a swappable battle system, and the `Attackable`
type class.

**Why this priority**: These chapters hold the features where Scala 3 and Blood
differ most, so they depend on what the spike finds.

**Independent Test**: Run the Blood tests for each chapter: four for trait, five for
func, four for generic, each matching one ScalaTest case.

**Acceptance Scenarios**:

1. **Given** an avatar composed of a race and a profession, **When** it attacks, **Then** damage uses the profession's multiplier and never goes below zero.
2. **Given** `Strength` and `Wisdom` values, **When** one is passed where the other is expected, **Then** the compiler rejects it.
3. **Given** hitpoints, **When** damage exceeds them, **Then** they floor at 1; **and** creating hitpoints of 0 is refused.
4. **Given** no battle system chosen, **When** an avatar attacks, **Then** the default rules apply; **Given** the brutal rules are selected for a scope, **Then** they apply inside that scope only.
5. **Given** an avatar, **When** it attacks another avatar or a bare number, **Then** the same `attack` works for both through `Attackable`.

---

### User Story 3 - See what did not translate (Priority: P3)

The reader finds, in the code and in the README, a plain list of Scala 3 features
that have no Blood equivalent in these chapters, each with what was written instead.

**Why this priority**: The comparison is only honest if the misses are visible. It
depends on the ports being finished.

**Independent Test**: Every item in the gap list points at a commented place in the
Blood code, and every such comment appears in the list.

**Acceptance Scenarios**:

1. **Given** `Ability.perform`, whose Scala result type depends on the ability, **When** the reader looks at the Blood version, **Then** a comment states that match types and `inline` have no equivalent and shows the replacement.
2. **Given** the README, **When** the reader opens the Blood section, **Then** one Scala 3 snippet sits next to its Blood counterpart and the gap list follows.

---

### User Story 4 - Keep both builds green (Priority: P3)

An author pushes a change. The Scala checks run as before, and a separate Blood
check runs the Blood compiler, linter and tests.

**Independent Test**: A push that breaks a Blood test fails the Blood job and leaves
the Scala job's result unchanged, and the other way round.

**Acceptance Scenarios**:

1. **Given** a pull request touching only `blood/`, **When** CI runs, **Then** the Blood job reports pass or fail and no Scala job definition has changed.

### Edge Cases

- Dice with zero dice requested: refused, as `require(noDice > 0)` does today.
- Subtraction that goes negative before `.max(0)` (attack damage, hitpoints): must give the same result as Scala, including when unsigned numbers would wrap or trap.
- A chapter name that is a keyword in Blood (`enum`, `trait`): the namespace gets another name, and the mapping is stated once in the README.
- A Blood release that changes syntax: the recorded version is updated deliberately, never implicitly by CI.
- A Scala test that only proves a compile-time property (exhaustiveness, type mixing): the Blood test states the property and, where possible, a rejected snippet is kept beside it as evidence.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The port MUST cover `scalaland_scala3_enum`, `_trait`, `_func` and `_generic`, one Blood namespace per chapter, under `blood/`.
- **FR-002**: Each Blood source file MUST be named after the Scala file it ports and keep its types, methods and their order, with Blood naming conventions applied where the language requires them.
- **FR-003**: Each of the 19 ScalaTest cases (6 enum, 4 trait, 5 func, 4 generic) MUST have one Blood test with the same intent.
- **FR-004**: Dice rolls MUST go through a replaceable source of randomness so tests can fix the outcome.
- **FR-005**: `DeathException`, and every `require` whose refusal a Scala test observes, MUST become a declared failure with a Blood test. A `require` that no Scala test observes MAY stay a precondition; a Blood test cannot observe a broken precondition without a capability the port does not take, so it is untested and listed as a gap.
- **FR-006**: The four stat types (`Strength`, `Wisdom`, `Charisma`, `Hitpoints`) MUST be distinct types that cannot be passed for one another, with their validation rules kept.
- **FR-007**: The battle system MUST have a default and a "brutal" variant, selectable for a scope without passing it through every call.
- **FR-008**: `Attackable` MUST work for both `Avatar` and a plain integer through one generic `attack`.
- **FR-009**: Every Scala 3 feature without a Blood equivalent MUST be marked by a comment at the place it would have appeared, and listed in the README.
- **FR-010**: The enum chapter MUST be finished and green before the others start, and its findings MUST be written back into this spec's plan.
- **FR-011**: The Blood release used MUST be recorded in the repository.
- **FR-012**: CI MUST run the Blood compiler check, linter and tests in a job separate from the Scala jobs.
- **FR-013**: The README MUST gain a section with one Scala 3 and Blood side-by-side example, the namespace mapping, how to run the Blood tests, and the gap list.
- **FR-014**: No file of the Scala build, sources, tests or existing CI jobs may change.

### Key Entities

- **Chapter**: one of the four Scala 3 packages and its Blood namespace.
- **Avatar**: a named character; in each chapter it combines race, profession, stats and (in enum) magical items.
- **Race / Profession**: closed sets of variants that determine stats, climbing and attacks.
- **Stat types**: strength, wisdom, charisma, hitpoints, each with its own validity rule.
- **Battle system**: the rule for turning two strengths into damage.
- **Gap**: a Scala 3 feature with no Blood counterpart, with its location and its replacement.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 19 of 19 Scala test cases have a passing Blood counterpart.
- **SC-002**: For every Scala file in the four packages there is a Blood file of the same base name, and every public name in the Scala file is found in it or in the gap list.
- **SC-003**: The gap list and the gap comments in code match one to one.
- **SC-004**: The Scala test count and result are identical before and after the feature (37 tests, all green).
- **SC-005**: A reader can run all Blood tests with one documented command, in under one minute on a laptop.
- **SC-006**: Running the Blood tests twice gives the same result; no test depends on real randomness.

## Assumptions

- Blood means `anomalyco/blood`, latest release at install time, on macOS arm64 locally and Linux x86-64 in CI.
- Blood is pre-alpha; the construct mappings in `BLOODLAND_PLAN.md` are hypotheses until the enum spike confirms them.
- The 15 older Scala chapters are out of scope.
- Blood code the book needs beyond these four packages is feature `003-blood-chapter-code`. This feature stays at four packages and 19 tests.
- Installing the Blood toolchain needs the authors' go-ahead.
