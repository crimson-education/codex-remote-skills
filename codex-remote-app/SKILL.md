---
name: codex-remote-app
description: "Default runtime launcher for Crimson remote workspace. With no user input, bring up full stack (api/scheduler/web), install dependencies, run get-env, run API migration, and provide Postgres pod connection guidance."
---

# Codex Remote App

Use this skill after remote workspace is connected.

## Default Behavior (No Extra User Input)

When user does not provide a specific app/action, treat this skill as **full startup mode**:

1. ensure repo is initialized (`codex-remote-init`)
2. install dependencies (root + required packages)
3. run `get-env`
4. verify DB points to workspace Postgres service
5. run API database migration
6. start all services (`api -> scheduler -> web`)

Default command path:

1. `codex-remote-app up --repo crimson-app --app all`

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

## Standard Bring-Up Playbook

If user says “start” or gives no extra details, run this sequence:

1. `codex-remote-init`
2. `cd /home/dev/workspace/crimson-app`
3. `npm ci`
4. `npm run install-all -- --legacy-peer-deps` (if required by package compatibility)
5. `npm run link-all`
6. `npm run link-build`
7. `npm run get-env`
8. verify DB env still points to workspace postgres service
9. `cd services/api && npm run migration`
10. `cd /home/dev/workspace/crimson-app && codex-remote-app up --repo crimson-app --app all`

If `npm run get-env` is blocked by AWS permission, continue with startup using existing env and report warning.

## DB Variable Priority (Important)

1. Kubernetes-injected process env (`DB_*`) has highest priority.
2. `local.env` loaded by `dotenv` should not override already-set process env.
3. Do not `source local.env` into shell before migration/start unless intentionally overriding values.

## Runtime Behavior

1. Repository profile is fixed to `--repo crimson-app`.
2. If repository is missing, tool auto-runs `codex-remote-init`.
3. For `api`, `scheduler`, `all`, tool checks DB env and DB TCP reachability before startup.
4. `up --app all` starts in deterministic order:
   - `api` -> `scheduler` -> `web`
5. PID/log files are written to:
   - `${WORKSPACE_DIR}/.codex-remote-app`

## How To Connect To The Dedicated Postgres Pod

Workspace is expected to use DB env vars injected by Helm:

1. `DB_HOST` (usually `<workspace-release>-postgres` service DNS)
2. `DB_PORT` (usually `5432`)
3. `DB_USER`
4. `DB_PASSWORD`
5. `DB_DATABASE`

Quick checks from workspace shell:

1. `echo "$DB_HOST:$DB_PORT $DB_USER $DB_DATABASE"`
2. `timeout 3 bash -lc '>/dev/tcp/$DB_HOST/$DB_PORT' && echo ok || echo failed`

Optional direct SQL check (if `psql` is installed):

1. `PGPASSWORD="$DB_PASSWORD" psql -h "$DB_HOST" -p "$DB_PORT" -U "$DB_USER" -d "$DB_DATABASE" -c 'select 1'`

Kubernetes-side checks:

1. `kubectl -n codex get pods,svc | grep postgres`
2. verify workspace release points to its own postgres service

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
   - verify per-user Postgres pod/service is Ready
2. Migration fails due to missing modules:
   - complete install/link flow before rerunning migration
3. Private npm package 404/401:
   - verify `~/.npmrc` and registry auth secret wiring
4. `npm run get-env` fails:
   - startup can continue; fix AWS permission separately
5. App fails immediately after start:
   - inspect logs in `${WORKSPACE_DIR}/.codex-remote-app/`

## Safety Notes

- Do not place real tokens/keys in skill docs.
- Use placeholders in all examples when sharing publicly.
