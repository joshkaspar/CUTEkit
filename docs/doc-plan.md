# Doc plan

Phase: Complete

## Decisions

- **Project type:** CLI or developer tool
- **Size tier:** standard
- **Audience:** `README.md`, `docs/configuration.md`, `docs/how-it-works.md`, and `docs/troubleshooting.md` are for the project's users (comfortable in a terminal and with SSH on a fresh Ubuntu 24.04 server). `GLOSSARY.md`, `docs/adr/`, and `docs/agents/` remain maintainer/contributor docs.
- **Scope:** `README.md`, `docs/configuration.md`, `docs/how-it-works.md`, `docs/troubleshooting.md`, plus replacing `0-start-here.md` with a one-line pointer to `README.md` (show the change to the interviewee first).
- **README length cap:** ~100 lines
- **One-liner:** It turns a fresh Ubuntu server into a ready-to-use terminal setup you can reach from anywhere, by SSH or in a browser, and keep up to date from one settings file.
- **Assumed knowledge:** Comfortable in a terminal and with SSH; has a fresh Ubuntu 24.04 server with root access and their SSH key already in root's `authorized_keys`.
- **Wrong uses:** Running on a server or laptop already in use, or on an OS other than Ubuntu 24.04 (creates a user, installs packages system-wide, and lock-down disables root and password SSH logins, risking clashes or lockout). Not a dotfiles manager.
- **Code changes:** changing in the background (last checked: `26e3930`) — issue #20 is moving setup from the generated `3-setup.sh` to `plan` and `install`; document what works today (`generate`, then `sudo bash 3-setup.sh`) and mark `plan` and `install` as coming.
- **Code issues:** drafted in `docs/doc-plan.md`

## Coverage table

| # | Surface | Source pointer | Target doc | Status | Trigger used |
|---|---|---|---|---|---|
| 1 | Setup and installation (requirements, download, first run) | `cutekit.py:1-34, 852-903`, `1-config.yaml:1-70` | `README.md` | covered – unverified | none |
| 2 | CLI commands and workflow (`generate`, `plan`, upcoming `install`) | `cutekit.py:852-976` | `README.md` | covered – verified | none |
| 3 | Config file schema (`system`, `shell`, `tools` fields) | `1-config.yaml`, `cutekit.py:35-151` | `docs/configuration.md` | covered – verified | naive-reader playback |
| 4 | Tool backends and default toolset (system packages, user tools, custom installs) | `1-config.yaml:71-414`, `cutekit.py:152-282` | `docs/configuration.md` | covered – verified | scar-tissue question |
| 5 | Generated setup script (`3-setup.sh`) and server provisioning | `cutekit.py:283-562` | `docs/how-it-works.md` | covered – verified | naive-reader playback |
| 6 | Shell and mise setup (`mise.toml`, `.zshrc.setup`) | `cutekit.py:176-239, 563-620` | `docs/how-it-works.md` | covered – verified | none |
| 7 | Generated guides (`4-post-install-steps.md`, `tool-reference.md`) | `cutekit.py:621-715` | `docs/how-it-works.md` | covered – verified | none |
| 8 | SSH hardening (`99-lock-doors.sh`) | `cutekit.py:716-818` | `docs/how-it-works.md` | covered – verified | naive-reader playback |
| 9 | Troubleshooting and validation errors | `cutekit.py:65-151, 283-562, 716-818, 904-930` | `docs/troubleshooting.md` | covered – verified | none |

## Unknowns

- RAM and disk space requirements for a fresh Ubuntu 24.04 server (row 1): never measured by maintainer.
- Whether `python3-yaml` is preinstalled on Ubuntu 24.04 cloud images (row 1): believed present via `cloud-init` but unconfirmed; minimal installs require `apt-get install -y python3-yaml`.
- Full end-to-end execution of `sudo bash 3-setup.sh` on a clean Ubuntu 24.04 server (row 1): `python3 cutekit.py generate` passed in a clean scratch directory (6 files written, `3-setup.sh` and `99-lock-doors.sh` executable), but `3-setup.sh` was not run on the local host.
- Behavior of `zellij setup --generate-auto-start zsh` during non-interactive SSH commands when `~/.zprofile` sources `~/.zshrc` (row 6): maintainer logs in interactively and has not tested non-interactive SSH with auto-start.
- Whether a cloud provider's `/etc/ssh/sshd_config.d/50-cloud-init.conf` overrides `/etc/ssh/sshd_config.d/99-hardening.conf` on Ubuntu 24.04 cloud images (row 8): maintainer has not checked for an overriding drop-in or tested a password login after running `99-lock-doors.sh`.

