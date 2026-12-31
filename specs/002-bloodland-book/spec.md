# Feature Specification: BloodLand, the book volume for Kindle

**Feature Branch**: `session/brazen-dunlin-42l7` (feature directory `specs/002-bloodland-book`)

**Created**: 2026-12-31

**Status**: Draft

**Input**: User description: "We want to do the book in Swedish, English and Ukrainian, for Kindle. Authors should say Anthony Lundberg, Örjan Lundberg, Olle Kullberg."

## User Scenarios & Testing *(mandatory)*

Readers are programmers who know some Scala and want to learn Blood. The authors
write in Swedish and publish each language edition to Kindle themselves.

### User Story 1 - Read one chapter that proves the format (Priority: P1)

A Swedish reader reads the first written chapter (enumerations and exhaustive
matching, the spike chapter) on a Kindle. Scala 3 and Blood listings follow one
another, the prose explains what changed and why, and every Blood listing is the
code that the tests run.

**Why this priority**: One real chapter tests the whole chain: writing, listing
checks, build, and reading on a narrow screen. It also shows whether the book can
keep the original chapter order or needs a new one, as the Rust volume did.

**Independent Test**: Build the Swedish EPUB with that single chapter, validate it,
and open it in a Kindle previewer.

**Acceptance Scenarios**:

1. **Given** the spike chapter, **When** the Swedish edition is built, **Then** a valid EPUB is produced with title page, the three authors in order, a table of contents and the chapter.
2. **Given** a listing in the chapter, **When** the listing check runs, **Then** the listing is found identical to the tested code or the check fails.
3. **Given** the EPUB on a phone-width screen, **When** a listing is shown, **Then** no line is cut off without a visible way to read it.

---

### User Story 2 - Read the whole Swedish volume (Priority: P2)

The Swedish reader reads a complete volume: getting started, the chapters that port
from the Scala book, the chapters that Blood needs and Scala did not (ownership,
failures, services), and a chapter that says which Scala chapters have no
counterpart.

**Why this priority**: The Swedish text is the source for the other two languages.

**Independent Test**: Every chapter in the agreed chapter list exists, validates,
and has all listings passing the listing check.

**Acceptance Scenarios**:

1. **Given** the agreed chapter list, **When** the volume is built, **Then** each listed chapter is present in order.
2. **Given** a Scala feature with no Blood equivalent, **When** the reader reaches it, **Then** the text says so and shows what is written instead.

---

### User Story 3 - Read it in English or Ukrainian (Priority: P2)

An English or Ukrainian reader gets the same volume in their language, with
identical code and fully translated prose, title page and navigation.

**Why this priority**: Three languages are the stated goal; translation needs the
Swedish text to be stable first.

**Independent Test**: Build both editions; no untranslated Swedish prose remains,
and every code listing is byte-identical to the Swedish edition's.

**Acceptance Scenarios**:

1. **Given** the finished Swedish source, **When** the English and Ukrainian editions are built, **Then** each has 100% of prose messages translated.
2. **Given** any listing, **When** the three editions are compared, **Then** the listing is identical in all three.
3. **Given** the Ukrainian edition, **When** it is opened on a Kindle, **Then** Cyrillic text renders in body, headings and table of contents.

---

### User Story 4 - Upload to Kindle (Priority: P3)

An author takes three files, one per language, each with cover and metadata, and
uploads them to Kindle Direct Publishing without having to repair anything.

**Independent Test**: Each file passes EPUB validation with no errors and opens in
Kindle Previewer with cover, working table of contents and correct language.

**Acceptance Scenarios**:

1. **Given** the three built files, **When** they are validated, **Then** there are zero errors.
2. **Given** each file's metadata, **When** it is inspected, **Then** it carries the title in that language, the language code, and the authors Anthony Lundberg, Örjan Lundberg, Olle Kullberg in that order.

### Edge Cases

