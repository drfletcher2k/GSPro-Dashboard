# AGENTS.md: gspro-dashboard

> Hub rules first: read `C:\AI-Hub\AGENTS.md`, then this file, then `docs/agent/STATUS.md`. (Codex and Gemini do not load the hub file automatically.)

## Project Context & Ownership
- Canonical path: `C:\AI-Hub\projects\gspro-dashboard` on `DESKTOP-V1STLIV`.
- Purpose: Local analytics dashboard for GSPro portal round data, auto-deployed to GitHub Pages.

## Critical Invariants
- Do not print or store secrets, tokens, or credential-bearing URLs in repo docs or logs.
- Preserve user data and live-service state unless the user approves a scoped change.

## Runtime & Entry Points
- Runtime: Python 3.8+, stdlib only (no `requirements.txt`); Windows sim PC; output is static `index.html` served by GitHub Pages.
- `update.py`: full pipeline (fetch -> filter -> transform -> `data/latest.json` -> regenerate `index.html`); no git.
- `watcher.py`: long-running; on round-end log line, GSPro exit, `Ctrl+Alt+G`, or safety-net timer calls `runner.py` (check for new rounds -> `update.py` -> `auto_push.py`).
- `update_now.py` / `update_now.bat` / `manual_update_and_push.ps1` (+ `.vbs` hidden launcher): unconditional regenerate + push; shares `runner.py` lock with the watcher.
- `.github/workflows/pages.yml`: deploys on push to `main` touching `index.html`, `data/latest.json`, or `data/last_updated.json`.

## Standard Build, Test, Lint, And Run Commands
- Full update (no push): `python update.py`
- Validate output: `python validate.py` (holeCount, no dup player/round, required fields, MIN_ROUNDS, size < 200 KB)
- Background auto-update: `python watcher.py`; discover GSPro round-end log line: `python watcher.py --tail`
- Manual update + push: `python update_now.py`
- Local preview: `python -m http.server 8080` -> `http://localhost:8080/index.html`
- No lint config or unit test suite; `validate.py` is the check.

## Architecture Summary
- Pipeline: `fetch.py` -> `data/raw.json` -> `filter.py` -> `data/filtered.json` -> `transform.py` -> `data/transformed.json` -> `update.py` -> `data/latest.json` + `data/last_updated.json` -> `gen_dashboard.py` -> `index.html`.
- Qualifying round: 18 holes, no Par 3 tee, `roundId` shared by 2+ players, player has >= `MIN_ROUNDS` (5; duplicated in `filter.py`, `validate.py`, `gen_dashboard.py` JS).
- `auto_push.py` commits/pushes the three deploy files; branch via `GIT_PUSH_BRANCH` (default `main`). Watcher env vars: see `README.md`.
- Browser page polls `data/last_updated.json` every 60 s and reloads on newer timestamp.
- Credentials live in `.env` (from `.env.example`); never print or commit them.
- `auto-push.bat` is legacy (stale OneDrive path, `git add .`, force push); do not run.
- Branch `kitchen-wip-2026-09-23` holds unmerged Kitchen WIP (MIN_ROUNDS 5->10, `data/manual_rounds.json`).

## Secondary Docs
- Historical logs, audits, and post-mortems: `docs/agent/HISTORY.md`.
