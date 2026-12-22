# Feature map

`media-core` is a library with no CLI, so each row imports a public module. Run from the
repo root after `uv sync --locked --dev`. No network or account.

| Feature | Check | Expect |
|---|---|---|
| Match release names | `uv run python -c 'from media_core.names import key, normalise; print(normalise("In Utero (Deluxe Edition)"), key("The Beatles", "Revolver"), sep=" \| ")'` | `in utero \| ('beatles', 'revolver')` |
| Shared directories | `MOVIES_DIR=/tmp/m uv run python -c 'from media_core.paths import movies_dir; print(movies_dir())'` | `/tmp/m` |
| Export round trip | `uv run python -c 'import tempfile; from media_core.export import build_export, read_export, write_export; p=write_export(build_export("demo/1", "2000-01-01", items=[1]), tempfile.mkdtemp()+"/d.json"); print(read_export(p, "demo/1")["items"])'` | `[1]` |
| Refuse a wrong export version | `uv run python -c 'import tempfile; from media_core.export import build_export, read_export, write_export; p=write_export(build_export("demo/1", "2000-01-01"), tempfile.mkdtemp()+"/d.json"); read_export(p, "demo/2")'` | exit 1, `ExportError: ... declares schema 'demo/1'; this build reads 'demo/2'.` |
