---
name: alpha-server-ubuntu
description: Ubuntu Alpha lives on the home laptop "alpha" (ssh alias alpha-server, user alpha); Remote Control runs as a user service; helper scripts for Mac<->Ubuntu links
metadata:
  type: project
---

Iker has two Alphas (set up 2026-09-04): **Mac Alpha** (me, ~/Workspace, projects)
and **Ubuntu Alpha** (home laptop, hostname `alpha`, Ubuntu 24.04, user `alpha`,
LAN 192.168.123.18, Mac is 192.168.123.9). Reach it with `ssh alpha-server`.
Claude Code there is `~/.local/bin/claude`, same Max account.

- `~/.config/systemd/user/alpha.service` runs `tmux -s alpha` with
  `claude remote-control --name Alpha` in `~/alpha` (linger on). The phone talks
  to it through the Claude app. It shows in my `ListAgents` as "Alpha · Remote Control".
- **Mac -> Ubuntu:** `~/Workspace/alpha/bin/ask-ubuntu "<msg>"` (ssh + headless
  `claude -p`, message on stdin). Verified working.
- **Ubuntu -> Mac:** `~/alpha/bin/ask-mac "<msg>"` on Ubuntu, key
  `~/.ssh/id_ed25519_mac`, forced command `~/Workspace/alpha/bin/mac-alpha-forced-command`.
  Needs Iker to enable Remote Login on the Mac and add
  `~/Workspace/alpha/setup/mac-authorized_keys.line` to `~/.ssh/authorized_keys`
  (both blocked for me).
- **Mac Remote Control:** `tmux -s alpha` in ~/Workspace running
  `env -u ANTHROPIC_API_KEY claude remote-control --name "Mac Alpha"`. The
  `ANTHROPIC_API_KEY` in Iker's shell breaks Remote Control, so always unset it.
- Ubuntu audio: PipeWire installed, speaker sink + built-in mic work, Bluetooth
  powered (hci0). No desktop UI on the server. Plan lives in `~/Workspace/alpha/plan.md`.
- `claude remote-control` (subcommand) is a dashboard that spawns sessions on demand;
  `tmux send-keys` into it does nothing. Use `claude --remote-control` (flag) for an
  interactive session if keystroke injection is ever needed.
