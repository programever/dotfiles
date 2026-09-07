# dotfiles

Iker's macOS workstation config. Everything here is **symlinked** into `$HOME` /
`~/.config`, so editing a file in this repo changes the live setup — no build step.

Fresh machine? Follow [Setup.md](Setup.md) top to bottom.

## Layout

| Path | Linked to | What |
|---|---|---|
| `.zshrc`, `antigen.zsh` | `~/.zshrc` | zsh + antigen bundles (vi-mode, autosuggestions, spaceship) |
| `.tmux.conf` | `~/.tmux.conf` | tmux |
| `tmuxinator/` | `~/.config/tmuxinator` | one session YAML per project (`runner start:work` launches the daily set) |
| `init.lua` | `~/.config/nvim/init.lua` | Neovim (Lazy) |
| `.gitconfig`, `.gemrc` | `~/.gitconfig`, `~/.gemrc` | git, ruby gems |
| `.gitui-keys.ron`, `.gitui-theme.ron` | `~/.config/gitui/` | gitui keys + theme |
| `ranger/` | `~/.config/ranger` | ranger file manager |
| `snippets/` | — | editor snippets (Elm) |
| `Runnerfile.sh` | — | `runner` tasks: `start:work`, `start:ts-bedrock` |
| `pyenv/`, `Note/` | — | git-ignored: local python venv (pynvim), symlinks into `~/Dropbox/Note` |

## Claude Code context and memory

Not in this repo. Since 2026-09-07 they live in the private `alpha` repo
(`~/Workspace/alpha`): Beta's rules in `beta/CLAUDE.md` (linked as
`~/Workspace/CLAUDE.md`) and memory in `beta/memory/` (linked as
`~/.claude/projects/-Users-iker-Workspace/memory`). See `Setup.md` for the links.

There is deliberately no `~/.claude/CLAUDE.md`: Claude Code is only used inside
`~/Workspace`, and a global file would load the same content twice.

Secrets (`~/.ssh`, `~/.aws`, `~/.zsh_secrets`) are **not** in this repo — they are
restored from Dropbox, see Setup.md.