## Contextual answers

- Issue #20 is moving setup from the generated `3-setup.sh` to `plan` and `install`; document what works today (`generate`, then `sudo bash 3-setup.sh`) and mark `plan` and `install` as coming (Plan phase; role: maintainer)
- One-liner: turns a fresh Ubuntu server into a ready-to-use terminal setup reachable from anywhere by SSH or in a browser, kept up to date from one settings file (Plan phase; role: maintainer)
- Assumed knowledge: terminal and SSH comfort, plus a fresh Ubuntu 24.04 server with root access and SSH key already in root's `authorized_keys` (Plan phase; role: maintainer)
- Wrong uses: existing server/laptop or non-Ubuntu-24.04 OS (creates user, installs system-wide packages, lock-down disables root/password SSH logins); not a dotfiles manager (Plan phase; role: maintainer)
- `0-start-here.md` repeats the README's steps and should become a one-line pointer to `README.md` after showing the change first (Plan phase; role: maintainer)
- Tested on cheap VPSes and a local VM; post-setup pain points were Zellij web terminal reverse proxy + login token setup, and `mise` tools missing in SSH login shells until the `--shims` fix in commit `06b4772` (row 1, fresh server setup; role: maintainer)
- Cloud images had `curl` out of the box (and likely `python3-yaml` via `cloud-init`, unconfirmed); a minimal Ubuntu 24.04 install needed `python3-yaml` (row 1, `cutekit.py:353`; role: maintainer)
- Project status is Active; GitHub Discussions is not enabled, so both bug reports and questions use GitHub Issues (README phase; role: maintainer)
- `shell.family` is left over from an earlier version and ignored with nothing planned; `expose` was never finished and should be omitted from docs; `target_password` works but writes the password in plain text into `3-setup.sh`, so leave it blank unless deleting the script immediately after setup (row 3, `1-config.yaml:16,21`, `cutekit.py:46,340`; role: maintainer)
- `bat`, `ripgrep`, `git-delta`, and `visidata` are intentionally `apt` system packages so every user on the server gets them (matching `GLOSSARY.md`); `qemu-guest-agent` is for VMs and harmless on a VPS; `node` stays enabled for coding agents; `csh` and `zoxide` under `# Curl installers` are leftovers (row 4, `1-config.yaml:172-375`; role: maintainer)
- Today the maintainer rebuilds from a fresh server rather than re-running `3-setup.sh`; re-running after a partial failure before editing files has been fine; `ssh_hardening: false` failing on `cp 99-lock-doors.sh` is a confirmed bug — document "leave it true for now" (row 5, `cutekit.py:443,458-471`; role: maintainer)
- Leaving `tool-reference.md` out of `~/CUTEkit-main/` and omitting `curl` tools from `build_install_list_lines()` are both oversights; document current behavior and draft as code issues (row 7, `cutekit.py:468-471,819-839`; role: maintainer)
- No `systemctl reload ssh` quirks observed on Ubuntu 24.04; has not checked for `50-cloud-init.conf` overriding `99-hardening.conf` or tested password refusal afterwards — log override as unknown and include `sshd -T` check for readers (row 8, `cutekit.py:763-786`; role: maintainer)
- Additional troubleshooting items: Zellij web terminal needs `zellij web --create-token` (shown once) and reverse proxy configured before loading; `mise` tools missing over SSH was the old `--shims` issue fixed in `06b4772` (row 9; role: maintainer)

## Promotion candidates

## Planned visuals

