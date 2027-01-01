# Research: BloodLand volume

Looked at on 2026-12-31 in `../ScalaBook` (branch `docbook-5.2`): `RUSTLAND_PLAN.md`,
`rustland.xml`, `po4a-rust.cfg`, `scripts/build-rustland-pdf.sh`,
`scripts/book/{sync-rust-listings.py,check-rust-volume.sh,check-ids.py}`,
`scripts/{translate.py,po-restore-code.py}`, `po/glossary.md`.

## Decisions

### R0. Source format (2027-01-01)

- **Decision**: the volume's source is AsciiDoc. asciidoctor generates DocBook 5, and a small script (`scripts/book/adoc2docbook.py`) renames a few elements so that the catalogues, gates, XSL and epubcheck run unchanged.
- **Rationale**: the authors want to write in plain text, and AsciiDoc is the plain-text form publishers such as O'Reilly accept alongside DocBook; it has the cross-references and labelled anchors this volume uses.
- **Checked**: the DocBook generated from the converted source was compared with the old source: 109 of 109 listings and output blocks identical, 233 of 233 paragraphs and titles identical, same ids, labels and cross-references; the three EPUBs have the same text and metadata as before. No translation was redone.
- **Cost**: AsciiDoc has one kind of inline code, so `<command>`, `<filename>` and `<computeroutput>` became `<code>`. Inline code containing `->`, `=>` or `...` must be written as `` `+...+` ``.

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
- **Built**: `sync-blood-listings.py` extracts `fn`, `struct`, `enum`, `trait`, `service`, `layer`, `type`, `impl` and `test` items from Blood by brace matching, and Scala items by indentation. It strips all comments. `blood show SYM` prints numbered source with doc comments and was not used.
- **Limit**: the check compares a listing with what the extractor returns, so an extractor bug goes unnoticed; one was found by eye (a `fails { .. }` clause ended the item early) and fixed. Scala source lines are not wrapped at 72 columns and may not be changed, so a few Scala listing lines exceed it.
- **Scala listings**: marked the same way against `src/main/scala/...` in this repository.

### R4. Translation

- **Decision**: po4a over the flattened Swedish XML into `po-blood/`, languages `en` and `uk` only. Translate with `scripts/translate-bloodland.sh`, which runs po4a, the prefill, `scripts/translate.py` against `po-blood/`, the markup repair and `po-restore-code.py`; then review.
- **Note**: po4a extracts `programlisting` content as messages marked `no-wrap`; code must be copied unchanged. The restore script repairs most drift but leaves string literals alone, so identity is enforced by comparing the listings in the translated XML with the Swedish ones (T019).
- **Decided 2026-12-31**: the authors chose the local backend. The run used `gemma4:31b` through Ollama, so the text stayed on the machine.
- **Found in the run**: the model adds markup of its own in about 6% of passages and left one heading untranslated. Both are now caught by `scripts/book/check-blood-editions.py`, and the first is repaired by `scripts/book/repair-blood-po.py`.
- **Open**: compiler output in `<screen>` stays English in all editions (spec edge case); this also answers `RUSTLAND_PLAN.md` open question 2 for this volume.

### R5. EPUB for Kindle

- **Decision**: DocBook XSL `epub3` stylesheets with a small customization layer and CSS, zipped per the EPUB rules (`mimetype` first, stored), validated with `epubcheck`. KDP's help pages list EPUB among accepted upload formats (checked by web search 2026-12-31; confirm on the upload page); no `kindlegen`.
- **Rationale**: stays in the toolchain already used for HTML and PDF. `docbook-xsl-ns/epub3` is installed.
- **Alternatives**: pandoc from DocBook (not installed, loses DocBook structure); Calibre `ebook-convert` (not installed).
- **Tried 2026-12-31**: the epub3 stylesheets take the DocBook 5.2 volume without complaint and produce a package with three `dc:creator` entries in document order. Validated with epubcheck 5.4.0: no errors or warnings.
- **Decided**: code blocks wrap (`white-space: pre-wrap`); a Kindle cannot scroll sideways. **Open**: whether the device's monospace font needs replacing. Listings carry no comments, so they need no Cyrillic; inline `code` in Ukrainian prose holds identifiers only.

### R6. Languages on KDP

- **Checked 2026-12-31** on KDP's "Book Supported Languages" help page (`kdp.amazon.com/en_US/help/topic/G200673300`): Swedish and English are listed without restriction. Ukrainian is listed as "(paperback and hardcover only)". The same page says eBook content in an unsupported language "won't display properly on Kindle devices and will be removed from sale".
- **Consequence**: the Swedish and English editions can go to Kindle. The Ukrainian edition cannot be sold as a Kindle eBook through KDP today.
- **Options for Ukrainian, authors decide**: (a) build the EPUB anyway and distribute it outside KDP (own site, Google Play Books, Kobo; each to be checked); (b) a KDP paperback, which needs a print PDF from the existing FOP chain with a Cyrillic font; (c) both; (d) wait and re-check the list.
- **Decision until then**: build and validate all three EPUBs; treat "Kindle" as sv and en only.

### R7. Authors and titles

- **Decision**: `<author>` elements in the order Anthony Lundberg, Örjan Lundberg, Olle Kullberg in `<info>`; the EPUB `dc:creator` entries follow document order with `file-as` in "Surname, Given" form. See [contracts/edition-metadata.md](contracts/edition-metadata.md).
- **Open**: final title and subtitle per language, cover art, ISBN (KDP can assign an ASIN without one), publication date.
