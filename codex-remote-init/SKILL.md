---
name: codex-remote-init
description: "Initialize a connected remote workspace repository by running codex-remote-init, with optional branch/target overrides, and apply setup-hooks.sh automatically when present."
---

# Codex Remote Init

Use this skill after the user has already connected to remote workspace via Codex Remote Connection.

## Purpose

Run `codex-remote-init` inside remote workspace to:

1. clone/sync repository
2. checkout requested branch (optional)
3. run `setup-hooks.sh` when the repository provides it

For repositories without `setup-hooks.sh`, hooks step is skipped automatically.

## Default Behavior

`codex-remote-init` with no arguments will:

1. target `https://github.com/crimson-education/crimson-app.git`
2. use `${WORKSPACE_DIR}/crimson-app`
3. sync existing repo or clone if missing
4. run `setup-hooks.sh` if present

## Commands

1. Default init:
   - `codex-remote-init`

2. Init with branch:
   - `codex-remote-init --branch <branch-name>`

3. Custom repo and directory:
   - `codex-remote-init --repo https://github.com/<org>/<repo>.git --dir ~/workspace/<repo>`

4. Show help:
   - `codex-remote-init --help`

## Post-Init Checks

1. `pwd` points to expected repository directory
2. `git remote -v` shows expected remote
3. `git branch --show-current` matches expected branch
4. if hooks script exists, verify hooks path:
   - `git config --get core.hooksPath`

## Troubleshooting

1. Directory exists but is not a git repo:
   - move/clean target directory, then rerun command
2. Branch missing remotely:
   - fetch and create local branch, or run with existing branch
3. Hooks not installed:
   - confirm repo has `setup-hooks.sh`
   - run `bash setup-hooks.sh` manually from repo root

## Safety Notes

- Do not include tokens or private keys in command arguments.
- Rely on pre-configured workspace credentials.
