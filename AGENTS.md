# Watcher Audio

Python service (FastAPI) that finds, loudens and (when proven safe) cleans the sound of a BirdNET-Go detection and serves a preview to the Watcher app. Called Kestrel Audio before 0.4.0 (renamed with its parent project, Kestrel -> Watcher).

## Layout
- `watcher_audio/` the package (`python -m watcher_audio`); `server.py` API, `pipeline.py` ties the steps together, `manager.py`/`worker.py` run models in a separate process.
- `tests/` pure-logic and HTTP tests; `tools/` icon render, MixIT conversion, smoke test; `unraid/watcher-audio.xml` Unraid template; `docs/api.md` HTTP API.
- Env vars are `WATCHER_AUDIO_*`, header `X-Watcher-Audio-Key`, DB `watcher-audio.db`.

## Tests
`pip install -r requirements-dev.txt` in a venv, then `pytest -q` from the repo root.

## Release
Run the **build-and-push** GitHub workflow (`.github/workflows/docker.yml`) with `version` (X.Y.Z) and `notes`: it tests, builds, smoke-tests, pushes `ghcr.io/nphil/watcher-audio:X.Y.Z` and `:latest`, and publishes the GitHub Release. See README "For developers".

## Deployment
Runs as an Unraid container on the home server (port 8787, template `unraid/watcher-audio.xml`, app data
`/mnt/nvme/appdata/watcher-audio`). Live since 19 December 2026 on 0.4.0, together with Watcher 2.0.3 in Home Assistant
(the two must match: 0.4.0+ accepts only the `X-Watcher-Audio-Key` header).
