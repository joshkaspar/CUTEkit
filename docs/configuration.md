# Configuration

[Server settings](#server-settings-system) · [Shell settings](#shell-settings-shell) · [Tools](#tools-tools) · [Generated files](#generated-files) · [SSH lock-down](#ssh-lock-down)

Everything CUTEkit sets up comes from `1-config.yaml`. After you edit it, generate the setup files again before you run setup:

```bash
python3 cutekit.py generate
```

Edit `1-config.yaml`, not the generated files: `generate` overwrites them each time.

## Server settings (`system:`)

| Setting | Default | What it does |
|---|---|---|
| `target_user` | `""` | The name of the non-root user to create. If blank, `3-setup.sh` asks for it. If the user already exists, setup keeps them and skips creating them. |
| `target_password` | `""` | The new user's password, which they need for `sudo`. If blank, `3-setup.sh` asks for it without showing what you type. It is set only when the user is created. |
| `copy_root_ssh_keys` | `true` | Copies root's `/root/.ssh/authorized_keys` to the new user, so you can log in as them with the same key. If root has no such file, setup prints a warning and carries on. |
| `ssh_hardening` | `true` | Writes `99-lock-doors.sh`, which turns off root login and password login over SSH; see [SSH lock-down](#ssh-lock-down). Leave it `true` for now, because of the bug below. |

> **Warning:** If you fill in `target_password`, it is written in plain text into the generated `3-setup.sh`. Leave it blank unless you delete `3-setup.sh` right after setup. Also avoid `$`, `` ` ``, `"` and `\` in it: the script puts the password inside double quotes, so these characters change it or break the script.

> **Warning:** With `copy_root_ssh_keys: false`, the new user has no SSH key. If you then run `99-lock-doors.sh`, password login is off too and you can't get in. Add a key to the new user's `~/.ssh/authorized_keys` and test it first.

> **Warning:** Don't set `ssh_hardening: false` yet. Because of a bug, `3-setup.sh` still tries to copy `99-lock-doors.sh` and stops partway, after installing APT packages and before installing the mise tools. To skip the lock-down, leave the setting `true` and don't run `99-lock-doors.sh`.

## Shell settings (`shell:`)

The new user's shell is always zsh.

| Setting | Default | What it does |
|---|---|---|
| `family` | `zsh` | Currently ignored. Changing it doesn't change the shell. |
| `setup_file` | `.zshrc.setup` | The name of the generated shell file. `3-setup.sh` copies it to the new user's `~/.zshrc`. |
| `defaults` | a starter zsh setup (prompt, history, completion) | Goes at the top of the generated shell file. Replace it with your own zsh setup, or empty it. The lines each tool needs follow it, under `# === REQUIRED TOOL-SPECIFIC ENTRIES ===`. |

After setup, edit `~/.zshrc` directly to change your shell. Running `3-setup.sh` again replaces it.

## Tools (`tools:`)

Each entry under `tools:` is one tool. To add a tool, add an entry, or uncomment one of the examples at the bottom of `1-config.yaml`. To remove one, delete or comment out its entry.

### Default tools

The default `1-config.yaml` installs these:

| Group | Tools | Installed with |
|---|---|---|
| Shell | zsh, with atuin, fzf, navi and zoxide | APT (zsh), mise (the rest) |
| Terminal multiplexer | zellij, with its built-in web terminal | mise |
| Git tools | git, gh, lazygit, git-delta | APT (git, git-delta), mise (gh, lazygit) |
| Terminal utilities | btop, bat, ripgrep, glow, micro, yazi, mc, visidata, jq | APT (btop, bat, ripgrep, mc, visidata, jq), mise (glow, micro, yazi) |
| Runtimes and tool manager | mise, Node.js (LTS), Rust | APT (mise), mise (Node.js, Rust) |
| Server pieces | openssh-server, ufw (installed, not turned on), Caddy for HTTPS, qemu-guest-agent | APT |
| Basics | ca-certificates, curl, wget, gnupg, unzip, xz-utils, build-essential, csh | APT |

The config also has commented-out entries you can turn on, such as go, ruby, uv, and the claude, codex and gemini command-line tools.

### Adding a tool

A tool from the mise registry needs only its name:

```yaml
  - name: lazygit
```

A fuller entry, from the default config, with a version, shell setup and a note:

```yaml
  - name: atuin
    version: latest
    shell_setup:
      - 'eval "$(atuin init zsh)"'
    reference:
      - 'Shell history sync and search - replaces Ctrl+R'
```

### Keys for every tool

| Key | Default | What it does |
|---|---|---|
| `name` | — | The tool's label in messages and generated files. For the `mise` backend, it must also be the tool's exact name in the [mise registry](https://mise.jdx.dev/registry.html). |
| `backend` | `mise` | How the tool is installed. See [Backends](#backends). |
| `shell_setup` | none | Lines added to the generated shell file, and so to `~/.zshrc`, in the order the tools appear. |
| `post_install` | none | Steps added under the tool's name in `4-post-install-steps.md`, the checklist you follow after setup. |
| `reference` | none | Background notes added to `tool-reference.md`. |
| `apt_deps` | none | Extra APT packages to install first. They join the single APT install, whatever the tool's backend. |

### Backends

| Backend | Installs with | Required keys | Installed for |
|---|---|---|---|
| `apt` | APT, from Ubuntu's repositories or one you add with `custom_setup` | `package` | the whole system |
| `mise` | mise, looking `name` up in the mise registry | none | the new user |
| `aqua`, `github`, `gitlab`, `npm`, `pipx`, `cargo`, `go`, `asdf` | mise, using that mise backend | `source` (for example `owner/repo` for `github`, the package name for `npm`) | the new user |
| `curl` | `curl -fsSL <url> \| bash`, run as the new user | `url` | the new user |

Some mise backends need a runtime from the config: `npm` needs the `node` entry and `cargo` needs the `rust` entry. Both are on in the default config.

### Keys for some backends

| Key | Backends | What it does |
|---|---|---|
| `package` | `apt` | The exact APT package name. |
| `source` | mise backends other than `mise` | Where mise finds the tool, written into `mise.toml` as `<backend>:<source>`. |
| `version` | all mise backends | `latest` (the default), `lts`, or an exact version such as `1.2.3`. |
| `url` | `curl` | The install script's address. It is piped straight into `bash`. |
| `custom_setup` | `apt` | Commands run as root before the APT install, usually to add a GPG key and an APT source. Ignored for other backends. |
| `installed_check` | `apt`, `curl` | A shell command. If it succeeds, setup skips the tool's `custom_setup` (for `apt`) or its whole install (for `curl`). For `apt` the package is still passed to APT, which leaves it alone if it's installed. Ignored for mise backends. |

Without `installed_check`, a `curl` tool's install script runs again every time you run `3-setup.sh`.

### Versions

Server-wide tools follow `latest` (or `lts`) and there is no lockfile, so `mise upgrade` keeps them current. To pin an exact version for one project, set it in that project:

```bash
cd ~/my-project && mise use node@20
```

This writes `./mise.toml`, and mise switches versions when you `cd` in and out.

### Mistakes `generate` doesn't catch

`generate` prints warnings for a missing `package`, `source` or `url`, but writes the files anyway. Some mistakes it doesn't report at all:

| Mistake | What happens |
|---|---|
| A misspelled `backend`, such as `crago` | The tool is left out of every generated file, with no warning. |
| A mise backend other than `mise` with no `source` | A warning, then `mise.toml` gets an entry like `"cargo:None"`, which names no real tool, so expect `mise install` to fail during setup. |
| A misspelled key, such as `shell-setup` | The key is ignored. |

To check a new entry, run `generate` and look for the tool in the list it prints and in the files it writes.

> **Warning:** Setup downloads and runs code from the internet. `curl` tools pipe a remote script into `bash` as the new user, and `custom_setup` blocks run as root. The default config uses them to add the mise and Caddy APT repositories. Add only sources you trust.

## Generated files

`generate` writes these files into the folder you run it from. `3-setup.sh` looks for the others next to itself, so keep them together.

```mermaid
flowchart LR
    accTitle: How CUTEkit's files flow
    accDescr: generate turns 1-config.yaml into six files; 3-setup.sh copies four of them into the new user's home folder.

    config["1-config.yaml"] -->|python3 cutekit.py generate| folder

    subgraph folder["CUTEkit folder"]
        setup["3-setup.sh"]
        mise["mise.toml"]
        zsh[".zshrc.setup"]
        post["4-post-install-steps.md"]
        lock["99-lock-doors.sh"]
        ref["tool-reference.md"]
    end

    subgraph home["New user's home folder"]
        miseconf["~/.config/mise/config.toml"]
        rc["~/.zshrc"]
        kit["~/CUTEkit-main/"]
    end

    mise -->|copied by 3-setup.sh| miseconf
    zsh -->|copied by 3-setup.sh| rc
    post -->|copied by 3-setup.sh| kit
    lock -->|copied by 3-setup.sh| kit
```

| File | What it is | Where setup puts it |
|---|---|---|
| `3-setup.sh` | The setup script you run as root | Stays in the CUTEkit folder |
| `mise.toml` | The list of mise-managed tools and versions | Copied to the new user's `~/.config/mise/config.toml` |
| `.zshrc.setup` (or your `setup_file` name) | Your shell `defaults`, then each tool's `shell_setup` lines | Copied to the new user's `~/.zshrc` |
| `4-post-install-steps.md` | The after-setup checklist, from each tool's `post_install` | Copied to the new user's `~/CUTEkit-main/` |
| `tool-reference.md` | What gets installed, then each tool's `reference` notes | Stays in the CUTEkit folder |
| `99-lock-doors.sh` | The SSH lock-down script (only with `ssh_hardening: true`) | Copied to the new user's `~/CUTEkit-main/` |

Setup also writes the new user's `~/.zprofile`, containing `source ~/.zshrc`, so that SSH logins load the same shell setup.

Each run of `generate` overwrites these files, and each run of `3-setup.sh` overwrites the copies in the new user's home folder.

## SSH lock-down

`99-lock-doors.sh` turns off root login and password login over SSH. First log in as the new user with your key from a new terminal. Then run it from that session:

```bash
sudo bash ~/CUTEkit-main/99-lock-doors.sh
```

It asks you to confirm with `y`; any other answer stops it. Then it:

1. Writes `/etc/ssh/sshd_config.d/99-hardening.conf` with `PermitRootLogin no` and `PasswordAuthentication no`.
2. Tests the SSH configuration with `sshd -t`, and stops if the test fails.
3. Reloads SSH. Sessions that are already open stay connected.

### Check that it worked

The script ends with `Doors locked.` even when another file keeps password login on. To see what SSH actually uses:

```bash
sudo sshd -T | grep -E '^(passwordauthentication|permitrootlogin)'
```

You should see:

```console
passwordauthentication no
permitrootlogin no
```

If either still says `yes`, another file in `/etc/ssh/sshd_config.d/` sets it. SSH reads these files in name order and keeps the first value it finds, so a file such as `50-cloud-init.conf` with `PasswordAuthentication yes` wins over `99-hardening.conf`. To find it:

```bash
grep -rniE 'passwordauthentication|permitrootlogin' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

### Undoing it

While you still have a session open, you can undo the lock-down:

```bash
sudo rm /etc/ssh/sshd_config.d/99-hardening.conf
sudo systemctl reload ssh
```

Once you have no session and your key no longer works, you can't get back in over SSH.

> **Warning:** If the `sshd -t` test fails, the script stops, but `99-hardening.conf` stays in place and takes effect the next time SSH restarts or the server reboots. Fix or remove the file before then.
