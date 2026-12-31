# Contract: edition metadata

Every edition carries, on the title page and in the EPUB package metadata:

- Authors, in this order: Anthony Lundberg, Örjan Lundberg, Olle Kullberg (`file-as`: "Lundberg, Anthony", "Lundberg, Örjan", "Kullberg, Olle").
- `dc:language`: `sv`, `en` or `uk`, matching `xml:lang` on the root.
- Title and subtitle in that language (working title "BloodLand" in all three).
- A unique identifier per edition (a UUID until an ISBN exists), stable across rebuilds.
- Publication date and a modified timestamp.
- Cover image, navigation document, and a table of contents reaching every chapter.

Author names are never translated or transliterated by the tooling; the Ukrainian
edition's spelling of the names is the authors' decision.
