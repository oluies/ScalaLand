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
- Doc comments are stripped, attributes kept, the block left-aligned.
- `sync-blood-listings.py` reports, `--apply` rewrites the listing, `--check` exits 1 on drift or on an unmarked `blood` listing.
- A listing that must not compile is marked `<!-- blood: rejected <diagnostic_code> -->` and is checked by compiling it and expecting that code.
