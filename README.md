# Dotfiles

This repository uses chezmoi. The `chezmoi/` directory contains the managed configuration.

## Set up on another Mac

Install Git and chezmoi. With Homebrew:

```sh
brew install chezmoi
```

### If `~/.dotfiles` already exists

Update the checkout with your normal Git workflow if needed, then initialize chezmoi:

```sh
chezmoi --source "$HOME/.dotfiles" init
```

### If `~/.dotfiles` does not exist

```sh
git clone https://github.com/relomy/dotfiles.git "$HOME/.dotfiles"
chezmoi --source "$HOME/.dotfiles" init
```

### Review and apply

```sh
chezmoi diff
chezmoi apply
```

Chezmoi does not make automatic backups of existing files. Review the diff and back up any files you may want to keep before applying. The setup installs Prezto if it is missing; install bat, Ghostty, Starship, GNU sed (`brew install gnu-sed`, used only in AI agent shells), and optional shell tools separately. The bat config selects Catppuccin Mocha. These configs currently assume macOS.

Machine-specific shell settings belong in `~/.zshrc.local`, which the shared zsh config sources when present. For example, keep Jira authentication and work-only aliases in that file on the work Mac. It is intentionally not managed by this repo, so those settings do not appear on personal Macs. Headroom should install and manage its own shell integration locally rather than having generated integration code in the shared templates.
