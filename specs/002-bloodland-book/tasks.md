---
description: "Task list for the BloodLand book volume"
---

# Tasks: BloodLand, the book volume for Kindle

**Input**: Design documents from `specs/002-bloodland-book/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/. Feature 001's US1 (enum chapter green) before US1 here.

**Tests**: the gates in `scripts/book/check-blood-volume.sh` and `epubcheck` are this feature's tests.

**Paths**: relative to `../ScalaBook` unless they start with `specs/` or `blood/`.

## Format: `[ID] [P?] [Story] Description`

## Phase 1: Setup

- [x] T001 Create a branch in ../ScalaBook for the volume, from the branch the authors name (currently `docbook-5.2`)
- [x] T002 [P] Check KDP's supported languages for Kindle eBooks for Swedish, English and Ukrainian and record the answer in specs/002-bloodland-book/research.md (R6). Done: Ukrainian is paperback and hardcover only
- [ ] T002a Get the authors' decision on how the Ukrainian edition is distributed (research.md R6, options a–d) and adjust US4 to it
- [ ] T003 [P] Install `epubcheck` (and Kindle Previewer, by the authors) after go-ahead; note versions in specs/002-bloodland-book/quickstart.md

## Phase 2: Foundational

- [x] T004 Create the volume root src/main/resources/bloodland.xml (DocBook 5.2, `xml:lang="sv"`, title, subtitle, the three authors in order, abstract) and an empty preface in src/main/resources/chap/blood/preface.xml
- [x] T005 Write scripts/book/sync-blood-listings.py per specs/002-bloodland-book/contracts/listing-marker.md (report, `--apply`, `--check`; `blood:` and `scala:` markers; code repo path from an environment variable, default ../ScalaLand)
- [ ] T005a Build the `rejected` check in scripts/book/sync-blood-listings.py: compile the listing in a scratch package and expect the named diagnostic code
- [x] T006 Write scripts/book/check-blood-volume.sh: listing check, schema validation against docbook.rng, scripts/book/check-ids.py
- [x] T007 Write epub-bloodland.xsl and epub/bloodland.css over the docbook-xsl epub3 stylesheets, and scripts/build-bloodland-epub.sh producing build/epub/bloodland-<lang>.epub with metadata per specs/002-bloodland-book/contracts/edition-metadata.md
- [x] T007a Give each edition its own identifier, stable across rebuilds (a UUID until there is an ISBN), and `file-as` on the three creators, in epub-bloodland.xsl or scripts/build-bloodland-epub.sh; today the identifier is `_bloodland` for every language

**Checkpoint**: an empty volume builds to a valid Swedish EPUB.

## Phase 3: User Story 1 - one chapter that proves the format (Priority: P1) 🎯 MVP

**Independent Test**: `scripts/build-bloodland-epub.sh sv` gives a file that passes epubcheck and reads well in Kindle Previewer.

- [x] T008 [US1] Write the enum chapter in Swedish in src/main/resources/chap/blood/enum.xml, with Scala and Blood listings marked and filled by the sync script
- [x] T009 [US1] Build the Swedish EPUB, run epubcheck, fix errors in epub-bloodland.xsl or the build script
- [ ] T010 [US1] Look at build/epub/bloodland-sv.epub in Kindle Previewer on phone, tablet and e-reader profiles; settle listing width and wrapping in epub/bloodland.css and record the width limit in BLOODLAND_PLAN.md
- [ ] T011 [US1] Decide the chapter list and order with the authors and write BLOODLAND_PLAN.md (Swedish, modelled on RUSTLAND_PLAN.md); list the Blood code each chapter needs beyond feature 001 and add those as tasks to specs/001-blood-port/tasks.md

**Checkpoint**: the format is proven and the chapter list is fixed. Everything below depends on T011.

## Phase 4: User Story 2 - the Swedish volume (Priority: P2)

**Independent Test**: every chapter in BLOODLAND_PLAN.md exists, and `scripts/book/check-blood-volume.sh` passes.

- [ ] T012 [US2] Write the preface and getting-started chapter in src/main/resources/chap/blood/ (install, `blood new`, `blood test`, the Blood version the book was checked against)
- [ ] T013 [US2] Write each remaining chapter from BLOODLAND_PLAN.md in src/main/resources/chap/blood/<name>.xml, one task per chapter added here after T011, each only after its code is green
- [ ] T014 [US2] Write the closing chapter on Scala chapters and features with no Blood counterpart in src/main/resources/chap/blood/missing.xml, from the gap table in specs/001-blood-port/research.md
- [ ] T015 [US2] Run scripts/book/check-blood-volume.sh and build the Swedish EPUB; read it through once on a device

## Phase 5: User Story 3 - English and Ukrainian (Priority: P2)

**Independent Test**: both catalogues are 100% translated and the code-identity check passes.

- [ ] T016 [US3] Add the Blood terms from specs/002-bloodland-book/data-model.md to po/glossary.md
- [ ] T017 [US3] Write po4a-blood.cfg (languages en and uk, catalogue directory po-blood/) and generate po-blood/messages.pot, po-blood/en.po, po-blood/uk.po
- [ ] T018 [US3] Translate po-blood/en.po and po-blood/uk.po with scripts/translate.py, with the backend the authors choose
- [ ] T019 [US3] Run scripts/po-restore-code.py --apply on both catalogues and add its `--check` and a completeness check (no untranslated or fuzzy prose) to scripts/book/check-blood-volume.sh
- [ ] T020 [P] [US3] Review the English edition's prose for terminology and tone
- [ ] T021 [P] [US3] Review the Ukrainian edition's prose, and the spelling of the authors' names, with a Ukrainian reader

## Phase 6: User Story 4 - files for Kindle (Priority: P3)

**Independent Test**: three files, zero epubcheck errors, correct metadata.

- [ ] T022 [P] [US4] Add covers epub/cover-{sv,en,uk}.jpg (placeholder until the authors supply art) and per-language titles
- [ ] T023 [US4] Build all three with `scripts/build-bloodland-epub.sh all`, run epubcheck on each, and inspect metadata (authors in order, language, identifier)
- [ ] T024 [US4] Check each file in Kindle Previewer, including Cyrillic in headings and contents
- [ ] T025 [US4] Write the upload checklist for the authors (KDP fields per language, files, what the tooling does not do) in BLOODLAND_PLAN.md

## Phase 7: Polish

- [ ] T026 [P] Confirm the Scala book and Rust volume are untouched: their catalogues and generated XML show no diff, and scripts/book/check-rust-volume.sh still passes
- [ ] T027 [P] Add a section on the volume to ../ScalaBook/README.md and a pointer from this repository's README.md
- [ ] T028 Time a clean build of all three editions against SC-005

## Status after the spike (2026-12-31)

- Done in `../ScalaBook-bloodland` (a git worktree of ScalaBook on the new local branch `bloodland`, cut from `docbook-5.2`, commits `ac792b4`, `9cf37d5`, `a4e233d`, not pushed): T001, T004, T005, T006, T007, T007a, T008 and T009. T005a is open.
- T009 done: the Swedish EPUB passes epubcheck 5.4.0 (EPUB 3.4 rules) with no errors or warnings. The build script now runs epubcheck itself. The package lists the three authors in order, each with `file-as`, language `sv`, and a UUID of its own (T007a).
- T003: epubcheck 5.4.0 is installed with Homebrew. Kindle Previewer is not.
- T010 (Kindle Previewer) is not done.
- T011: a proposed chapter order is in `../ScalaBook-bloodland/BLOODLAND_PLAN.md`; the decision is the authors'.
- Still open: a cover (T022) and the `rejected` listing check (T005a).
- The listing gate needs `SCALALAND_DIR` pointing at a checkout that has `blood/`. That code is on `session/brazen-dunlin-42l7` only, so the book branch cannot merge before this one.
- `scripts/book/check-ids.py` in ScalaBook gained `bloodland.xml` in its list of roots. That is the only existing file changed there besides `.gitignore`.

## Dependencies & Execution Order

- Feature 001 US1 → Setup and Foundational here → US1 → T011 → US2 → US3 → US4.
- US3 starts only when the Swedish text is stable; a later Swedish edit returns messages to untranslated.
- Tasks needing a person: T001 (branch), T003 (install), T010 and T024 (looking at a device), T011 (chapter list), T018 (translation backend), T021 (Ukrainian review), and all publishing.

## Implementation Strategy

MVP is US1: one chapter, in Swedish, on a Kindle. It is cheap, and it is the point at which the chapter list, and so most of this task list, gets decided.
