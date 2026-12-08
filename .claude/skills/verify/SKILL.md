---
name: verify
description: Installs media-core from the lockfile and calls its three public modules (names, paths, export) from Python to confirm they return the documented values.
---

# Verify media-core

A library with no server and no CLI, so running it means importing it.

Install exactly what CI installs: `uv sync --locked --dev`

Exercise the public API:

```sh
uv run python -c '
from media_core.names import normalise, key, fold
from media_core import paths, export
print(normalise("In Utero (Deluxe Edition)"))
print(normalise("OK Computer - Remastered 2011"))
print(key("The Beatles", "Revolver"))
print(fold("In Utero (Deluxe Edition)"))
print(paths.music_dir())
print(export.build_export.__name__, export.write_export.__name__, export.read_export.__name__)
'
```

Expected:

```
in utero
ok computer
('beatles', 'revolver')
in utero deluxe edition
<home>/.music            (unless its env var overrides it)
build_export write_export read_export
```

Then the corpus, which is the definition of correct for `normalise()`:
`uv run pytest tests/test_names.py` must pass (90 tests) with no case edited to fit.
