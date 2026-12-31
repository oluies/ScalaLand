# Contract: listing marker

A comment directly before a listing names where its code comes from:

```xml
<!-- blood: enums/Race.blood enum:Race -->
<programlisting language="blood"><![CDATA[...]]></programlisting>

<!-- scala: scalaland_scala3_enum/Race.scala enum:Race -->
<programlisting language="scala"><![CDATA[...]]></programlisting>
```

- Paths are relative to `blood/` and to `src/main/scala/com/programmera/` in the code repository.
- `kind:name` selects one item; `Type.method` disambiguates. `file` alone takes the whole file. `excerpt` after the name allows the listing to be a contiguous part of the item.
- All comments (`///` and `//`) are stripped from Blood and Scala listings, attributes are kept, and the block is left-aligned. The code's comments are in English and listings must be identical in all three editions, so what a comment says belongs in the chapter's prose, where it is translated.
- Names may be dotted (`fn:Race.generateFeatures`). Kinds for Blood: `fn`, `struct`, `enum`, `trait`, `service`, `layer`, `type`, `impl` (named by trait and type: `impl:std.Show:Avatar`) and `test` (named by its quoted title).
- Source lines are at most 72 columns; the check fails on a longer line.
- `sync-blood-listings.py` reports, `--apply` rewrites the listing, `--check` exits 1 on drift or on an unmarked `blood` listing.
- A listing that must not compile is marked `<!-- blood: rejected <diagnostic_code> -->` and is checked by compiling it and expecting that code.
