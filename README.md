# Dotfiles

Personal dotfiles with a cross-platform setup layer. Linux (deb/rpm/arch), macOS,
Windows (via gh + WSL), and Termux. Zero-secrets policy: **no token or PAT ever
belongs in this repo, a git remote URL, or a git credential helper** — git auth
goes through the GitHub CLI (`gh`).

## Structure

Config lives in the repo and is symlinked into place by `install/bootstrap`:

| Path                    | Symlinked to              | What it is                                        |
|-------------------------|---------------------------|---------------------------------------------------|
| `coding-tools/nvim/`    | `~/.config/nvim`          | Neovim (LazyVim-based) configuration              |
| `shell/kitty/`          | `~/.config/kitty`         | Kitty terminal emulator configuration             |
| `coding-tools/opencode/opencode.json` | `~/.config/opencode/opencode.json` | opencode global config (file link only; runtime state stays machine-local) |
| `coding-tools/pi/` (per-entry) | `~/.pi/agent/` | pi coding agent config: settings, agents, prompts, skills, themes, extensions, vendored packages — never credentials, sessions or caches |
| `shell/oh-my-posh/`     | `~/.config/oh-my-posh`    | Prompt theme — same on zsh/bash/PowerShell        |
| `shell/fastfetch/`      | `~/.config/fastfetch`     | Startup system info (One Dark palette)            |
| `shell/aliases/aliases.sh` | `~/.aliases`           | Shared shell aliases — single source for zsh+bash |
| `shell/zsh/zshrc`       | `~/.zshrc` (ml4w machine: `~/.zshrc_custom`) | Lean zsh config (no oh-my-zsh), sources aliases + fetched plugins |
| `shell/bashrc`          | `~/.bashrc` (ml4w machine: `~/.bashrc_custom`) | Bash config, sources the same aliases file        |
| `install/fetch.sh`      | — (not symlinked)         | Fetches third-party content (zsh plugins, agent skills) — see below |

`install/` — the setup layer (not symlinked):

| File                        | Purpose                                                      |
|-----------------------------|--------------------------------------------------------------|
| `install/setup`             | Entry point: detects platform + package manager, interactive (gum) or --apply, provisions gum/JS runtime, runs steps with progress |
| `install/bootstrap`         | Idempotent symlink bootstrap (backs up existing files)       |
| `install/git.sh`            | Linux/macOS git identity via `gh`, ed25519 SSH key           |
| `install/git.ps1`           | Windows git identity via `gh` (no tokens, no PAT-in-URL)     |
| `install/ssh_hardening.sh`  | Debian/Ubuntu SSH server hardening (key-only auth, ufw)      |
| `install/code-server.sh`    | Optional: latest code-server into `~/.local` (rootless)      |
| `install/termux/setup-ubuntu.sh` | Optional: proot Ubuntu server inside Termux            |

## Third-party content (fetched, not hosted)

Everything below is downloaded by `install/fetch.sh`, never committed to this
repo (see `.gitignore`):

- **Zsh plugins** — cloned at pinned release tags into `shell/zsh/plugins/`
  by `install/fetch.sh`: `zsh-autosuggestions` (v0.7.1) and
  `zsh-syntax-highlighting` (0.8.0). `shell/zsh/zshrc` sources them if present.
- **Agent skills** — installed into repo-local `.agents/` and `.claude/`
  (git-ignored) from the skills.sh registry via `bunx skills add` (or `npx` fallback); existing
  installs are restored from the committed `skills-lock.json` via
  `bunx skills experimental_install` (or `npx` fallback).
- **Vendored exception** — `ai-tools/skills/alchemy-cloudflare` is checked in
  because it is not on the registry.

## Bootstrap (one command)

```sh
git clone git@github.com:<you>/Dotfiles.git   # or https://…, gh handles auth
cd Dotfiles
./install/setup            # dry run: prints the plan, changes nothing
./install/setup --apply    # actually runs the steps
```

### Flags

| Flag                             | What it does                                                                                                                 |
|----------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| `--apply`                        | run every step unattended (no gum needed)                                                                                    |
| `--server` / `--desktop`         | pick the profile; headless Linux auto-detects to server                                                                      |
| `--only essentials,node,…`       | run just those steps (`essentials nvm node coding fetch tooling symlinks pi-deps pi shell git ssh code-server`)              |
| `--check`                        | health-check an existing setup and exit: tool versions, symlinks point into the repo, `zsh -i -c exit`, `nvim --headless +q` |
| `--update`                       | `git pull --ff-only` + re-link configs only — no package installs                                                            |
| `--ssh-harden`                   | add the SSH hardening step (Debian/Ubuntu)                                                                                   |
| `--ssh-user NAME --ssh-key PATH` | run that hardening unattended — it still refuses to disable password auth unless a key is on the account                     |
| `--code-server`                  | add the optional web-IDE step (writes a systemd *user* unit bound to 127.0.0.1, does not enable it)                          |

