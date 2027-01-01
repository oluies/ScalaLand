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
- [x] T005a Build the `rejected` check in scripts/book/sync-blood-listings.py: compile the listing in a scratch package and expect the named diagnostic code
- [x] T006 Write scripts/book/check-blood-volume.sh: listing check, schema validation against docbook.rng, scripts/book/check-ids.py
- [x] T007 Write epub-bloodland.xsl and epub/bloodland.css over the docbook-xsl epub3 stylesheets, and scripts/build-bloodland-epub.sh producing build/epub/bloodland-<lang>.epub with metadata per specs/002-bloodland-book/contracts/edition-metadata.md
- [x] T007a Give each edition its own identifier, stable across rebuilds (a UUID until there is an ISBN), and `file-as` on the three creators, in epub-bloodland.xsl or scripts/build-bloodland-epub.sh; today the identifier is `_bloodland` for every language

**Checkpoint**: an empty volume builds to a valid Swedish EPUB.

## Phase 3: User Story 1 - one chapter that proves the format (Priority: P1) 🎯 MVP

**Independent Test**: `scripts/build-bloodland-epub.sh sv` gives a file that passes epubcheck and reads well in Kindle Previewer.

- [x] T008 [US1] Write the enum chapter in Swedish in src/main/resources/chap/blood/enum.xml, with Scala and Blood listings marked and filled by the sync script
- [x] T009 [US1] Build the Swedish EPUB, run epubcheck, fix errors in epub-bloodland.xsl or the build script
- [ ] T010 [US1] Look at build/epub/bloodland-sv.epub in Kindle Previewer on phone, tablet and e-reader profiles; settle listing width and wrapping in epub/bloodland.css and record the width limit in BLOODLAND_PLAN.md. If the width changes from 72, carry it to specs/002-bloodland-book/contracts/listing-marker.md and `MAX_WIDTH` in scripts/book/sync-blood-listings.py, re-wrap blood/ in the code repository and rerun its gates
- [x] T011 [US1] Decide the chapter list and order with the authors and write BLOODLAND_PLAN.md (Swedish, modelled on RUSTLAND_PLAN.md); list the Blood code each chapter needs beyond feature 001, then plan and task it in specs/003-blood-chapter-code (feature 001 keeps its scope)

**Checkpoint**: the format is proven and the chapter list is fixed. Everything below depends on T011.

## Phase 4: User Story 2 - the Swedish volume (Priority: P2)

**Independent Test**: every chapter in BLOODLAND_PLAN.md exists, and `scripts/book/check-blood-volume.sh` passes.

- [x] T012 [US2] Write the preface and getting-started chapter in src/main/resources/chap/blood/ (install, `blood new`, `blood test`, the Blood version the book was checked against)
- [x] T013 [US2] Write each remaining chapter from BLOODLAND_PLAN.md in src/main/resources/chap/blood/<name>.xml, one task per chapter added here after T011, each only after its code is green
- [x] T014 [US2] Write the closing chapter on Scala chapters and features with no Blood counterpart in src/main/resources/chap/blood/missing.xml, from the gap table in specs/001-blood-port/research.md
- [ ] T015 [US2] Run scripts/book/check-blood-volume.sh and build the Swedish EPUB; read it through once on a device

## Phase 5: User Story 3 - English and Ukrainian (Priority: P2)

**Independent Test**: both catalogues are 100% translated and the code-identity check passes.

