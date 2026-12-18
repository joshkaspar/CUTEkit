# Troubleshooting

## Generator errors (`cutekit.py`)

| Error or warning | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'yaml'` | `python3-yaml` is not installed. | Run `apt-get update && apt-get install -y python3-yaml`. |
| `Error: The file '<path>' was not found.` | `cutekit.py` could not find the config file (default `1-config.yaml`). | Run from the CUTEkit directory or pass an explicit path: `python3 cutekit.py generate /path/to/config.yaml`. |
| `Error: Could not parse '<path>' as YAML.` | Invalid YAML syntax or indentation in your config file. | Check the line reported under `Detail:` (common cause: unquoted `@scope/package` values — quote strings that start with `@`). |
| `Error: No 'tools:' list found in config.` | The `tools:` key is missing or empty. | Add at least one entry under `tools:` in `1-config.yaml`. |
| `[<name>] backend 'apt' requires a 'package' field` | A system package (`backend: apt`) entry has no `package:` key. | Add `package: <exact-apt-package-name>`. |
| `[<name>] backend '<backend>' should have a 'source' field` | A non-`mise` mise backend (`aqua`, `github`, `gitlab`, `npm`, `pipx`, `cargo`, `go`, `asdf`) has no `source:` key. | Add `source:` with the backend's identifier (for example, `zyedidia/micro` or `@openai/codex`). |
| `[<name>] backend 'curl' requires a 'url' field` | A custom install (`backend: curl`) entry has no `url:` key. | Add `url: https://...`. |
| `install is not ready yet. For now use: python3 cutekit.py generate` | `install` is still being built (issue #20). | Use `python3 cutekit.py generate` followed by `sudo bash 3-setup.sh`. |
| `No steps yet: setup phases are being added one at a time.` | `plan` is still being built (issue #20). | Use `python3 cutekit.py generate` and inspect `3-setup.sh` directly. |

## Setup script errors (`3-setup.sh`)

- **`This script must be run as root: sudo bash 3-setup.sh`:** Re-run the script with `sudo` or from a root shell.
- **`WARNING: /root/.ssh/authorized_keys not found — skipping key copy`:** Your new user has no SSH key yet. Copy your public key into `/home/<user>/.ssh/authorized_keys` (permissions `600`, owned by `<user>`) and verify SSH login before running `99-lock-doors.sh`.
- **`cp: cannot stat '.../99-lock-doors.sh': No such file or directory`:** `system.ssh_hardening` is set to `false`. Leave `system.ssh_hardening: true` in `1-config.yaml` and re-run `python3 cutekit.py generate`.

## Post-install and SSH issues

- **Zellij web terminal does not load or refuses login:**
  - Confirm `start_web_server true` is in `~/.config/zellij/config.kdl` and `zellij web --status` shows the server running on `localhost:8082`.
  - Generate a login token with `zellij web --create-token` (the token is shown once — save it).
  - Configure and restart Caddy (`/etc/caddy/Caddyfile` pointing your domain at `reverse_proxy localhost:8082`).
- **Caddy fails to issue an HTTPS certificate:** Confirm a real domain points to the server, disable CDN proxying (for example, switch Cloudflare from orange-cloud to "DNS only"), and allow ports 80 and 443 in `ufw` (`sudo ufw allow 80 && sudo ufw allow 443`).
- **Backspace fails to redraw in Zellij web terminal panes (`zellij#4564`):** Web panes can start with an empty `$TERM`. Add `export TERM="${TERM:-xterm-256color}"` as the first line of `~/.zshrc`, then open a new pane.
- **`mise: command not found` in SSH login shells:** Older versions lacked `--shims` (fixed in commit `06b4772`). Confirm `~/.zprofile` contains `source ~/.zshrc` and `~/.zshrc` runs `eval "$(mise activate zsh --shims)"`.
- **Locked out after enabling `ufw`:** Always run `sudo ufw allow OpenSSH` before `sudo ufw enable`.
- **`99-lock-doors.sh` exits with `Aborted` or `sshd -t` fails:** `99-lock-doors.sh` aborts unless you answer `y` to the key-login confirmation, and stops before reloading SSH if `sshd -t` reports a syntax error.
- **Root or password SSH login still works after `99-lock-doors.sh`:** Run `sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication) '`. If either prints `yes`, check `/etc/ssh/sshd_config.d/` for an earlier drop-in file (such as `50-cloud-init.conf`) overriding `99-hardening.conf`.
