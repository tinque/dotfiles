# dotfiles

Personal dotfiles managed with [chezmoi](https://www.chezmoi.io/).

Secrets are encrypted with [age](https://age-encryption.org/) — this repo is safe to be public.

## What's included

| Tool | Config |
|---|---|
| zsh | `.zshrc` |
| git | `.gitconfig` |
| tmux | `.tmux.conf` |
| WezTerm | `.config/wezterm/` |
| Neovim (LazyVim) | `.config/nvim/` |
| Starship | `.config/starship.toml` |
| lazygit | `.config/lazygit/` |
| opencode | `.config/opencode/` |
| skhd | `.config/skhd/` |
| GPG agent | `.gnupg/gpg-agent.conf` |
| SSH keys | `.ssh/` (private key encrypted) |
| Homebrew | `.Brewfile` |
| Claude Code | `.claude-alk/`, `.claude-assilva/` |
| Codex CLI | `.codex/` |
| OpenCode | `.config/opencode/` |
| Shared AI config | `.config/ai/` |
| Agent skills | `.agents/` |

## Claude Code profiles

Claude Code uses separate configuration directories for the ALK and Assilva accounts:

```sh
claude-alk
claude-assilva
```

After applying the dotfiles, start a new shell or run `source ~/.zshrc`. On macOS,
OAuth credentials are stored in Keychain and namespaced by configuration directory,
so run `claude-alk auth login` and `claude-assilva auth login` once on a new machine
or after migrating from the default `~/.claude` directory.

### MCP servers of the ALK profile

`~/.claude-alk/mcp-servers.json` (encrypted in this repo) lists the MCP servers that
hold a private address. `chezmoi apply` registers them in the ALK profile. They hold
no key: run `/mcp` in `claude-alk` once per machine to sign in to each of them.

On a new machine, install Claude Code, then run `chezmoi apply` again: the servers are
skipped until the `claude` command exists.

To change the list:

```sh
chezmoi edit ~/.claude-alk/mcp-servers.json
chezmoi apply
```

## New machine setup

### 1. Install Homebrew

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/opt/homebrew/bin/brew shellenv)"
```

### 2. Install chezmoi and apply

```sh
brew install chezmoi
chezmoi init git@github.com:tinque/dotfiles.git
```

### 3. Restore the age decryption key

Copy `key.txt` from your Bitwarden vault to:

```
~/.config/chezmoi/key.txt
chmod 600 ~/.config/chezmoi/key.txt
```

### 4. Apply dotfiles

```sh
chezmoi apply
```

This will deploy all configs and automatically import GPG keys on first run.

### 5. Install Homebrew packages

```sh
brew bundle --global
```

### 6. Post-install

- Open WezTerm — tmux starts automatically
- Open Neovim — Lazy will install all plugins on first launch
- Grant Accessibility permission to `skhd` in System Settings > Privacy & Security
- Install tmux plugins: `prefix + I` (capital i) inside tmux

## Maintenance

### Sync local changes back to the source repo

```sh
chezmoi status
chezmoi diff
chezmoi add ~/.claude-alk/{CLAUDE.md,RTK.md,settings.json} \
  ~/.claude-assilva/{CLAUDE.md,RTK.md,settings.json} \
  ~/.codex ~/.config/opencode ~/.agents ~/.Brewfile
```

Review the diff before committing. Do not commit generated runtime files, temporary plans, specs, or secrets that were not intentionally managed.

### Homebrew

```sh
brew update
brew bundle install --global --upgrade
brew bundle check --global --verbose
brew outdated
brew doctor
```

If `brew doctor` reports an obsolete or disabled cask, remove or replace it instead of keeping it in `.Brewfile`.