- Flow diagram showing `1-config.yaml` through `cutekit.py generate`, server provisioning, SSH hardening, and browser access via Caddy to Zellij (`docs/how-it-works.md`, top): Flow from 1-config.yaml through cutekit.py generate, 3-setup.sh, 99-lock-doors.sh, and Caddy to Zellij on localhost:8082.; built by /doc-polish

## Companion files

- `LICENSE` (present): MIT License.
- `CONTRIBUTING.md` (missing): local `python3 cutekit.py generate` test command and pointers to `GLOSSARY.md` and `docs/adr/` lower the barrier for newcomers; suggested to the interviewee; accepted for future addition.
- `.github/ISSUE_TEMPLATE/` YAML bug-report form (missing): structured fields for Ubuntu version, config snippet, and steps to reproduce speed up triage; suggested to the interviewee; accepted for future addition.
- `.github/PULL_REQUEST_TEMPLATE.md` (missing): short summary, linked issue, and how-it-was-tested checklist speeds up review; suggested to the interviewee; accepted for future addition.

## Hazards

- Setting `system.target_password` writes the password in plain text into `1-config.yaml` and into the generated `3-setup.sh` (`1-config.yaml:16`, `cutekit.py:331,340`): warning added in `docs/configuration.md` under `system`.
- `backend: curl` pipes a remote script directly to `bash` without checksum verification (`cutekit.py:497,502`): warning added in `docs/configuration.md` under `Tool backends`.
- Re-running `3-setup.sh` overwrites `~/.zshrc`, `~/.zprofile`, `~/.config/mise/config.toml`, and `~/.ssh/authorized_keys` (`cutekit.py:443,458-467`): warning added in `docs/how-it-works.md` under `Server provisioning`.
- `99-lock-doors.sh` disables root and password SSH login and can lock out anyone without a working SSH key (`cutekit.py:767-768`): warning added in `README.md` (Limits & Setup) and `docs/how-it-works.md` (SSH hardening).

## Code issues

- `shell.family` in `1-config.yaml:21` is never read by `cutekit.py` (leftover from an earlier version; `/usr/bin/zsh` is hardcoded at `cutekit.py:422`): drafted here.
- `Tool.expose` (`cutekit.py:46,106`) is parsed from YAML but never used anywhere in `cutekit.py` (unfinished feature): drafted here.
- `MISE_BACKENDS` (`cutekit.py:120`) omits `gem` (mentioned at `1-config.yaml:380`), and `validate()` (`cutekit.py:122-140`) does not warn on unknown backends, so an unrecognized backend is silently skipped: drafted here.
- `csh` (`1-config.yaml:172`) and the `# Curl installers` section comment above `zoxide` (`1-config.yaml:299-301`) are leftovers in `1-config.yaml`: drafted here.
- Setting `system.ssh_hardening: false` skips writing `99-lock-doors.sh` (`cutekit.py:802-804`), but `3-setup.sh` unconditionally runs `cp "$SCRIPT_DIR/99-lock-doors.sh" ...` under `set -euo pipefail` (`cutekit.py:469`), crashing setup: drafted here.
- `3-setup.sh` copies `99-lock-doors.sh` and `4-post-install-steps.md` into `~/CUTEkit-main/` (`cutekit.py:468-471`) but omits `tool-reference.md`: drafted here.
- `build_install_list_lines()` (`cutekit.py:819-839`) lists `apt` and `mise` tools in stdout and `tool-reference.md` but omits `curl` tools: drafted here.
- `99-lock-doors.sh` writes `/etc/ssh/sshd_config.d/99-hardening.conf` (`cutekit.py:763`), which sorts after `50-cloud-init.conf` under OpenSSH's first-match-wins drop-in precedence: drafted here.

## Drift found

- `README.md:45` claimed `generate` writes `~/.config/mise/config.toml` and omitted `99-lock-doors.sh` vs `cutekit.py:225, 458, 806` (`generate` writes `mise.toml` in the current directory and `99-lock-doors.sh`; `3-setup.sh` moves `mise.toml` into place): fixed in `README.md`.
- `README.md:2` used "workbench" and "environment" vs `GLOSSARY.md:9` ("workstation"): fixed in `README.md`.
