## About this copy (CultureReset)

This is CultureReset's fork of **[dorianorellanobbap/omarchy-jarvis](https://github.com/dorianorellanobbap/omarchy-jarvis)** (default branch `main`). Upstream describes itself as: Wake-word voice assistant for the Omarchy bar: ask out loud, hear the answer. Local wake word + transcription; pluggable agent backend.

- **Why it is here:** A starting point for the voice Jarvis on the Ghost box. The CultureReset commits turn the always-on wake-word assistant into a session runner that starts only on a call, text or remote session.
- **Does anything run from it:** No.
- **Sync state:** This copy branched from upstream commit `8094739` (2026-10-01). Upstream `main` now has 0 commits that are not here, and this copy has 6 commit(s) that upstream does not have (checked 2026-12-07).
- **License:** MIT, from upstream. For updates and issues, use [upstream](https://github.com/dorianorellanobbap/omarchy-jarvis).

Unlike most CultureReset forks, the README below is **not** upstream's. Commit `7de021d` replaced upstream's README (a long guide to the wake-word Omarchy bar plugin) with the short "Jarvis (Ghost Platform)" text that follows this section.

### Changes made in this fork

| Commit | Date | What it does |
|---|---|---|
| `641e71b` | 2026-10-13 | Replaced the wake-word listener with a session-start Jarvis (no always-on mic; starts on call, text or remote session; reads a config file and an allowlist). Adds `daemon/jarvis-session.py`. |
| `3e9618f` | 2026-10-13 | Removed the old always-listening entry point. `daemon/jarvis-listen.py` (about 1,850 lines upstream) is now a 12-line stub that prints "has been removed" and exits with code 1. |
| `a9a719a` | 2026-10-13 | Wired the session runner to call local wrappers for allowlisted actions. |
| `da88487` | 2026-10-13 | Session runner calls the Paperclip and vault wrappers when the allowlist permits; all addresses come from config. |
| `f136c25` | 2026-10-13 | Do not file a Paperclip issue unless the session was given a task. |
| `7de021d` | 2026-11-11 | Rewrote README.md as described above. |

What the fork code does now (`daemon/jarvis-session.py`, 78 lines): `--trigger call|text|remote` is required; optional `--text`, `--task`, `--description`, `--map`. It loads JSON config from `GHOST_CONFIG` (default `/etc/ghost/config.json`) and checks actions against its `allowlist` key. If `append_vault` is allowed it runs `node $GHOST_WRAPPERS/vault.js append <note> jarvis`. With `--map` and `run_app_map` allowed it runs `node $GHOST_BOX/maps.js run <map>`. With `--task` and `post_to_paperclip` allowed it runs `node $GHOST_WRAPPERS/paperclip.js <task> <description>`. Defaults: `GHOST_WRAPPERS=/opt/ghost/ghost-platform/wrappers`, `GHOST_BOX=/opt/ghost/ghost-platform/box`. `daemon/jarvis.service` now runs `jarvis-session.py --trigger remote` with `GHOST_CONFIG` set. `daemon/requirements.txt` was cut to `numpy` and `piper-tts` (`requirements.lock` was not regenerated).

### Gaps and risks in the fork changes

- The README below says Jarvis "transcribes speech locally and speaks replies", but `jarvis-session.py` has no audio, transcription or speech code. It only logs and calls the wrappers.
- The wrappers it calls (`vault.js`, `paperclip.js`, `maps.js`) are not in this repo.
- `install.sh` still installs and runs `jarvis-listen.py --check`, which now exits 1, and never installs `jarvis-session.py`, so install fails and the systemd unit points at a file that is not installed. `Panel.qml`, `config/config.toml.example` and the `tests/` files also still reference the removed listener.

The CultureReset README for this fork follows.

---

# Jarvis (Ghost Platform)

Voice front door on the box.

- No wake word.
- No always-on microphone.
- Starts only when a session starts: phone call answered, text arrived, or remote / web app connected.
- Transcribes speech locally and speaks replies.
- Runs only actions on the allowlist.
- Does not choose which agent or workflow runs. That is Paperclip’s job when the task needs the orchestrator.
- Runs local app maps directly on the box.
- All addresses come from the single config file.

## Session start

```sh
python jarvis-session.py --trigger call
python jarvis-session.py --trigger text
python jarvis-session.py --trigger remote
```

The systemd unit does not hold a microphone open. A session trigger (call answer script, SMS arrival, or web app connect) starts the process for that session only.

## Config

Reads `GHOST_CONFIG` (default `/etc/ghost/config.json`). Wrappers and this process only read that file. Change a URL to move a service. No code change.

## Allowlist

Anything not listed does not run. Paperclip is posted to only when the task needs the orchestrator. App maps stay on the box and never go to Paperclip.

This replaces the previous always-listening implementation.