- [x] T016 [US3] Write po-blood/glossary.md with the Blood terms from specs/002-bloodland-book/data-model.md. The shared po/glossary.md is not extended: words such as `service`, `layer` and `move` are ordinary prose in the other volumes
- [x] T017 [US3] Write po4a-blood.cfg (languages en and uk, catalogue directory po-blood/) and generate po-blood/messages.pot, po-blood/en.po, po-blood/uk.po. po4a extracts the root's `xml:lang="sv"` as a message; the tooling, not the translator, sets it to `en` and `uk`
- [x] T017a [US3] Make translation of po-blood/ possible: scripts/translate.py reads only po/ and its prompt speaks of a Scala textbook. Either give it a catalogue-directory option, a glossary option and a volume-neutral prompt (an allowed change to a shared script), or write a wrapper for po-blood. Then correct the command in specs/002-bloodland-book/quickstart.md
- [x] T018 [US3] Translate po-blood/en.po and po-blood/uk.po with scripts/translate.py, with the backend the authors choose
- [x] T019 [US3] Run scripts/po-restore-code.py --apply on both catalogues, then add three checks to scripts/book/check-blood-volume.sh: (1) every `programlisting` in bloodland.en.xml and bloodland.uk.xml is byte-identical to the one at the same position in the flattened Swedish file. `po-restore-code.py --check` is not enough here: it leaves differences inside string literals and skips entries whose line count changed, and Blood listings carry English strings and test titles; (2) no untranslated or fuzzy prose message; (3) the root `xml:lang` of bloodland.<lang>.xml, and `dc:language` in the built package, equal <lang>
- [ ] T020 [P] [US3] Review the English edition's prose for terminology and tone
- [ ] T021 [P] [US3] Review the Ukrainian edition's prose, and the spelling of the authors' names, with a Ukrainian reader

## Phase 6: User Story 4 - files for Kindle (Priority: P3)

**Independent Test**: three files, zero epubcheck errors, correct metadata.

- [ ] T022 [P] [US4] Add covers epub/cover-{sv,en,uk}.jpg (placeholder until the authors supply art) and per-language titles
- [x] T023 [US4] Build all three with `scripts/build-bloodland-epub.sh all`, run epubcheck on each, and inspect metadata (authors in order, language, identifier)
- [ ] T024 [US4] Check each file in Kindle Previewer, including Cyrillic in headings and contents
- [x] T025 [US4] Write the upload checklist for the authors (KDP fields per language, files, what the tooling does not do) in BLOODLAND_PLAN.md

## Phase 7: Polish

- [ ] T026 [P] Confirm the Scala book and Rust volume are untouched: their catalogues and generated XML show no diff, and scripts/book/check-rust-volume.sh still passes
- [ ] T027 [P] Add a section on the volume to ../ScalaBook/README.md and a pointer from this repository's README.md
- [ ] T028 Time a clean build of all three editions against SC-005

## Status after the spike (2026-12-31)

