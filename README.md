# media-core

Decides when two catalogues mean the same release, and defines the file they
hand each other. Python, standard library only.

```python
>>> from media_core.names import key
>>> key("The Beatles", "Revolver (Super Deluxe)")
('beatles', 'revolver')
>>> key("Beatles", "Revolver")
('beatles', 'revolver')
>>> key("Radiohead", "OK Computer - Remastered 2011")
('radiohead', 'ok computer')
>>> key("The The", "The The")
('the', 'the the')
```

A streaming service and a collection database share no identifier: no ISRC in the
export, no MBID, no release id. That leaves the name, and the two ways to be
wrong do not cost the same. A false match writes to a real account or hides a
record from a queue forever. A missed match shows something twice. So the rules
strip edition noise and little else.

```bash
pip install "media-core @ git+https://github.com/gr8monk3ys/media-core@v0.1.1"
```

Python 3.11 or newer. No network, no account, no data.

## What is in it

It exists because five tools that sync music, film and book collections stay
separate programs but have to agree on names and files. Two of them, for Spotify
and Discogs, import it today.

**`media_core.names`** decides identity.

| Function | `In Utero (Deluxe Edition)` becomes | For |
|---|---|---|
| `normalise` | `in utero` | comparing |
| `strip_edition` | `In Utero` | a search query, where spelling matters |
| `fold` | `in utero deluxe edition` | asking whether a title was already plain: `fold(t) == normalise(t)` |

`strip_article` drops a leading article, and `key` applies it to the artist only.
Catalogues disagree about "The Beatles", but an article can be the whole title.

**`media_core.paths`** says where the shared files live.

| Function | Variable | Default |
|---|---|---|
| `music_dir()` | `MUSIC_DIR` | `~/.music` |
| `movies_dir()` | `MOVIES_DIR` | `~/.movies` |
| `books_dir()` | `BOOKS_DIR` | `~/.books` |

Read on every call, never at import. An empty value counts as unset, because
`export MUSIC_DIR=` is a shell accident and would otherwise write the collection
into whatever directory the tool started in.

**`media_core.export`** writes the envelope and refuses the wrong one.

```python
>>> from media_core.export import build_export, read_export, write_export
>>> doc = build_export("discogs/1", "2026-12-30", collection=[{"title": "Revolver"}])
>>> path = write_export(doc, "/tmp/music/discogs.json")
>>> read_export(path, "discogs/1")["collection"]
[{'title': 'Revolver'}]
>>> read_export(path, "discogs/2")
Traceback (most recent call last):
  ...
media_core.export.ExportError: /tmp/music/discogs.json declares schema 'discogs/1'; this build reads 'discogs/2'.
```

The reader is a different program than the writer, and "no rows" is the one
answer it must never reach by accident. Writes are atomic: a sibling file, then a
rename.

## The corpus is the specification

[`tests/fixtures/name_normalisation_corpus.json`](tests/fixtures/name_normalisation_corpus.json)
holds 41 names with their exact expected output. It is the definition of correct
here. Three repos once carried identical copies of these functions, kept in step
only by the same corpus pasted into each test suite. The copies are gone and the
corpus stayed.

Changing a case changes what matching means everywhere downstream. Treat the file
as an interface.

## What it gets wrong

- Accents are kept, so `Ágætis byrjun` and `Agaetis Byrjun` do not match.
- Any trailing bracket goes, so a record marked `(Live)` matches the studio one.
- A name made only of punctuation becomes empty. `!!!` and `( )` cannot be told
  apart.

<details>
<summary>The envelope in detail</summary>

The fields are `schema`, `generated_at`, an optional `username`, your sections in
the order you pass them, and an optional `coverage` last. `generated_at` is a
string you supply, so building an export is a pure function and a test needs no
clock. The rows are yours to build.

The schema string is opaque. Every tool so far spells it `name/N`, but that is
their convention. `read_export` compares it and never parses it.

The five tools wrote this envelope independently and agreed on everything except
indentation, `ensure_ascii` and a trailing newline. Each of those is a keyword
argument whose default is what the majority already wrote:

| | `indent` | `ensure_ascii` | trailing newline |
|---|---|---|---|
| default (rym, goodreads, letterboxd) | `1` | `False` | yes |
| discogs | `1` | `True` | no |
| spotify | `None` | `True` | no |

A tool passing its own values keeps its file byte-identical, so adopting this
package is a diff in the code and none in the output.

</details>

## Development

```bash
uv sync --dev
uv run pytest
uv run ruff check .
uv run mypy
```

## Licence

[MIT](LICENSE). Made by [Lorenzo Scaturchio](https://lscaturchio.xyz).
