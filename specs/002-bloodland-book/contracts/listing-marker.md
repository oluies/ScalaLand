# Contract: listing marker

A comment line directly before a listing names where its code comes from. The
source is AsciiDoc since 2027-01-01; before that the marker was an XML comment
before a `programlisting`, with the same content.

```asciidoc
// blood: enums/Race.blood enum:Race
[source,blood]
----
...
----

// scala: scalaland_scala3_enum/Race.scala enum:Race
[source,scala]
----
...
----
```

- Paths are relative to `blood/` and to `src/main/scala/com/programmera/` in the code repository.
- `kind:name` selects one item; `Type.method` disambiguates. `file` alone takes the whole file. `excerpt` after the name allows the listing to be a contiguous part of the item.
- All comments (`///` and `//`) are stripped from Blood and Scala listings, attributes are kept, and the block is left-aligned. The code's comments are in English and listings must be identical in all three editions, so what a comment says belongs in the chapter's prose, where it is translated.
- Every `blood` and every `scala` listing must carry a marker; `--check` fails on one without. A Scala example that is not in the repository has to be added there first.
- Kinds for Scala: `def`, `enum`, `class` (also matches `case class`), `object`, `trait`, `type`, `given`, `val`. `def:Avatar.withHitpoints` selects the method inside the enclosing definition.
- Names may be dotted (`fn:Race.generateFeatures`). Kinds for Blood: `fn`, `struct`, `enum`, `trait`, `service`, `layer`, `type`, `impl` (named by trait and type: `impl:std.Show:Avatar`) and `test` (named by its quoted title).
- Blood listing lines are at most 72 columns, measured after the block is left-aligned; the check fails on a longer line. The limit applies to `blood:` listings only. The Scala sources may not be changed and have lines over 72 columns, so a long Scala line is left as it is and wrapped by the reader's device (`white-space: pre-wrap` in the EPUB stylesheet). The figure 72 is provisional until it has been looked at on a device (T010).
- `sync-blood-listings.py` reports, `--apply` rewrites the listing, `--check` exits 1 on drift, on an unmarked `blood` or `scala` listing, or on a Blood line over 72 columns.
- A listing that must not compile is marked `// blood: rejected <diagnostic_code> in <namespace>`. It is a whole definition (a `fn` or a `test`) written in the chapter, not pulled from a file. `--check` puts it in a temporary copy of `blood/` under that namespace, runs `blood check`, and requires that exactly this file is refused with exactly this code. It needs `blood` on the PATH.
