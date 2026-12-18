# How CUTEkit works

`python3 cutekit.py generate` reads `1-config.yaml` and writes up to six files into the current directory:

- `3-setup.sh` — provisioning script run as root
- `mise.toml` — user tool manifest copied to `~/.config/mise/config.toml`
- `.zshrc.setup` — default zsh config and tool init lines copied to `~/.zshrc`
- `4-post-install-steps.md` — manual follow-up checklist
- `tool-reference.md` — install summary and per-tool notes
- `99-lock-doors.sh` — SSH hardening script (generated when `system.ssh_hardening` is `true`)

```mermaid
flowchart LR
    cfg["1-config.yaml"] --> gen["python3 cutekit.py generate"]
    gen --> setup["3-setup.sh"]
    gen --> mise["mise.toml & .zshrc.setup"]
    gen --> guides["4-post-install-steps.md & tool-reference.md"]
    gen --> lock["99-lock-doors.sh"]

    setup --> srv["Ubuntu 24.04 server (apt, sudo user, mise install)"]
    mise --> srv
    lock -->|"After SSH key test"| sshd["/etc/ssh/sshd_config.d/99-hardening.conf"]
    srv --> zellij["Zellij web server (localhost:8082)"]
    browser["Browser (HTTPS)"] --> caddy["Caddy reverse proxy"] --> zellij
```

## Server provisioning (`3-setup.sh`)

`3-setup.sh` runs with `set -euo pipefail` and requires root (`sudo bash 3-setup.sh`). It executes in seven stages:

1. **Credentials:** Uses `system.target_user` and `system.target_password` from `1-config.yaml`, or prompts interactively if either is blank.
2. **Bootstrap system packages:** Runs `apt-get update` and installs `curl` and `ca-certificates` so custom repository scripts can fetch GPG keys.
3. **Custom apt repositories:** Runs each system package's `custom_setup` block (such as the official `mise` and `caddy` repos). If the entry defines `installed_check` and that check exits `0`, setup skips the block.
4. **System packages:** Runs `apt-get update` and one non-interactive `apt-get install -y` for all `backend: apt` tools plus every tool's `apt_deps`, sorted alphabetically.
5. **User and config files:**
   - Creates `TARGET_USER` with `/usr/bin/zsh` as its login shell, sets the password, and adds it to the `sudo` group (if the user already exists, skips creation and updates the login shell to `/usr/bin/zsh` if needed).
   - If `system.copy_root_ssh_keys` is `true`, copies `/root/.ssh/authorized_keys` into `/home/$TARGET_USER/.ssh/authorized_keys` (or prints a warning and continues if `/root/.ssh/authorized_keys` is missing).
   - Copies `mise.toml` to `~/.config/mise/config.toml`, copies `.zshrc.setup` (or `shell.setup_file`) to `~/.zshrc`, and writes `source ~/.zshrc` to `~/.zprofile` so SSH login shells load `mise` shims.
   - Copies `99-lock-doors.sh` and `4-post-install-steps.md` into `/home/$TARGET_USER/CUTEkit-main/` (`tool-reference.md` stays in the original directory).
6. **User tools and custom installs:** Runs `su - "$TARGET_USER" -c "mise install"`, then runs each `backend: curl` installer as `TARGET_USER` (skipping any tool whose `installed_check` exits `0`).
7. **Next-step banner:** Prints the server's IP address, the exact `ssh` command to test in a second terminal, and the paths to `99-lock-doors.sh` and `4-post-install-steps.md`. `3-setup.sh` does not modify SSH daemon settings itself.

> **Warning (re-running `3-setup.sh`):** Before you edit any personal files, re-running `3-setup.sh` after a partial failure is safe. Once you customize your workstation, do **not** re-run `3-setup.sh`: it overwrites `~/.zshrc`, `~/.zprofile`, `~/.config/mise/config.toml`, and (when `copy_root_ssh_keys: true`) `~/.ssh/authorized_keys`. The upcoming `install` command (issue #20) will move CUTEkit's defaults to `/etc` so user files are never overwritten.

> **Known bug (`ssh_hardening: false`):** Leave `system.ssh_hardening: true` for now. Setting it to `false` skips generating `99-lock-doors.sh`, which currently causes `3-setup.sh` to fail when it tries to copy that file into `~/CUTEkit-main/`.

## Shell and mise setup (`mise.toml` and `.zshrc.setup`)

- **`mise.toml`:** Lists all user tools sorted alphabetically by plugin name for clean diffs. `generate` writes registry tools (`backend: mise`) as `<name> = "<version>"` and other backends as `"<backend>:<source>" = "<version>"` (defaulting omitted versions to `"latest"`). `3-setup.sh` copies this file to `~/.config/mise/config.toml` and runs `mise install` as the new user.
- **`.zshrc.setup`:** Written to `shell.setup_file` (default `.zshrc.setup`) and copied to `~/.zshrc`. It has two sections:
  1. `shell.defaults` from `1-config.yaml` (the `adam1` prompt, 1,000-line `~/.zsh_history`, and zsh completion).
  2. Each tool's `shell_setup` lines in the exact order they appear in `1-config.yaml`. Keeping `mise` (`eval "$(mise activate zsh --shims)"`) first puts user tools on `PATH` for the lines that follow (`fzf`, `navi`, `atuin`, `zoxide`), and keeping `zellij` (`eval "$(zellij setup --generate-auto-start zsh)"`) last starts Zellij after shell init finishes.
- **`~/.zprofile`:** `3-setup.sh` writes `source ~/.zshrc` into `~/.zprofile` so SSH login shells load `mise` shims.

## Generated guides (`4-post-install-steps.md` and `tool-reference.md`)

- **`4-post-install-steps.md`:** Collects every tool with `post_install` bullets in the order those tools appear in `1-config.yaml` (by default: `zsh`, `zellij`, `ufw`, `caddy`, `openssh-server`). `3-setup.sh` copies this file into `~/CUTEkit-main/4-post-install-steps.md` for the new user.
- **`tool-reference.md`:** Starts with the `## What gets installed` list (matching the `apt` and `mise` summary printed by `generate`; the summary omits custom installs), followed by a `## <tool>` section for each tool that defines `reference` notes. `3-setup.sh` does not copy `tool-reference.md` into the new user's home directory; it remains in the directory where you ran `generate`.

## SSH hardening (`99-lock-doors.sh`)

> **Warning:** Confirm key-based SSH login as your new user in a **separate terminal** before running `99-lock-doors.sh`. Running it without a working SSH key can lock you out of the server.

When you run `sudo bash ~/CUTEkit-main/99-lock-doors.sh`, it:

1. Checks that it is running as root and prompts you to confirm (`y/N`) that key-based login already works.
2. Writes `/etc/ssh/sshd_config.d/99-hardening.conf` with `PermitRootLogin no` and `PasswordAuthentication no`.
3. Validates the SSH daemon configuration with `sshd -t` before changing anything.
4. Reloads SSH with `systemctl reload ssh` (keeping your current SSH session open).

To verify which settings took effect, run:

```bash
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication) '
```

You should see:

```text
permitrootlogin no
passwordauthentication no
```

If either setting still prints `yes`, an earlier drop-in file in `/etc/ssh/sshd_config.d/` (such as a cloud provider's `50-cloud-init.conf`) took precedence under OpenSSH's first-match-wins rule.



