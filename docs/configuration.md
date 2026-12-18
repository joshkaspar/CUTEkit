# Configuration

`1-config.yaml` defines your workstation. Edit it, then run `python3 cutekit.py generate` (or pass another path: `python3 cutekit.py generate my-config.yaml`).

## Top-level sections

| Section | Required | Purpose |
|---|---|---|
| `system` | No | New sudo user, SSH key copy, and SSH hardening script generation |
| `shell` | No | Generated shell setup filename and default zsh configuration |
| `tools` | Yes | List of system packages, user tools, and custom installs |

## `system`

| Field | Type | Default | What it does |
|---|---|---|---|
| `target_user` | string | `""` | Non-root sudo username to create. Leave blank for a prompt when `3-setup.sh` runs. |
| `target_password` | string | `""` | Password for the new user. Leave blank for a prompt at runtime. |
| `copy_root_ssh_keys` | boolean | `true` | Copies `/root/.ssh/authorized_keys` to the new user's `~/.ssh/authorized_keys`. |
| `ssh_hardening` | boolean | `true` | Generates `99-lock-doors.sh` to disable root and password SSH logins. Leave `true` for now: setting `false` causes `3-setup.sh` to fail when copying `99-lock-doors.sh`. |

> **Warning:** If you set `target_password` in `1-config.yaml`, `generate` writes that password in plain text into `3-setup.sh`. Leave `target_password` blank unless you delete `3-setup.sh` immediately after setup.

## `shell`

| Field | Type | Default | What it does |
|---|---|---|---|
| `setup_file` | string | `.zshrc.setup` | Filename written by `generate` for shell defaults and tool init lines. |
| `defaults` | multiline string | `""` | Default zsh configuration written at the top of `setup_file`. |

`1-config.yaml` also contains `shell.family: zsh` from an earlier version. `cutekit.py` ignores `shell.family`; `3-setup.sh` always sets the new user's login shell to `/usr/bin/zsh`.

## `tools`

Each item under `tools:` describes one tool. `cutekit.py` validates required fields per backend and prints warnings if any are missing.

| Field | Required for | Default | What it does |
|---|---|---|---|
| `name` | All tools | `"<unnamed>"` | Display label in summaries and generated guides. For `backend: mise`, also the mise registry key. |
| `backend` | Optional (defaults to `mise`) | `"mise"` | How the tool is installed: `apt`, `curl`, or a mise backend (`mise`, `aqua`, `github`, `gitlab`, `npm`, `pipx`, `cargo`, `go`, `asdf`). |
| `package` | `apt` | `None` | Exact Ubuntu apt package name. |
| `source` | Non-`mise` mise backends | `None` | Backend-specific package identifier (for example, `zyedidia/micro` for `aqua`, `@openai/codex` for `npm`). |
| `version` | mise backends | `None` (written as `"latest"` if omitted) | Version string such as `latest`, `lts`, or a pinned version like `1.2.3`. |
| `url` | `curl` | `None` | Script URL piped to `bash` as the new user (`curl -fsSL <url> | bash`). |
| `custom_setup` | Optional (`apt` only) | `None` | Shell commands run as root before `apt-get install` (for example, adding a GPG key and apt repository). |
| `apt_deps` | Optional | `[]` | Extra system packages installed in the main `apt-get install` step before user tools and custom installs run. |
| `installed_check` | Optional (`apt` with `custom_setup`, or `curl`) | `None` | Bash command; if it exits `0`, setup skips the `custom_setup` or `curl` block. |
| `shell_setup` | Optional | `[]` | List of shell lines appended to `.zshrc.setup`. |
| `post_install` | Optional | `[]` | List of manual follow-up steps written to `4-post-install-steps.md`. |
| `reference` | Optional | `[]` | List of background notes written to `tool-reference.md`. |

For server-wide defaults, `1-config.yaml` uses `latest` (or `lts`) with no lockfile so `mise upgrade` keeps tools current. To pin a version for one project, run `mise use <tool>@<version>` inside that project directory.

## Tool backends

CUTEkit groups tools into three categories:

| Category | `backend` value | Install method | Notes |
|---|---|---|---|
| **System package** | `apt` | One combined `apt-get install` run as root (along with any `apt_deps` from other tools). | Use for tools every user on the server needs, services, and login shells. Supports `custom_setup` for third-party apt repos. |
| **User tool** | `mise` (default), `aqua`, `github`, `gitlab`, `npm`, `pipx`, `cargo`, `go`, `asdf` | Written to `mise.toml` and installed by `mise install` as the new user. | `backend: mise` looks up `name` in the mise registry. Other mise backends write `"<backend>:<source>" = "<version>"`. Language backends (`npm`, `cargo`, `go`, `pipx`) require their runtime (`node`, `rust`, `go`, `uv`) in `1-config.yaml`. |
| **Custom install** | `curl` | Runs `curl -fsSL <url> \| bash` as the new user inside `3-setup.sh`. | Last resort when neither `apt` nor `mise` can install a tool. Set `installed_check` so re-runs skip tools already installed. |

> **Warning:** `backend: curl` pipes a remote script directly into `bash` without checksum verification. Use it only for sources you trust, and prefer `apt` or a `mise` backend whenever available.

## Default toolset

`1-config.yaml` ships with 22 system packages and 12 user tools enabled:

- **System packages (`apt`):**
  - **Core & provisioning:** `mise` (official apt repo), `caddy` (official apt repo), `zsh`, `ufw`, `openssh-server`, `qemu-guest-agent` (for VMs; harmless on any server)
  - **CLI & TUI utilities available to every user on the server:** `bat` (installed as `batcat` on Ubuntu), `btop`, `git`, `git-delta`, `jq`, `mc`, `ripgrep` (`rg`), `visidata` (`vd`)
  - **Build & archive prerequisites:** `build-essential`, `ca-certificates`, `curl`, `wget`, `unzip`, `xz-utils`, `gnupg`, `csh`
- **User tools (`mise`):**
  - **Terminal & shell:** `zellij`, `atuin`, `fzf`, `navi`, `zoxide` (`cargo:zoxide`)
  - **Git & editing:** `gh`, `lazygit`, `glow`, `micro` (`aqua:zyedidia/micro`), `yazi`
  - **Runtimes:** `node` (`lts`, enabled for coding agents), `rust` (`latest`, required to build `zoxide`)
- **Commented-out optional entries:** runtimes (`go`, `ruby`, `uv`) and coding agents (`claude` via `curl`, `codex` and `gemini` via `npm`). To include an entry, uncomment it in `1-config.yaml` and re-run `python3 cutekit.py generate`.

