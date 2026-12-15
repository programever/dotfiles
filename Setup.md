# 0. Backup (run on the OLD machine, before migrating)
Copy secrets into ~/Dropbox/Documents/Migrating and wait until Dropbox has synced:

cp -R ~/.ssh/ ~/Dropbox/Documents/Migrating/ssh
rm -rf ~/Dropbox/Documents/Migrating/ssh/agent   # runtime folder, not a secret
cp -R ~/.aws/ ~/Dropbox/Documents/Migrating/aws
cp -R ~/.gnupg/ ~/Dropbox/Documents/Migrating/gnupg
cp ~/.zsh_secrets ~/Dropbox/Documents/Migrating/zsh_secrets
cp ~/.npmrc ~/Dropbox/Documents/Migrating/npmrc
cp ~/.config/pushover/keys ~/Dropbox/Documents/Migrating/pushover-keys
cp ~/.config/opus-fable-review/fable-api-key ~/Dropbox/Documents/Migrating/fable-api-key
~/Workspace/alpha/beta/bin/claude-config save   # then commit and push the alpha repo

Also:
- FileZilla: File → Export → Site Manager entries → save as ~/Dropbox/Documents/Migrating/FileZilla.xml
- Rectangle: Settings → Export config → save as ~/Dropbox/Documents/Migrating/RectangleConfig.json
- ~/Workspace: push every git repo, or zip the whole folder (skip node_modules) into Dropbox.
- ~/Dropbox/Note is already in Dropbox — nothing to do.

# 1. Dropbox first
Install Dropbox and sign in. Wait until these are synced before anything else:
- ~/Dropbox/Documents/Migrating  (ssh, aws, zsh_secrets)
- ~/Dropbox/Note

# 2. Presetup
- Install Xcode (App Store), then `xcode-select --install`
- Install brew
- Install nvm, then the Node versions the projects pin (papa=22, ts-bedrock=24):
  `nvm install 20 && nvm install 22 && nvm install 24 && nvm alias default 22`
- Install latest rust (rustup), then `rustup component add rust-analyzer`
- `brew tap hashicorp/tap`
- `brew install android-platform-tools stylemistake/formulae/runner tmuxinator tmux neovim python3 gh fzf fd bat ripgrep git-delta git-lfs tree-sitter tree-sitter-cli stylua lua-language-server gitui ranger hashicorp/tap/terraform antigen bash coreutils gum jq awscli httpie just gnupg ffmpeg watchman cocoapods fastlane mysql-client@8.4 sqlcmd code2prompt yt-dlp`
- `brew install --cask font-fira-code-nerd-font ngrok localxpose vlc tailscale`
- `npm install -g neovim @fsouza/prettierd typescript typescript-language-server vscode-langservers-extracted elm elm-test elm-format @elm-tooling/elm-language-server`
- Install Docker Desktop (papa needs it)
- Install Claude desktop app

