# CUTEkit

CUTEkit turns a fresh Ubuntu 24.04 server into a ready-to-use terminal workstation you can reach by SSH or in a browser, kept up to date from one YAML file.

```bash
$ python3 cutekit.py generate
Reading: 1-config.yaml
...
Wrote: mise.toml (12 tools)
Wrote: 3-setup.sh (2 custom repos, 22 apt packages, 0 curl installers)
Wrote: .zshrc.setup (6 tools)
Wrote: 4-post-install-steps.md (5 tools)
Wrote: tool-reference.md (19 tools with notes)
Wrote: 99-lock-doors.sh

Files generated. Next: bash 3-setup.sh
```

## Limits

- **Fresh Ubuntu 24.04 servers only.** Do not run CUTEkit on an existing server, a laptop, or another OS: it creates a sudo user, installs system packages, and `99-lock-doors.sh` disables root and password SSH logins.
- **Not a dotfiles manager.** CUTEkit manages server-wide tools and setup, not your personal dotfiles.

## Requirements

Run CUTEkit on the server you are setting up. You should be comfortable in a terminal and with SSH:

- **Fresh Ubuntu 24.04 server:** `lsb_release -ds` prints `Ubuntu 24.04…`
- **Root access with your SSH key installed:** `test -s /root/.ssh/authorized_keys && echo ok` prints `ok`
- **Python 3, `python3-yaml`, and `curl`:** `python3 -c "import yaml" && curl --version | head -n1` succeeds
  - If you see `No module named 'yaml'` or `curl: command not found`, run:
    `apt-get update && apt-get install -y python3-yaml curl`

## Setup

1. Download and unpack CUTEkit on the server:
   ```bash
   curl -fsSL https://github.com/joshkaspar/CUTEkit/archive/refs/heads/main.tar.gz | tar -xz
   cd CUTEkit-main
   ```

2. *(Optional)* To enable, disable, or add tools, edit `1-config.yaml` (see [Configuration](docs/configuration.md)).

3. Generate the setup files:
   ```bash
   python3 cutekit.py generate
   ```

4. Run the generated setup script as root (prompts for a new non-root sudo username and password and copies root's SSH key):
   ```bash
   sudo bash 3-setup.sh
   ```

5. **Verify:** From your own computer, open a new SSH session as the new user:
   ```bash
   ssh <new-user>@<server-ip> 'mise --version && zellij --version'
   ```
   Both commands should print a version number. If `mise: command not found` appears, confirm `~/.zprofile` sources `~/.zshrc` and `~/.zshrc` runs `eval "$(mise activate zsh --shims)"`.

6. To configure the Zellij web terminal (reverse proxy and login token), open `4-post-install-steps.md`. Once SSH login as your new user works, run `sudo bash 99-lock-doors.sh` to disable root and password SSH logins.

## Commands

| Command | Status | What it does |
|---|---|---|
| `python3 cutekit.py generate [config]` | Ready | Reads `1-config.yaml` (or `config`) and writes `3-setup.sh`, `mise.toml`, `.zshrc.setup`, `4-post-install-steps.md`, `tool-reference.md`, and `99-lock-doors.sh`. |
| `python3 cutekit.py plan [config]` | Coming (issue #20) | Previews every step `install` will run without changing the server. |
| `python3 cutekit.py install [config]` | Coming (issue #20) | Runs setup directly in Python without generating `3-setup.sh`. |
| `python3 cutekit.py --help` | Ready | Prints usage and available commands. |

## Docs

- [Configuration](docs/configuration.md) — `1-config.yaml` schema, tool backends, and default toolset
- [How CUTEkit works](docs/how-it-works.md) — what `3-setup.sh` and the other generated files do
- [Troubleshooting](docs/troubleshooting.md) — common errors, validation warnings, and fixes

## Status

Active — moving from the generated `3-setup.sh` script to direct Python `plan` and `install` commands (issue #20).

## Help

- **Missing `yaml` module:** Install `python3-yaml` with `apt-get update && apt-get install -y python3-yaml`.
- **Bugs:** Report bugs on [GitHub Issues](https://github.com/joshkaspar/CUTEkit/issues).
- **Questions:** Open a question on [GitHub Issues](https://github.com/joshkaspar/CUTEkit/issues).

## License

[MIT](LICENSE)
