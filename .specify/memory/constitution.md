<!--
Sync Impact Report
Version change: 1.0.0 → 1.1.0 → 1.1.1 (patch: the publishing gate is per edition)
  → 1.2.0 (2027-01-01: the volume's source format is AsciiDoc, not DocBook)
Modified principles: II (adds the test rule for code with no Scala original)
Modified sections: Workflow and Quality Gates (gates scoped per repository and per
  stage, merge order stated); Technology and Scope Constraints (names feature 003)
Added sections: none
Removed sections: none
Reason: the single list of gates "before merge" made the code branch wait for all
  three translated editions, and the book branch wait for the code branch (design
  review, roborev 3496, findings 1 and 11).
Templates:
  ✅ .specify/templates/plan-template.md — generic "Constitution Check" slot, no change needed
  ✅ .specify/templates/spec-template.md — no change needed
  ⚠ .specify/templates/tasks-template.md — says tests are OPTIONAL; Principle II makes
     them mandatory here. Left as shipped; each tasks.md MUST include test tasks.
Follow-up TODOs: none
-->

# BloodLand Constitution

BloodLand is the Blood-language sibling of ScalaLand: a port of the Scala 3 chapter
packages to [Blood](https://github.com/anomalyco/blood), and a standalone book volume
in Swedish, English and Ukrainian, published for Kindle. Authors, in this order:
Anthony Lundberg, Örjan Lundberg, Olle Kullberg.

## Core Principles

### I. Close to the Scala 3 source

Blood code MUST keep the names, file split and declaration order of the Scala 3
package it ports, so the two can be read side by side. A deviation is allowed only
where Blood's naming rules, ownership model or missing features force it, and each
deviation MUST carry a one-line comment naming the Scala construct it replaces.

Rationale: the book teaches by comparison. A port that drifts stops being comparable.

### II. One Blood test per ScalaTest case

Every ScalaTest case in a ported package MUST have a Blood `test` with the same
intent and a recognisably similar name. A chapter counts as ported only when
`blood check`, `blood lint` and `blood test` pass for it.

Blood code written for the book that has no Scala original (feature 003) has no
ScalaTest case to mirror. There, every public function MUST be exercised by at
least one Blood test, and every behaviour the chapter's prose claims MUST have a
test that would fail if the claim were false.

### III. Name every gap

Where Blood has no equivalent of a Scala 3 feature (match types, `inline`, mixin
inheritance, trait parameters), the port MUST say so in a code comment and the book
MUST say so in prose. An approximation MUST NOT be presented as an equivalent.

### IV. Verify before asserting

Blood is pre-alpha and what we know of its syntax comes from its guides. A mapping
from a Scala construct to a Blood construct MUST be confirmed by the compiler before
it is written into a spec, a plan or a chapter. Unconfirmed mappings MUST be marked
"to verify".

### V. Every listing compiles

Every Blood code listing in the book MUST compile against the recorded Blood
version. A gate script extracts the listings and checks them; the volume does not
build if the gate fails. Listings that are deliberately wrong MUST be marked as such
and are checked for the expected diagnostic instead.

### VI. Swedish is the single prose source

Prose is written in Swedish. English and Ukrainian are po4a translations of it and
are never edited as XML. Code listings MUST be byte-identical across the three
languages. Each language gets its own title page and metadata with the three
authors in the order given above.

### VII. Record the Blood version

The Blood release in use MUST be recorded in the project. We follow the latest
release; an upgrade goes through `blood update` and `blood rewrite --to`, and MUST
re-run every gate (tests, listings) before it is committed.

### VIII. The Scala build stays untouched

The existing sbt build, its tests and its CI jobs MUST stay green and MUST NOT be
changed by BloodLand work, apart from adding a separate Blood CI job.

## Technology and Scope Constraints

- Language: Blood from `anomalyco/blood`, not the unrelated `jkindrix/blood`.
- Code lives under `blood/` in this repository. Prose lives in `../ScalaBook` as a
  standalone volume (`bloodland.adoc`, `chap/blood/`, `po-blood/`, `po4a-blood.cfg`),
  following the RustLand volume.
- Book format: the volume is written in AsciiDoc. asciidoctor turns it into
  DocBook 5.2, which is what the translation catalogues, the gates and the EPUB
  build work on; nobody edits the generated DocBook. Built to EPUB 3 per language
  and validated with epubcheck. Publishing to KDP is done by the authors by hand.
- Code scope starts with `scalaland_scala3_enum`, `_trait`, `_func` and `_generic`
  (feature 001). Blood code the book needs beyond those four packages belongs to
  feature 003, not to 001.
- No German edition of this volume.

## Workflow and Quality Gates

- Work is specified with Spec Kit: spec, plan and tasks under `specs/`. The overall
  plan is `BLOODLAND_PLAN.md`.
- A spike (one chapter of code and one chapter of prose) precedes the rest; its
  findings are written back into the specs before further work.
- Gates before a merge in this repository: `sbt test` green, and `blood check`,
  `blood lint` and `blood test` green.
- Gates before a merge of the book branch in `../ScalaBook`: the listing gate green
  (which runs `blood check` and `blood test` on the code it quotes), DocBook
  validation and the id check green, and the EPUB of every edition that exists so
  far clean in epubcheck.
- Gate before publishing an edition: that edition's EPUB clean in epubcheck and
  looked at in Kindle Previewer. One edition does not wait for another.
- Feature 002 is done when all three editions have passed that gate.
- Merge order: the code branch here merges first. The book's listing gate reads
  `blood/`, so the book branch merges only when the code it quotes is on the main
  branch.
- Installing tools from the network and publishing anything outward needs the
  authors' explicit go-ahead.

## Governance

This constitution governs BloodLand work in this repository and in the BloodLand
volume of `../ScalaBook`. Amendments are made by editing this file in a commit that
states the reason, with the version bumped by semantic versioning: MAJOR for a
removed or redefined principle, MINOR for a new principle or section, PATCH for
wording. Every plan's Constitution Check MUST list the eight principles and state
pass or justified exception for each.

**Version**: 1.2.0 | **Ratified**: 2026-12-31 | **Last Amended**: 2027-01-01