- Done in `../ScalaBook-bloodland` (a git worktree of ScalaBook on the new local branch `bloodland`, cut from `docbook-5.2`, commits `ac792b4`, `9cf37d5`, `a4e233d`, `80a7156` (the build runs the listing gate first; the gate runs `blood check` and `blood test`), not pushed): T001, T004, T005, T006, T007, T007a, T008 and T009.
- T009 done: the Swedish EPUB passes epubcheck 5.4.0 (EPUB 3.4 rules) with no errors or warnings. The build script now runs epubcheck itself. The package lists the three authors in order, each with `file-as`, language `sv`, and a UUID of its own (T007a).
- T003: epubcheck 5.4.0 is installed with Homebrew. Kindle Previewer is not.
- T010 (Kindle Previewer) is not done.
- T011 done: the authors accepted the proposed chapter order on 2026-12-31 (`../ScalaBook-bloodland/BLOODLAND_PLAN.md`). The code beyond feature 001 is planned in feature 003.
- Still open: a cover (T022).
- 2026-12-31, later: all eleven chapters are written in Swedish (T012–T014), with listings pulled from the code, plus four `rejected` listings written in the chapters (three in ownership, one in the chapter on own types) and checked by compiling them (T005a). Book commits `59297ce`, `2abc7d3`, `874d50a`, `da3c16a`. T015 is half done: the gate passes and the Swedish EPUB is clean in epubcheck, but nobody has read it through on a device.
- Translation (US3), started 2026-12-31 with the authors' choice of local Ollama:
  - T016, T017, T017a done (book commit `26203c6`): `po4a-blood.cfg`, `po-blood/` with 342 entries per language, `po-blood/glossary.md`, `scripts/book/prefill-blood-po.py` (fills in listings, output, author names and `xml:lang`), `scripts/translate-bloodland.sh`, and three environment variables in `scripts/translate.py` whose defaults leave the Scala book's behaviour unchanged.
  - The catalogues must be created with a UTF-8 charset header. Created empty, po4a drops every å, ä and ö from the source strings; the author name became "rjan". The Rust volume's `po-rust/` catalogues had this defect ("valda fr att ringa in en enda frga"); at the authors' request it is fixed on its own branch, `fix/po-rust-encoding` in the worktree `../ScalaBook-rustfix` (commits `d58542b`, `f776c88`), separate from the Blood volume so it can merge on its own.
  - Ollama had to be reinstalled (Homebrew) and `gemma4:31b` downloaded again (19 GB): the app and the model files were gone from the machine.
  - T019's checks are built as `scripts/book/check-blood-editions.py` and run from the gate: listings byte-identical to the Swedish, language code, authors, completeness.
  - T018 done: 229 prose entries per language translated with `gemma4:31b`, about 20 minutes per language. Machine translation, not read by a person.
  - The model added markup of its own in 29 of the 458 translated passages (glossary terms in angle brackets such as `<Avatar>`, extra `<code>` and `<emphasis>`), which made the English XML unparseable. `scripts/book/repair-blood-po.py --retranslate` redid them with the allowed tags listed in the instruction; all 29 came out right. The edition check now also requires the same tags as the source and valid DocBook, which it did not at first.
  - T019 and T023 done: all three EPUBs build and pass epubcheck 5.4.0; each has its own identifier, the right language code, a translated title page and contents, and the three authors in order. Book commits `26203c6`, `034a8f9`, `e2a74be`, `972ed4f`. The first build left chapter 10's title as the Swedish "Tester" in both translations; that is fixed, and the edition check now fails on prose whose translation equals the Swedish and on a `dc:language` in the built package that differs from the edition's language.
  - T025 done: the upload checklist is the section "Uppladdning till KDP" in `../ScalaBook-bloodland/BLOODLAND_PLAN.md`.
  - Open: T020 and T021 (a person's read of the English and the Ukrainian), T022 (covers), T024 (Kindle Previewer), T002a (Ukrainian distribution).
- The listing gate needs `SCALALAND_DIR` pointing at a checkout that has `blood/`. That code is on `session/brazen-dunlin-42l7` only, so the book branch cannot merge before this one.
- Existing ScalaBook files changed, besides `.gitignore`: `scripts/book/check-ids.py` gained `bloodland.xml` in its list of roots, and `scripts/translate.py` gained three environment variables. With none of them set it reads the Scala book's catalogue as before; the one change that reaches every volume is rule 1 of its prompt, which now says "identifiers" instead of "Scala identifiers".

## 2027-01-01: the source is AsciiDoc

- The volume was converted from DocBook to AsciiDoc (ScalaBook pull request 4). Task texts above that name `.xml` chapter files describe the work as it was done; the files are now `.adoc` with the same base names, and `bloodland.xml` is `bloodland.adoc`.
- `scripts/book/check-ids.py` is back to its original state; the volume's gate passes its own roots.
- New: `scripts/book/adoc2docbook.py` and `scripts/preview-bloodland.sh`.

## Dependencies & Execution Order

- Feature 001 US1 → Setup and Foundational here → US1 → T011 → US2 → US3 → US4.
- T011 also unblocks feature 003 (code for chapters with no Scala original). Each such chapter in T013 waits for its code unit in 003 to be green.
- The Ukrainian edition is translated, built and validated like the English one whatever T002a (how it is distributed) turns out to be; T002a does not block T017–T024. It decides only what comes after the validated file: a store other than KDP means checking that store's requirements; a paperback means a print PDF through the FOP chain with a Cyrillic font, for which no task exists yet. T002a must be answered before anything Ukrainian is published.
- US3 starts only when the Swedish text is stable; a later Swedish edit returns messages to untranslated.
- Tasks needing a person: T002a (Ukrainian distribution), T001 (branch), T003 (install), T010 and T024 (looking at a device), T011 (chapter list), T018 (translation backend), T021 (Ukrainian review), and all publishing.

## Implementation Strategy

MVP is US1: one chapter, in Swedish, on a Kindle. It is cheap, and it is the point at which the chapter list, and so most of this task list, gets decided.
