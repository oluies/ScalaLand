# Data model: BloodLand volume

- **Volume** (`bloodland.adoc`): title, subtitle, authors (ordered), publication date, abstract, Blood version checked against, chapters (ordered XIncludes).
- **Chapter** (`chap/blood/<name>.adoc`): `xml:id`, title, origin (port / rewrite / new / missing), source chapter in the Scala book if any, sections, listings. All `xml:id`s start with `chap_blood_`, following the Rust volume's `chap_rust_`, so they cannot collide with the other volumes.
- **Listing**: language (`blood` or `scala`), marker (file, kind, name, optional `excerpt`), content. State: in sync / drifted / unmarked. Every `blood` and `scala` listing carries a marker. One that is meant not to compile carries the `rejected` marker with the expected diagnostic and the namespace to compile it in.
- **Edition**: language (`sv`, `en`, `uk`), generated XML, title and subtitle in that language, cover image, output `build/epub/bloodland-<lang>.epub`.
- **Catalogue** (`po-blood/<lang>.po`): messages with state translated / fuzzy / untranslated; code messages must equal their msgid.
- **Glossary**: terms kept verbatim. The shared `po/glossary.md` is used as it is; Blood terms go in `po-blood/glossary.md`: `service`, `layer`, `provide`, `needs`, `fails`, `fail`, `view`, `move`, `mut`, `linear`, `namespace`, `blood`, `BloodLand`.

## States

Chapter: planned → code green → written (sv) → listings in sync → translated (en, uk) → in EPUB.
An edit to Swedish prose moves affected messages back to untranslated, and the edition back to "written".