- A listing wider than a Kindle screen: it wraps. Blood source keeps to an agreed width; Scala source cannot be changed, so its long lines wrap on the device.
- A listing that is meant not to compile: it is marked, and the check expects the compiler's rejection.
- Compiler output quoted in the book: it stays in English in all editions, since no compiler prints Swedish or Ukrainian.
- Blood changes syntax between releases: listings are re-synced from the code and the check re-run before a rebuild.
- Swedish source text changes after translation: the changed messages become untranslated again and the edition does not count as complete until they are redone.
- Glossary terms (names of the world, keywords): never translated; checked.
- KDP does not offer one of the languages for Kindle eBooks: found out before translation starts, not after.
- Author names with `Ö`: correct in metadata and sort fields.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The volume MUST be a standalone book in the book repository, separate from the Scala book and the Rust volume, with its own root, chapters and translation catalogue.
- **FR-002**: Prose MUST be written in Swedish; English and Ukrainian MUST be produced by translation from it. No German edition.
- **FR-003**: The authors MUST be given as Anthony Lundberg, Örjan Lundberg, Olle Kullberg, in that order, on the title page and in the metadata of all three editions.
- **FR-004**: The first written chapter MUST be the enumeration chapter matching the code spike, and the chapter list for the rest MUST be decided after it and recorded.
- **FR-005**: Every Blood listing MUST come from, and be checked against, code that is compiled and tested. The build command MUST run that check first and produce no file on drift.
- **FR-006**: Scala listings shown for comparison MUST match the Scala sources in this repository.
- **FR-007**: Code listings MUST be byte-identical across the three editions; a check MUST enforce it.
- **FR-008**: Each Scala feature without a Blood counterpart MUST be named in the prose where it would have appeared.
- **FR-009**: Each edition MUST be built as one reflowable e-book file with cover, title page, table of contents, language code and metadata.
- **FR-010**: Each edition MUST pass e-book validation with zero errors and be checked in a Kindle previewer.
- **FR-011**: Translation MUST use a glossary of terms that stay untranslated: the shared one, plus a glossary of Blood terms kept with this volume.
- **FR-012**: One command per edition MUST build it, and one command MUST run all checks without changing files.
- **FR-013**: Publishing to the store is done by the authors; nothing in this feature uploads or publishes.
- **FR-014**: The sources, translation catalogues and built output of the Scala book and the Rust volume MUST NOT change. Shared tooling may gain what this volume needs, listed in the plan.

### Key Entities

- **Volume**: the BloodLand book; title, subtitle, authors, date, chapters.
- **Chapter**: prose plus listings, with an origin (ported, rewritten, new, or "has no counterpart").
- **Listing**: a code block tied to a file and region in the code repository.
- **Edition**: the volume in one language (sv, en, uk), with its own title, metadata and output file.
- **Translation catalogue**: messages per language with translated, changed and untranslated states.
- **Glossary**: terms that are never translated.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Three e-book files exist, one per language, each validating with zero errors.
- **SC-002**: 100% of Blood listings pass the listing check against tested code.
- **SC-003**: 100% of prose messages are translated in the English and Ukrainian editions, and 0 code listings differ between editions.
- **SC-004**: Each edition's metadata shows the three authors in the stated order and the right language.
- **SC-005**: A person with the tools installed can build all three editions from a clean checkout in under ten minutes.
- **SC-006**: In Kindle Previewer, on phone, tablet and e-reader profiles, no listing loses text and the table of contents reaches every chapter.
- **SC-007**: The Scala book and Rust volume build to the same output as before the feature.

## Assumptions

- The volume lives in `../ScalaBook` and follows the Rust volume's layout and tooling (DocBook, po4a, the existing translation and check scripts).
- The code it quotes comes from feature `001-blood-port`; chapters beyond the four ported packages may need more Blood code, to be added to that code base when the chapter list is fixed.
- Working title "BloodLand"; the final title per language is the authors' call before publishing.
- A cover image exists or will be supplied by the authors; a placeholder is used until then.
- Translation is machine-assisted with the existing scripts and reviewed by the authors.
- Kindle Direct Publishing accepts Swedish and English for Kindle eBooks. It lists Ukrainian for paperback and hardcover only (checked 2026-12-31), so the Ukrainian edition is built and validated as an e-book file but its distribution channel is an open decision for the authors.
- No PDF edition is required, though the existing PDF chain may be reused for proofreading.
