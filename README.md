# Dotfiles (chezmoi + Brewfile + mise + Lima)

Public, reproducible cross-platform machine setup for macOS hosts and isolated Linux Lima VMs.
Contains **no secrets**, **no personal email addresses**, **no AI harness config** (managed separately in `pi-config`), and **no company-specific configuration**.

## Contents

- `Brewfile`: macOS Homebrew packages and apps (`chezmoi`, `mise`, `lima`, `ghostty`, `tmux`, etc.)
- `dot_zshrc.tmpl`, `dot_zprofile.tmpl`, `dot_tmux.conf`, `dot_gitconfig.tmpl`: cross-platform shell and git base
- `dot_local/bin/executable_ssh-init`: provider-agnostic script (`ssh-init <host> <email> [ed25519|rsa]`) to generate a dedicated SSH key for any Git/SSH host, register it in `~/.ssh/config`, and copy the public key to the clipboard (`pbcopy` / OSC 52)
- `dot_config/mise/config.toml`: global runtime default (`node = "24"`) + idiomatic version file support (`.nvmrc`, `.python-version`)
- `dot_config/git/ignore`: global gitignore (keeps `mise.local.toml` untracked in every repo)
- `lima/dev-vm.yaml`: generic isolated Ubuntu 24.04 ARM64 VM template (`vz`, `mounts: []`, `ssh.forwardAgent: false`, native Docker Engine)

## Machine-local overrides (never tracked in Git)

- `~/.gitconfig.local`: machine/VM-specific git overrides
- `~/.zshrc.local`: machine/VM-specific aliases or environment variables

## Bootstrap

Because this repo is public, initial bootstrap clones read-only over HTTPS (no SSH key or credentials required). Once `chezmoi` installs `ssh-init`, generate the dedicated SSH key for that machine/VM.

### New macOS host

```bash
git clone https://github.com/vicprat/dotfiles.git ~/development/personal/dotfiles
brew bundle --file=~/development/personal/dotfiles/Brewfile
chezmoi init --source ~/development/personal/dotfiles --apply

# Create this machine's SSH key and add it to your Git host
ssh-init <git-host> <your-email>

# Optional: switch this repo remote to SSH if you push config edits from this Mac
git -C ~/development/personal/dotfiles remote set-url origin git@<git-host>:vicprat/dotfiles.git
```

### New isolated Linux Lima VM

```bash
git clone https://github.com/vicprat/dotfiles.git ~/dotfiles
chezmoi init --source ~/dotfiles --apply

# Create the single dedicated SSH key for this VM's Git host
ssh-init <git-host> <your-email> [ed25519|rsa]
```
