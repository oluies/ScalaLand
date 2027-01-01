# BloodLand: ScalaLand in Blood, with a Kindle book in Swedish, English and Ukrainian

## Assumptions to confirm or veto

- **Which Blood:** [anomalyco/blood](https://github.com/anomalyco/blood) ([blood-lang.org](https://blood-lang.org)), not the unrelated [jkindrix/blood](https://github.com/jkindrix/blood). Use the latest release at install time (v0.0.28 today), record that version in the project, and move forward with `blood update` and `blood rewrite --to`.
- **Follow the RustLand precedent:** code in its own place, prose as a standalone volume in `../ScalaBook` (`bloodland.adoc`, `chap/blood/`, `po-blood/`, `po4a-blood.cfg`; it began as `bloodland.xml`), written in Swedish and translated with po4a.
- **Where the code lives:** a `blood/` directory in ScalaLand, so Scala 3 and Blood sit side by side. RustLand got its own repo; say so if you want a `BloodLand` repo instead.
- **Code scope:** the four `scalaland_scala3_*` packages (enum, trait, func, generic) and their smoke tests first. The book chapters then decide what more code is needed.
- **Authors:** Anthony Lundberg, Örjan Lundberg, Olle Kullberg, in that order, in the DocBook `<info>`, the EPUB metadata and the title page of all three languages.
- **Languages:** sv is the source, en and uk are translations. No German for this volume.
- **Kindle:** one EPUB 3 per language, uploaded to KDP by you. I build and validate the files; I don't publish.
- **Risk:** Blood is pre-alpha with no backward compatibility, and I have only read its guides. Nothing below is verified until the spike passes.

## Phase 1: Spec Kit

- Run `specify init --here --integration claude --force` in ScalaLand and check it leaves `.claude/skills/docbook` alone.
- Constitution: stay as close to the Scala 3 source as Blood allows, one Blood test per ScalaTest case, name every gap instead of faking it, every listing in the book compiles.
- Two features, specified, planned and tasked on Fable: `blood-port` (code) and `bloodland-book` (volume, translations, EPUB).

## Phase 2: spike, code and one chapter

- Install the latest Blood release (I ask before running its installer), port `scalaland_scala3_enum`, get `blood test` green.
- Write the matching Swedish chapter. As with RustLand's phase 0, this shows whether the book's chapter order survives or ownership has to come early.
- Update both specs with what the spike finds before going on.

## Phase 3: the rest of the code

- trait, func, generic, each with a `*_tests.blood` mirroring its smoke test, plus a CI job running `blood check`, `blood lint` and `blood test`.

## Phase 4: the Swedish volume

- Chapter list decided after the spike, reusing RustLand's outline where Blood behaves the same way and its gates (`check-ids.py`, a `check-blood-volume.sh`).
- Listings are pulled from the tested Blood files by a sync script and never typed by hand; the gate fails on drift and runs `blood check` and `blood test` on the code it quotes.

## Phase 5: English and Ukrainian

- po4a into `po-blood/{en,uk}.po`, with Blood terms in the volume's own `po-blood/glossary.md`. `scripts/translate-bloodland.sh` runs the chain; it points `translate.py` at `po-blood/` through three environment variables. A check that every listing in the translated XML is byte-identical to the Swedish one keeps code the same across languages (T019); `po-restore-code.py` repairs most drift but does not enforce identity.

## Phase 6: Kindle

- DocBook to EPUB 3 per language, with cover, metadata, `xml:lang` and a navigation document, validated with epubcheck and looked at in Kindle Previewer.
- To install: epubcheck and Kindle Previewer. To verify: the DocBook epub3 stylesheets are present, code listings wrap acceptably on a narrow screen, and KDP accepts Ukrainian as a book language.

## Status (2026-12-31)

- Phase 1 done: Spec Kit artifacts in `specs/001-blood-port` and `specs/002-bloodland-book`.
- Phase 2, code half, done: Blood 0.0.28 installed and pinned; `blood/enums/` ports the enum chapter with 6 of 6 tests green. Findings are in `specs/001-blood-port/research.md`.
- Phase 2, book half, done except validation: the Swedish enum chapter, the listing sync and the EPUB build are in `../ScalaBook-bloodland` (branch `bloodland`). The Swedish EPUB passes epubcheck 5.4.0 with no errors or warnings; it has not been looked at in Kindle Previewer.
- Phase 3 done: `blood/traits/`, `blood/func/` and `blood/generic/` are ported, 19 of 19 tests green, with a README section and a CI job (`.github/workflows/blood.yml`, not yet run).
- Decided 2026-12-31: merge gates are scoped per repository, with the code branch merging first (constitution 1.1.0), and Blood code for chapters with no Scala original is feature `specs/003-blood-chapter-code`.
- Phase 4 done except an author's read: the chapter order was accepted on 2026-12-31 and all eleven chapters are written in Swedish, with every listing pulled from the code, except four that the compiler must refuse, which are written in the chapters and checked by compiling them. Five chapters use code written for the book (feature 003: `blood/intro`, `basics`, `ownership`, `collections`, `testing`); all Blood tests are green. The Swedish EPUB passes epubcheck; nobody has looked at it in Kindle Previewer.
- Phase 5 done as machine translation: English and Ukrainian were translated on this machine with a local model (the authors chose Ollama), and nobody has read them yet.
- Phase 6 partly done: all three EPUBs build and pass epubcheck. The upload checklist is written (`../ScalaBook-bloodland/BLOODLAND_PLAN.md`). Not done: covers and a look in Kindle Previewer.
- Open for the authors: a read of each edition, and how the Ukrainian edition is distributed (see Known gaps), which has to be answered before anything Ukrainian is published.

- 2027-01-01: the volume's source was converted from DocBook to AsciiDoc. asciidoctor generates the DocBook that translation, gates and the EPUB build use. Everything built from it is unchanged.

## Mappings (see research.md for which are confirmed)

- `enum` with methods and `match` → `enum`, `fn Race.f`, exhaustive `match`.
- `case class` and `copy(...)` → `struct` and `T { field, ..old }`; `toString` → a `Show` impl.
- `throw DeathException` and `require` → `fails { Death }`, or `requires` clauses.
- `given` / `using BattleSystem` → `service` + `layer` + `provide`. This is the closest match in the port.
- `DieRoll` on `math.random` → `needs` on a `DieRoll` service, with a fixed layer (every die shows 3) in tests.
- `opaque type Strength = Int` → single-field structs. Refined aliases (`type Strength = i64 where ...`) turned out not to be distinct types.
- `Attackable[A]` with given instances → `trait` + `impl Attackable for Avatar`, confirmed in a scratch project.
- Trait parameters and `sealed trait` + classes → enum or struct values, since Blood has no inheritance.

## Known gaps

- KDP lists Ukrainian for paperback and hardcover only, not Kindle eBooks (checked 2026-12-31). The Ukrainian EPUB is still built; how it is distributed is the authors' decision (see `specs/002-bloodland-book/research.md`, R6).
- Match types with `inline` (`Ability.perform`) have no equivalent. The port returns an enum of the possible results, decided at run time, and says so.
- `enum` and `trait` are keywords, so those namespaces are `scalaland.enums` and `scalaland.traits`.
- `Int` becomes `i64` throughout, so subtraction followed by `.max(0)` keeps its meaning.
