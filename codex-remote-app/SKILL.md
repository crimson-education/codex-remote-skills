---
name: codex-remote-app
description: "Manage Crimson remote workspace runtime processes via codex-remote-app (web/api/scheduler/all), including startup order, DB prechecks, and common troubleshooting."
---

# Codex Remote App

Use this skill after remote workspace is connected and repository bootstrap is done (or can be auto-bootstrapped by `codex-remote-app`).

## Purpose

Run and manage app processes inside remote workspace for `crimson-app`:

1. `web`
2. `api`
3. `scheduler`
4. `all` (ordered startup)

## Command Interface

1. Start app(s):
   - `codex-remote-app up --repo crimson-app --app web|api|scheduler|all`

2. Stop app(s):
   - `codex-remote-app down --repo crimson-app --app web|api|scheduler|all`

3. Optional flags for `up`:
   - `--skip-get-env`
   - `--skip-install`

4. Help:
   - `codex-remote-app --help`

## Runtime Behavior

1. Repository profile is currently fixed to `--repo crimson-app`.
2. If repository is missing, tool auto-runs `codex-remote-init`.
3. `npm run get-env` is best-effort (warning only on failure).
4. For `api`, `scheduler`, `all`, tool checks DB env and DB TCP reachability before startup.
5. `up --app all` starts in deterministic order:
   - `api` -> `scheduler` -> `web`
6. PID/log files are written to:
   - `${WORKSPACE_DIR}/.codex-remote-app`

## Recommended Usage Flow

1. Initialize repository (explicitly or rely on auto-bootstrap):
   - `codex-remote-init`
2. Start full stack:
   - `codex-remote-app up --repo crimson-app --app all`
3. If only frontend needed:
   - `codex-remote-app up --repo crimson-app --app web`
4. Stop all when done:
   - `codex-remote-app down --repo crimson-app --app all`

## Quick Checks

1. Confirm process status by pid files:
   - `ls -la ${WORKSPACE_DIR}/.codex-remote-app/*.pid`
2. Tail logs:
   - `tail -f ${WORKSPACE_DIR}/.codex-remote-app/crimson-app-api.log`
   - `tail -f ${WORKSPACE_DIR}/.codex-remote-app/crimson-app-scheduler.log`
   - `tail -f ${WORKSPACE_DIR}/.codex-remote-app/crimson-app-web.log`

## Troubleshooting

1. DB precheck failed (`api`/`scheduler`/`all`):
   - verify `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_DATABASE`
   - verify per-user Postgres service is Ready
2. Dependency install is too slow:
   - use `--skip-install` only if deps are already present
3. `npm run get-env` fails:
   - startup continues; fix AWS/env permissions separately if needed
4. App fails immediately after start:
   - inspect app log in `${WORKSPACE_DIR}/.codex-remote-app/`

## Safety Notes

- Do not place real tokens/keys in skill docs.
- Use placeholders in all examples when sharing publicly.
