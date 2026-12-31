<!--
Sync Impact Report
Version change: (template) → 1.0.0
Modified principles: none (first ratification)
Added sections: Core Principles I–VIII, Technology and Scope Constraints,
  Workflow and Quality Gates, Governance
Removed sections: none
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
  standalone volume (`bloodland.xml`, `chap/blood/`, `po-blood/`, `po4a-blood.cfg`),
  following the RustLand volume.
- Book format: DocBook 5.2, built to EPUB 3 per language and validated with
  epubcheck. Publishing to KDP is done by the authors by hand.
- Code scope starts with `scalaland_scala3_enum`, `_trait`, `_func` and `_generic`.
- No German edition of this volume.

## Workflow and Quality Gates

- Work is specified with Spec Kit: spec, plan and tasks under `specs/`. The overall
  plan is `BLOODLAND_PLAN.md`.
- A spike (one chapter of code and one chapter of prose) precedes the rest; its
  findings are written back into the specs before further work.
- Gates before merge: `sbt test` green, `blood check` + `blood lint` + `blood test`
  green, the listing gate green, DocBook validation and the id check green,
  epubcheck clean for all three languages.
- Installing tools from the network and publishing anything outward needs the
  authors' explicit go-ahead.

## Governance

This constitution governs BloodLand work in this repository and in the BloodLand
volume of `../ScalaBook`. Amendments are made by editing this file in a commit that
states the reason, with the version bumped by semantic versioning: MAJOR for a
removed or redefined principle, MINOR for a new principle or section, PATCH for
wording. Every plan's Constitution Check MUST list the eight principles and state
pass or justified exception for each.

**Version**: 1.0.0 | **Ratified**: 2026-12-31 | **Last Amended**: 2026-12-31