`install/setup --help` prints the same table. `install/setup` detects Linux (apt/snap, dnf, pacman, zypper), macOS (Homebrew), WSL,
Termux, and native Windows, then: installs missing shell essentials (git, zsh,
curl, tmux); installs [nvm](https://github.com/nvm-sh/nvm) plus a default Node
(pinned installer tag, `NVM_NODE=lts/*` unless you set `NVM_VERSION`/
`NVM_NODE`) and uses that node for the rest of the run; prompt tooling
(`fastfetch` from your package manager; `oh-my-posh` from
pacman when available, otherwise its official installer, otherwise the AUR via
paru/yay — not in most distro repos), installs the coding stack (`ghostex-bin`
and `pi-bin` from the AUR on Arch; `neovim`, `kitty`, `nodejs`/`npm`, `ripgrep`,
`fd`, `gh` and `gum` from your package manager), symlinks the configs via
`install/bootstrap`, installs the pi extensions' npm dependency, and sets up git
identity.

Interactive mode requires [gum](https://github.com/charmbracelet/gum) — it is auto-installed via your OS package manager when possible (apt, dnf, zypper, pacman, brew, or Termux pkg). With gum you get one multi-select screen for the steps; without it, one Y/N prompt per step. If gum cannot be installed automatically, setup prints manual instructions and exits. `--apply` is non-interactive and does not require gum.

The fetch step needs a JavaScript runtime. Setup prefers [bun](https://bun.sh) (auto-installed via OS packages) and falls back to Node.js/npm. If neither can be installed, the fetch step is skipped with guidance on what to install.

## On an Ubuntu/Debian server

A Linux box with no `DISPLAY`/`WAYLAND_DISPLAY` is detected as a **server**
(force it with `--server`, or force the desktop flow with `--desktop`). The
server profile skips GUI-only pieces — `kitty` and `ghostex` — and makes these
apt-specific choices, because the Ubuntu archive lags the tools it needs:

| Piece       | Source on Ubuntu/Debian                         | Why                                   |
|-------------|-------------------------------------------------|---------------------------------------|
| `gh`        | `snap install gh --classic`                     | archive copy is stale                 |
| `nvim`      | `snap install nvim --classic`, tarball fallback | 22.04 ships 0.6, config needs 0.9.4+  |
| `node`      | NodeSource 22 (`NODE_MAJOR=20` to override)     | 22.04/24.04 ship 12/18, pi needs 20+  |
| `gum`       | snap, then Charm's apt repo                     | not in the Ubuntu or Debian archive   |
| `pi`        | `npm i -g @earendil-works/pi-coding-agent`      | `pi-bin` is Arch/AUR only             |
| `fd`        | `fd-find` + a `~/.local/bin/fd` shim            | Ubuntu renames the binary to `fdfind` |
| build tools | `build-essential`, `unzip`                      | no compiler for nvim/mason builds     |

```sh
# on a fresh VPS, as a sudo-capable user (root works too)
git clone https://github.com/<you>/Dotfiles.git ~/Dotfiles
cd ~/Dotfiles
./install/setup --server                 # plan only — changes nothing
./install/setup --server --apply          # do it
sudo bash install/ssh_hardening.sh        # optional: key-only SSH, ufw, fail2ban
```

`--apply` runs unattended (no gum, no prompts; apt runs with
`DEBIAN_FRONTEND=noninteractive`), and finishes by setting `zsh` as the login
shell — log out and back in to land in it. `tmux` is installed and
`~/.tmux.conf` linked, so a dropped connection does not kill the work
(`tmux new -A -s main` to reattach).

Hardening is opt-in and guarded two ways: `--ssh-harden` adds the interactive
step, and

```sh
./install/setup --ssh-harden --ssh-user alice --ssh-key ~/id_ed25519.pub --apply
```

runs it unattended. Either way it refuses to disable password and root login
until an `authorized_keys` entry actually exists for that account (and the key
line passes `ssh-keygen -lf`), so a wrong `ssh-copy-id` host cannot lock you
out. `gh auth login` uses the device flow, so no browser is needed on the
server.

Also worth knowing on a server: `./install/setup --check` verifies the result
(tool versions, links pointing into the repo, `zsh -i -c exit`,
`nvim --headless +q`) and `./install/setup --update` re-syncs the repo and
re-links configs without touching packages.

Optional extras that stay manual: `bash install/code-server.sh` (rootless web
VS Code) and `bash install/termux/setup-ubuntu.sh` (proot Ubuntu inside Termux).

## On ML4W Hyprland machines

If [ml4w](https://ml4w.com) dotfiles manage the shell here (its installer
symlinks `~/.zshrc` / `~/.bashrc` to its own loaders), this repo defers to
them — same install flow, no extra steps:

- `install/bootstrap` detects ml4w's rc loaders by their banner and symlinks
  `shell/zsh/zshrc` → `~/.zshrc_custom`, `shell/bashrc` → `~/.bashrc_custom`,
  and `shell/zsh/ml4w-custom/20-customization` →
  `~/.config/zshrc/custom/20-customization` (ml4w's loader sources these last —
  update-safe). It never clobbers ml4w's loaders.
- The shell files are dual-mode and detect ml4w at source time: under ml4w only
  the layer ml4w lacks runs (shared aliases, bun/nvm/flutter/opencode paths,
  history, prompt theme); elsewhere they are the full lean config. `compinit`,
  vendored plugins and `fastfetch` are skipped under ml4w — its oh-my-zsh /
  fzf / autostart already provide them, and re-loading would break highlighting.
- Order is irrelevant: ml4w first or repo first. Whenever ml4w is (or was)
  installed, just re-run `./install/bootstrap` (or `./install/setup --apply`)
  and idempotence sorts the rest.
- `bootstrap` also swaps ml4w's `~/.config/fastfetch` and `~/.config/kitty`
  symlinks for this repo's (ml4w's are backed up to `*.bak`), so this repo's
  prompt-adjacent config wins by default on those machines too.

## Prompt & startup info

One oh-my-posh theme for every shell — zsh, bash, PowerShell (and macOS/Termux):
`shell/oh-my-posh/theme.jsonc`, an agnoster-style prompt colored to match the kitty
One Dark palette (user@host, cwd, git status, exit code, prompt on a new line).
`zshrc`/`bashrc` init it when the binary is present, so shells without it still
work. Same for `fastfetch`, which prints a one-shot system summary (OS, kernel,
uptime, shell, terminal, CPU/GPU, memory, color strip) on interactive shell
start — both are linked into `~/.config` by `bootstrap`.

You can also run the pieces individually:

```sh
./install/bootstrap                # symlink configs into ~
./install/bootstrap --dry-run      # preview only
./install/git.sh                   # git identity (Linux/macOS)
```

`bootstrap` never clobbers silently: an existing real file is moved to
`<target>.bak` (with a warning), a broken symlink is replaced, and a symlink
that already points at the repo is skipped. Re-running it is safe.

## Cross-platform

| Platform  | How                                                              |
|-----------|------------------------------------------------------------------|
| Linux     | `install/setup` picks apt/snap, dnf, zypper or pacman automatically; gum + bun/Node auto-provisioned |
| Ubuntu/Debian server | `install/setup --server --apply` (auto when headless): snap for gh/nvim/gum, NodeSource Node 22, no GUI apps |
| macOS     | Same flow via Homebrew (`install/setup` installs git, gh, oh-my-posh, fastfetch); gum + bun auto-provisioned via brew |
| Windows   | PowerShell: `install/git.ps1` (needs gh) + `winget install JanDeDobbeleer.OhMyPosh` for the same prompt. Shell configs + config dirs: run `install/setup` inside WSL, or `mklink` manually |
| Termux    | `install/setup` (pkg branch), plus optional `install/termux/setup-ubuntu.sh` for a proot Ubuntu server; gum + bun/Node via pkg |
| Servers   | `install/ssh_hardening.sh` (Debian/Ubuntu): non-root sudo user, key-only SSH, optional fail2ban + ufw |

## Git setup — `gh`, never tokens

`install/git.sh` (Linux/macOS) and `install/git.ps1` (Windows) replace the old
root `git_setup.sh`/`git_setup-WIN.ps1`:

- run `gh auth login` (browser/device flow) — gh stores the token in its own
  encrypted store, never in git config or a remote URL
- `gh auth setup-git` — git talks to gh for HTTPS credentials, no plaintext
  `credential.helper store`
- identity (`user.name`/`user.email`) is read from your GitHub account
- ensures an `~/.ssh/id_ed25519` key and prints/optionally uploads the public
  key (the old Windows script embedded a PAT in the remote URL — that class of
  leak is gone by design)
- no gh? `git.sh` falls back to plain git config + keygen (email prompt only)

## Zero-secrets policy

- No PATs/tokens in files, remote URLs, or credential helpers. Ever.
- The only secret artifacts are SSH keys you generate yourself, in your own
  `~/.ssh`.
- `.gitignore` excludes `.env/`, `*.local`, `*.bak`, credentials and secrets —
  if a file needs a secret, it does not belong in this repo.

## License

Open-sourced under the [MIT License](LICENSE).
