# Research: BloodLand volume

Looked at on 2026-12-31 in `../ScalaBook` (branch `docbook-5.2`): `RUSTLAND_PLAN.md`,
`rustland.xml`, `po4a-rust.cfg`, `scripts/build-rustland-pdf.sh`,
`scripts/book/{sync-rust-listings.py,check-rust-volume.sh,check-ids.py}`,
`scripts/{translate.py,po-restore-code.py}`, `po/glossary.md`.

## Decisions

### R1. Where the volume lives

- **Decision**: in `../ScalaBook`, as a third root next to the Scala book and RustLand.
- **Rationale**: the toolchain, fonts, glossary and translation scripts are there.
- **Alternatives**: its own repository, which `RUSTLAND_PLAN.md` open question 1 leans towards once a volume passes four or five chapters. Revisit when the chapter list is known.

### R2. Chapter order

- **Decision**: not fixed yet. Write the enum chapter first, then decide.
- **Rationale**: the Rust volume found that ports are cheap exactly where Scala 3 had already left Scala 2 idioms, and that ownership had to come before chapter 4. Blood also has borrow / `mut` / `move` parameters, so an early ownership chapter is likely; Blood's services (`needs` / `provide`) and failures (`fails`) have no Scala chapter and need their own.
- **Starting hypothesis** (to be replaced): getting started; basics; ownership and parameter modes; structs and enums; matching; failures as values; services instead of `given`; traits and generics; collections and closures; modules and packages; tests, properties and seeds; chapters that do not exist.

### R3. Listings

- **Decision**: a marker comment before each `programlisting` names the source file and item; `sync-blood-listings.py` fills and checks it, modelled on `sync-rust-listings.py`. See [contracts/listing-marker.md](contracts/listing-marker.md).
- **Open**: the item kinds to extract in Blood (`fn`, `struct`, `enum`, `trait`, `impl`, `service`, `layer`, `type`, `test`) and whether `blood show SYM` can print an item, which would beat a hand-written extractor.
- **Scala listings**: marked the same way against `src/main/scala/...` in this repository.

### R4. Translation

- **Decision**: po4a over the flattened Swedish XML into `po-blood/`, languages `en` and `uk` only. Translate with `scripts/translate.py`, then `po-restore-code.py --apply`, then review.
- **Note**: po4a extracts `programlisting` content as messages marked `no-wrap`; code must be copied unchanged, which the restore script enforces.
- **Open**: which backend. The cloud backend sends the book text to an API and needs a key; Ollama runs locally. The authors choose.
- **Open**: compiler output in `<screen>` stays English in all editions (spec edge case); this also answers `RUSTLAND_PLAN.md` open question 2 for this volume.

### R5. EPUB for Kindle

- **Decision**: DocBook XSL `epub3` stylesheets with a small customization layer and CSS, zipped per the EPUB rules (`mimetype` first, stored), validated with `epubcheck`. KDP accepts EPUB uploads; no MOBI or `kindlegen`.
- **Rationale**: stays in the toolchain already used for HTML and PDF. `docbook-xsl-ns/epub3` is installed.
- **Alternatives**: pandoc from DocBook (not installed, loses DocBook structure); Calibre `ebook-convert` (not installed).
- **Open**: whether the epub3 stylesheets take DocBook 5.2 input without complaint; code block CSS for narrow screens (wrap with a hanging indent versus horizontal scroll, which Kindle does not offer); embedding a monospace font with Cyrillic coverage for comments in listings.

### R6. Languages on KDP

- **Open, check first**: KDP's list of supported languages for Kindle eBooks must include Swedish, English and Ukrainian. If Ukrainian is not accepted, the Ukrainian edition can still be built and distributed elsewhere, and the authors decide.

### R7. Authors and titles

- **Decision**: `<author>` elements in the order Anthony Lundberg, Örjan Lundberg, Olle Kullberg in `<info>`; the EPUB `dc:creator` entries follow document order with `file-as` in "Surname, Given" form. See [contracts/edition-metadata.md](contracts/edition-metadata.md).
- **Open**: final title and subtitle per language, cover art, ISBN (KDP can assign an ASIN without one), publication date.
