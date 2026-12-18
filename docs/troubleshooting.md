# Troubleshooting

Find the message you see, or the symptom, then follow its fix. Settings are explained in [Configuration](configuration.md).

## Generating the files

### `ModuleNotFoundError: No module named 'yaml'`

Python can't find PyYAML. Install it, then run `generate` again:

```bash
sudo apt install python3-yaml
```

### `Error: The file '1-config.yaml' was not found.`

`generate` looks for the config in the folder you run it from. Change to the CUTEkit folder first, or name the file:

```bash
python3 cutekit.py generate path/to/1-config.yaml
```

### `Error: Could not parse '1-config.yaml' as YAML.`

The file has a YAML mistake, usually indentation. The `Detail:` lines that follow give the line and column, for example:

```console
Error: Could not parse 'bad.yaml' as YAML.
Detail: while parsing a block collection
  in "bad.yaml", line 2, column 3
expected <block end>, but found '<block mapping start>'
  in "bad.yaml", line 3, column 4
```

Check that every key of a tool lines up under its `name:`, and that you indent with spaces, not tabs.

### `Error: No 'tools:' list found in config.`

The config has no `tools:` section, or it is empty. Add at least one tool. If the whole file is empty, you see `AttributeError: 'NoneType' object has no attribute 'get'` instead.

### `Warnings (N):` before the file list

`generate` still writes the files, but the tools named in the warnings won't install properly:

| Warning | Fix |
|---|---|
| `backend 'apt' requires a 'package' field` | Add `package:`. Until you do, the tool shows in the APT list but is left out of `3-setup.sh`. |
| `backend '<name>' should have a 'source' field` | Add `source:`. Otherwise `mise install` gets a broken entry. |
| `backend 'curl' requires a 'url' field` | Add `url:`. |

Some mistakes produce no warning at all; see [Mistakes `generate` doesn't catch](configuration.md#mistakes-generate-doesnt-catch).

### `install is not ready yet`

`install` and `plan` are still being built. Use `python3 cutekit.py generate`, then `sudo bash 3-setup.sh`.

## Running setup

### `This script must be run as root: sudo bash 3-setup.sh`

`generate` ends with `Next: bash 3-setup.sh`, but setup needs root. Run:

```bash
sudo bash 3-setup.sh
```

### Setup stops at `Installing configuration files...` with a `cp` error about `99-lock-doors.sh`

This happens when `ssh_hardening` is `false`. Set it back to `true`, then run `generate` and `3-setup.sh` again. See [Server settings](configuration.md#server-settings-system).

### Setup stops partway on a fresh server

Fix the cause, such as a network failure, then run setup again:

```bash
sudo bash 3-setup.sh
```

On a fresh server this is safe: setup keeps the user it already created, and APT and mise skip what's already installed. Once you've edited `~/.zshrc` or added SSH keys, a rerun overwrites them; see [Keeping a server up to date](../README.md#keeping-a-server-up-to-date).

## After setup

### `zellij: command not found` when you log in over SSH

Tools installed with mise rely on two lines that setup writes. To check them, run as the new user:

```bash
cat ~/.zprofile
grep 'mise activate' ~/.zshrc
mise ls
```

You should see `source ~/.zshrc`, then `eval "$(mise activate zsh --shims)"`, then your tools. If a line is missing, check the `mise` entry's `shell_setup` in `1-config.yaml`. If `mise ls` shows tools as missing, install them:

```bash
mise install
```

### The web terminal won't load in a browser

The web terminal is Zellij's web server, behind Caddy. Work through these in order:

1. **Web server on:** add `start_web_server true` to `~/.config/zellij/config.kdl`, or turn it on from Zellij's session manager (`Ctrl o`, then `s`). Check it with `zellij web --status`.
2. **Login token:** create one with `zellij web --create-token`. It is shown only once, so save it.
3. **Domain:** Caddy needs a real domain name that points at the server to get an HTTPS certificate. If your DNS goes through a proxying CDN, such as Cloudflare with the orange cloud, set that record to DNS only.
4. **Caddyfile:** replace the contents of `/etc/caddy/Caddyfile` with `yourdomain.com { reverse_proxy localhost:8082 }`, then run `sudo systemctl enable caddy` and `sudo systemctl restart caddy`.
5. **Firewall:** if ufw is on, allow web traffic with `sudo ufw allow 80 && sudo ufw allow 443`.

### Backspace doesn't redraw in web terminal panes

This is a known Zellij bug ([zellij#4564](https://github.com/zellij-org/zellij/issues/4564)): web panes get an empty `$TERM`. Add this as the first line of `~/.zshrc`, then open a new pane:

```bash
export TERM="${TERM:-xterm-256color}"
```

### Password login still works after the lock-down

Another SSH configuration file is overriding the lock-down. See [Check that it worked](configuration.md#check-that-it-worked).

### `Aborted. Run this script again once you have confirmed key login.`

`99-lock-doors.sh` stops unless you answer `y`. Log in as the new user with your key from a new terminal first, then run it again from that session.

## Preventing lock-outs

- **Firewall:** ufw is installed but not on. Allow SSH before you turn it on, or you lock yourself out:
  ```bash
  sudo ufw allow OpenSSH
  sudo ufw enable
  ```
- **Lock-down:** run `99-lock-doors.sh` only after key login as the new user works. See [SSH lock-down](configuration.md#ssh-lock-down).

## Getting help

If your problem isn't here, open an issue at [CUTEkit issues on GitHub](https://github.com/joshkaspar/CUTEkit/issues), with your `1-config.yaml` and the output of the step that failed.
