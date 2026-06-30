---
name: codex-remote-setup
description: "Guide users to connect Codex Remote Connection to the Crimson remote workspace platform using per-user SSH public keys, GitHub PAT, ops-provided SSH endpoint details, local ~/.ssh/config, and local Codex login/API key setup."
---

# Codex Remote Setup

Use this skill when a user needs to set up Codex Remote Connection to Crimson's Kubernetes-based remote workspace.

## Scope

- This skill is for local setup and onboarding workflow only.
- Do not generate or store real secrets in files.
- Always use placeholders in examples.

## Required Inputs

1. User SSH public key file path (for example `~/.ssh/id_ed25519.pub`)
2. User GitHub PAT (user creates it; do not print back)
3. Ops-provided workspace SSH endpoint details:
   - bastion host alias or address
   - workspace host alias or address
   - SSH username (typically `dev`)
   - port (typically `22`)

## Setup Flow

1. **Generate or verify local SSH key pair**
   - Verify: `ls ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub`
   - If missing: `ssh-keygen -t ed25519 -C "<your-email>"`

2. **Provide onboarding materials to ops**
   - Share SSH public key content (`.pub` only)
   - Share that GitHub PAT is ready (do not share PAT in chat or repo)
   - Ask ops for final SSH endpoint information and workspace alias details

3. **Configure local `~/.ssh/config`**
   - Add bastion and workspace entries provided by ops.
   - Example template (replace placeholders):

```sshconfig
Host crimson-bastion
  HostName <bastion-host>
  User <bastion-user>
  IdentityFile ~/.ssh/id_ed25519

Host codex-workspace
  HostName <workspace-host>
  User dev
  Port 22
  IdentityFile ~/.ssh/id_ed25519
  ProxyJump crimson-bastion
  StrictHostKeyChecking accept-new
```

4. **Verify SSH from local terminal**
   - `ssh codex-workspace`
   - Confirm remote login succeeds and shell prompt appears.

5. **Connect in Codex Remote Connection**
   - In Codex app, create/select remote connection for `codex-workspace`.
   - If Codex shows logged-out state, log in to Codex first.

6. **Local Codex auth/API key step**
   - Ensure user is logged in locally in Codex app.
   - If API key mode is required by user policy, user inputs their API key locally in Codex settings/flow.

## Verification Checklist

1. Terminal SSH succeeds (`ssh codex-workspace`)
2. Codex Remote Connection opens workspace shell
3. `gh auth status` works in remote workspace
4. `git pull` from target repo succeeds in remote workspace

## Safety Notes

- Never paste real PAT/private key into docs, repo, or shared chat.
- Only share `.pub` key with ops.
- Use placeholders like `<bastion-host>` in all examples.