# 3. Restore secrets
mkdir ~/.ssh
cp -r ~/Dropbox/Documents/Migrating/ssh/* ~/.ssh
chmod 700 ~/.ssh && chmod 600 ~/.ssh/* && chmod 644 ~/.ssh/*.pub

mkdir ~/.aws
cp -r ~/Dropbox/Documents/Migrating/aws/* ~/.aws

mkdir ~/.gnupg
cp -r ~/Dropbox/Documents/Migrating/gnupg/* ~/.gnupg
chmod -R go-rwx ~/.gnupg

cp ~/Dropbox/Documents/Migrating/zsh_secrets ~/.zsh_secrets

cp ~/Dropbox/Documents/Migrating/npmrc ~/.npmrc

mkdir -p ~/.config/pushover ~/.config/opus-fable-review
cp ~/Dropbox/Documents/Migrating/pushover-keys ~/.config/pushover/keys
cp ~/Dropbox/Documents/Migrating/fable-api-key ~/.config/opus-fable-review/fable-api-key
chmod 600 ~/.config/pushover/keys ~/.config/opus-fable-review/fable-api-key

- Dropbox does not keep Unix file permissions, so the chmod lines matter: ssh refuses keys that other users can read.

# 4. Make symbolic links
Restore ~/Workspace first (unzip the backup, or clone each repo — dotfiles and the private `alpha` repo are needed for the links below; ts-bedrock-validator is a private repo).

mkdir ~/Workspace/dotfiles/Note
ln -s ~/Dropbox/Note/* ~/Workspace/dotfiles/Note

mkdir -p ~/.config/gitui
ln -s ~/Workspace/dotfiles/.gitconfig ~/.gitconfig
ln -s ~/Workspace/dotfiles/.zshrc ~/.zshrc
ln -s ~/Workspace/dotfiles/.tmux.conf ~/.tmux.conf
ln -s ~/Workspace/dotfiles/.gemrc ~/.gemrc
ln -s ~/Workspace/dotfiles/ranger ~/.config/ranger
ln -s ~/Workspace/dotfiles/.gitui-keys.ron ~/.config/gitui/key_bindings.ron
ln -s ~/Workspace/dotfiles/.gitui-theme.ron ~/.config/gitui/theme.ron
ln -s ~/Workspace/dotfiles/tmuxinator ~/.config/tmuxinator
ln -s ~/Workspace/dotfiles/init.lua ~/.config/nvim/init.lua

## Claude Code (Beta's rules, memory, settings and skills, from the private `alpha` and `ai-tools` repos)
Clone both repos first: `alpha` to ~/Workspace/alpha, `ai-tools` to ~/Workspace/ai-tools. Then:

~/Workspace/alpha/beta/bin/claude-config restore
~/Workspace/alpha/beta/bin/claude-config check

- `restore` makes the soft links: ~/Workspace/CLAUDE.md, Beta's memory folders, ~/.config/beta, and one skill link in ~/.claude/skills for each tool in ai-tools.
- `restore` also copies ~/.claude/settings.json (model, effort, auto-compact size, Remote Control, phone push, plugins) and ~/.claude/scheduled-tasks back from the repo. These two are copies, not links, because Claude Code refuses to save its settings through a link. An old file in the way goes to ~/.claude/backups first.
- `check` must say `ok` on every line.
- The memory paths come from the Workspace path. They only work if Workspace is at ~/Workspace.
- `~/.config/beta` holds Beta's secret token for SSH calls from alpha (`beta/oauth-token`, not in git). Make a new one with `claude setup-token` and save it in that file.
- Secret files that are not in any repo. Copy them in step 0 and step 3, or make new ones: `~/.config/pushover/keys` (the Pushover keys), `~/.config/opus-fable-review/fable-api-key` (the API key for Fable reviews).
- Set by hand in the Claude desktop app (Settings → Code): "Connect new sessions to Remote Control" on, and Opus 5.5 picked in the model menu.
- Alpha (the Ubuntu box) uses the same repo: `alpha/CLAUDE.md` and `alpha/memory/`.

## Magenta (nvim AI plugin: sandbox rules, skills, scripts)
ln -s ~/Workspace/dotfiles/magenta ~/.magenta

# 5. 1Password
brew install --cask 1password-cli
- Open the 1Password desktop app.
- Go to Settings (⌘ ,) → Developer.
- Turn on "Integrate with 1Password CLI".

# 6. Claude Code CLI
brew install --cask claude-code
claude auth login
- Needed on top of the Claude desktop app: the app's login is not shared with the standalone `claude` binary, and headless `claude -p` (used by `~/Workspace/ts-bedrock-validator/bin/validate.sh`) needs its own login.
- Check with `claude auth status` (expect `"loggedIn": true`).

# 7. python3
cd ~/Workspace/dotfiles
mkdir ./pyenv
python3 -m venv ./pyenv
source ./pyenv/bin/activate
pip install pynvim

# 8. Neovim
Run :checkhealth ensure it is OK
Run :Lazy ensure it is OK

# 9. Iterm
- Preference -> Profile -> Keys -> Keys mapping - Add Shift+Return to Send Hex Code: 0x1B
- Preference -> Geneal -> Selection -> Applications in terminal may access clipboard
- Preference -> Profile -> Text -> Font use FiraCode Nerd and Use ligatures -> Font size 14
