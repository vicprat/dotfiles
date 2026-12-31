# Dotfiles (chezmoi + Brewfile + mise + Lima)

Public, reproducible cross-platform machine setup for macOS hosts and isolated Linux Lima VMs.
Contains **no secrets**, **no personal email addresses**, **no AI harness config** (managed separately in `pi-config`), and **no company-specific configuration**.

## Contents

- `Brewfile`: macOS Homebrew packages and apps (`chezmoi`, `mise`, `lima`, `ghostty`, `font-jetbrains-mono-nerd-font`, `tmux`, `libpq`/`psql`, etc.)
- `Library/Application Support/com.mitchellh.ghostty/config`: macOS Ghostty config (Dracula, JetBrains Mono, `clipboard-write = allow` for OSC 52, `copy-on-select = clipboard`, no auto-tmux so `vm <name>` opens tmux cleanly inside each VM)
- `Library/Application Support/Code/User/{settings.json,keybindings.json}`: macOS VS Code settings (`remote.SSH.defaultExtensions`, Linux `zsh` profile, Nerd Font terminal, right-side panel default) and keybindings
- `dot_zshrc.tmpl`, `dot_zprofile.tmpl`, `dot_tmux.conf.tmpl`, `dot_gitconfig.tmpl`, `ZSHTheme.json`: cross-platform shell, prompt (shows `@<hostname>` on Linux VMs), tmux, and git base
- `dot_local/bin/executable_ssh-init`: provider-agnostic script (`ssh-init <host> <email> [ed25519|rsa]`) to generate a dedicated SSH key for any Git/SSH host, register it in `~/.ssh/config`, and copy the public key to the clipboard (`pbcopy` / OSC 52)
- `dot_config/mise/config.toml`: global runtime default (`node = "24"`) + idiomatic version file support (`.nvmrc`, `.python-version`)
- `dot_config/git/ignore`: global gitignore (keeps `mise.local.toml` untracked in every repo)
- `lima/dev-vm.yaml`: generic isolated Ubuntu 24.04 ARM64 VM template (`vz`, `mounts: []`, `ssh.forwardAgent: false`, native Docker Engine, `chezmoi`, `mise`, `oh-my-posh`, `tpm`, `psql`, `zsh`)

## Machine-local overrides (never tracked in Git)

- `~/.gitconfig.local`: machine/VM-specific git overrides
- `~/.zshrc.local`: machine/VM-specific aliases or environment variables

---

## Bootstrap — New macOS Host

```bash
git clone https://github.com/vicprat/dotfiles.git ~/development/personal/dotfiles
brew bundle --file=~/development/personal/dotfiles/Brewfile
chezmoi init --source ~/development/personal/dotfiles --apply

# Create this machine's SSH key and add it to your Git host
ssh-init <git-host> <your-email>

# Optional: switch this repo remote to SSH if you push config edits from this Mac
git -C ~/development/personal/dotfiles remote set-url origin git@<git-host>:vicprat/dotfiles.git
```

### One-time VS Code Remote-SSH setup (macOS host)

```bash
code --install-extension ms-vscode-remote.remote-ssh
```

Add this line at the **very top** of `~/.ssh/config` (before any `Host` block) so SSH and VS Code discover all Lima VMs automatically:

```sshconfig
Include ~/.lima/*/ssh.config
```

`settings.json` (applied by `chezmoi`) already configures `remote.SSH.defaultExtensions`, the Linux `zsh` terminal profile, Nerd Font rendering, and the right-side terminal panel so every new VM works automatically on first connect.

---

## Bootstrap — New Isolated Linux Lima VM

### 1. Create and start the VM (from macOS)

```bash
limactl start --name=<name> ~/development/personal/dotfiles/lima/dev-vm.yaml
limactl restart <name>
```

*(The one-time `restart` refreshes Lima's SSH ControlMaster so the `docker` group and `zsh` login shell are active from the first session.)*

### 2. Initialize dotfiles, runtime, and SSH key (inside the VM)

Enter the VM directly into its `main` tmux session (from macOS):

```bash
vm <name>
```

Inside the VM:

```bash
# Optional: set a shorter hostname shown in the prompt ([ user@<hostname>])
sudo hostnamectl set-hostname <name>

# Verify Docker and host isolation
docker run --rm hello-world
ls /Users   # expected: No such file or directory

# Apply dotfiles and install Node via mise
git clone https://github.com/vicprat/dotfiles.git ~/dotfiles
chezmoi init --source ~/dotfiles --apply
exec zsh
```

Then (in the new `zsh` shell):

```bash
mise install
node -v && npm -v && psql --version

# Generate the single dedicated SSH key for this VM's Git host (copies via OSC 52)
ssh-init <git-host> <your-email> [ed25519|rsa]
```

Load your new tmux config and install plugins once inside tmux:

```bash
tmux source-file ~/.tmux.conf
```

Then press **`Ctrl+b`** followed by **`I`** (uppercase) to install Dracula and TPM plugins.

---

## Daily VM Workflow (from macOS)

```bash
limactl list                    # check running/stopped VMs
limactl start <name>            # start a stopped VM (~8–10 s)
vm <name>                       # attach to (or create) tmux session inside the VM
vm-code <name>                  # open VS Code Remote-SSH on ~/workspace inside the VM
vm-code <name> /path/to/file    # open a specific folder or .code-workspace inside the VM
limactl stop <name>             # stop the VM when done (0% CPU / battery)
```

## Deleting / Recreating a VM (from macOS)

```bash
# Graceful stop + delete
limactl stop <name>
limactl delete <name>

# Or force delete in one command (even if running)
limactl delete -f <name>

# Verify removal
limactl list
```
