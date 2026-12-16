# dotfiles

Managed with [chezmoi](https://www.chezmoi.io/). Holds config only; software is installed by [err53/provisioning](https://github.com/err53/provisioning).

```sh
chezmoi init --apply https://github.com/err53/dotfiles.git
```

| File | Purpose |
|---|---|
| `~/.zprofile` | Homebrew environment (macOS) |
| `~/.zshrc` | mise, fzf, zoxide, Atuin and Starship, each only if installed |
| `~/.gitconfig` | Name, GitHub noreply email, `main` as the default branch |
| `~/.ssh/config` | 1Password SSH agent (macOS) |
| `~/.config/starship.toml` | Starship prompt, No Nerd Font preset |
| `~/Library/Application Support/Code/User/settings.json` | VS Code: Berkeley Mono, AI features off (macOS) |
| `~/.config/nvim` | Neovim, based on kickstart.nvim |

## Machine-specific config

Each shared file also loads an optional, unmanaged local file: `~/.zshrc.local`, `~/.zprofile.local`, `~/.gitconfig.local` and `~/.ssh/config.local`. Put anything that only belongs on one machine there.

To keep a machine's own VS Code settings, add this to `~/.config/chezmoi/chezmoi.toml`:

```toml
[data]
    vscode_settings_local = true
```
