# CUTEkit

CUTEkit turns a fresh Ubuntu 24.04 server into a ready-to-use terminal setup you can reach from anywhere, by SSH or in a browser, all described in one settings file.

You list your tools in `1-config.yaml`. By default that's zsh, Zellij with a web terminal, mise, git tools and terminal utilities ([full list of default tools](docs/configuration.md#default-tools)). CUTEkit then writes the setup script that installs them with APT, mise and curl:

```console
$ python3 cutekit.py generate
Reading: 1-config.yaml
...
Wrote: 3-setup.sh (2 custom repos, 22 apt packages, 0 curl installers)
...
Files generated. Next: bash 3-setup.sh
```

**Status:** active, maintained on a best-effort basis. Setup is being reworked into a single `cutekit install` command ([#20](https://github.com/joshkaspar/CUTEkit/issues/20)).

**Why it exists:** to get the same terminal setup on any cheap server, reachable from a browser on any device, without redoing it by hand every time.

## Before you start

| Requirement | Check |
|---|---|
| A fresh Ubuntu 24.04 server you use for nothing else | `lsb_release -rs` prints `24.04` |
| Root access, with your SSH key in root's `authorized_keys` (most cloud providers add it when you give them a key at server creation) | `sudo test -s /root/.ssh/authorized_keys && echo ok` prints `ok` |
| Python 3 with PyYAML | `python3 -c 'import yaml; print("ok")'` prints `ok`. If it fails, run `sudo apt install python3-yaml` |
| For browser access later: a domain name that points at the server | — |

> **Warning:** Don't run CUTEkit on a machine you already use. It installs packages system-wide, overwrites the new user's `~/.zshrc`, `~/.zprofile` and `~/.config/mise/config.toml`, and its lock-down step turns off root and password logins over SSH.

## Setup

1. Download CUTEkit onto the server:
   ```bash
   curl -L https://github.com/joshkaspar/CUTEkit/archive/refs/heads/main.tar.gz | tar -xz
   cd CUTEkit-main
   ```
2. Optional: to choose your tools, edit `1-config.yaml`. See [Configuration](docs/configuration.md).
3. Generate the setup files:
   ```bash
   python3 cutekit.py generate
   ```
   It lists the tools, writes six files into the current folder, and ends with `Files generated.`
4. Run setup as root. It asks for a username and password for your new user, and takes a few minutes:
   ```bash
   sudo bash 3-setup.sh
   ```
   It ends with `==> Setup complete!` and the SSH command for your new user.
5. Open a **new** terminal on your own computer, log in as the new user, and check the tools:
   ```bash
   ssh <username>@<server-ip>
   zellij --version
   ```
   You should see `zellij` and a version number. If you get `command not found`, see [Troubleshooting](docs/troubleshooting.md).
6. Once step 5 works, lock down SSH from that new session. This turns off root login and password login, so if your key stops working you can't get back in over SSH. Then check what took effect:
   ```bash
   sudo bash ~/CUTEkit-main/99-lock-doors.sh
   sudo sshd -T | grep -E '^(passwordauthentication|permitrootlogin)'
   ```
   You should see `passwordauthentication no` and `permitrootlogin no`. If not, see [SSH lock-down](docs/configuration.md#ssh-lock-down).
7. To finish (the web terminal, the firewall and HTTPS with Caddy), follow your checklist:
   ```bash
   cat ~/CUTEkit-main/4-post-install-steps.md
   ```

## Commands

| Command | What it does |
|---|---|
| `python3 cutekit.py generate [config]` | Writes the setup files from `1-config.yaml`, or from the config file you name |
| `python3 cutekit.py plan [config]` | Coming: will print every command setup would run. Prints nothing useful yet |
| `python3 cutekit.py install [config]` | Coming: will set up the server directly. Today it says it isn't ready and exits |

## Keeping a server up to date

Nothing updates on a schedule. To update the installed tools, run these as the new user now and then:

```bash
mise upgrade
sudo apt update && sudo apt upgrade
```

To apply a changed `1-config.yaml`, set up a fresh server with it, which is the tested way.

> **Warning:** Rerunning `3-setup.sh` on a server that's already set up replaces the user's `~/.zshrc` and `~/.zprofile`, losing your edits, and replaces `~/.ssh/authorized_keys` with root's copy, dropping any keys you added since.

## Help

- **Setup problems:** see [Troubleshooting](docs/troubleshooting.md).
- **Questions:** open an issue at [CUTEkit issues on GitHub](https://github.com/joshkaspar/CUTEkit/issues).
- **Bug reports:** open an issue there too, with your `1-config.yaml` and the output of the step that failed.

## Contributing

CUTEkit is moving from generated scripts to `cutekit install` ([#20](https://github.com/joshkaspar/CUTEkit/issues/20)). Design decisions are in [`docs/adr/`](docs/adr/) and project terms in [`GLOSSARY.md`](GLOSSARY.md).

## License

[MIT](LICENSE)
