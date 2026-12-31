# Quickstart: BloodLand volume

All commands run in the book repository. Until the branch `bloodland` is merged
that is the worktree `../ScalaBook-bloodland`.

The listing scripts read the code in ScalaLand. They look in `../ScalaLand` unless
`SCALALAND_DIR` names another checkout, and it must be one that has `blood/`. Until
this repository's session branch is merged, set it:

```sh
export SCALALAND_DIR=/path/to/the/ScalaLand/checkout/with/blood
```

```sh
brew install epubcheck                     # once (5.4.0 used); Kindle Previewer from Amazon
scripts/book/sync-blood-listings.py        # report listing drift
scripts/book/sync-blood-listings.py --apply
scripts/book/check-blood-volume.sh         # all gates, changes nothing
scripts/build-bloodland-epub.sh sv         # build/epub/bloodland-sv.epub
```

Translate, after the Swedish text is stable:

```sh
export PATH="/opt/homebrew/bin:$PATH"            # ollama
ollama serve &                                 # local model server; the text stays on this machine
BLOODLAND_PYTHON=.venv/bin/python scripts/translate-bloodland.sh   # po4a, prefill, translate en and uk, regenerate XML
scripts/book/check-blood-volume.sh               # now also checks the translated editions
scripts/build-bloodland-epub.sh all
```

Then open each file in Kindle Previewer and upload to KDP by hand.
