# Doc plan

Phase: Complete

## Decisions

- **Project type:** CLI or developer tool (open source, MIT)
- **Size tier:** standard
- **Audience:** README, docs/configuration.md and docs/troubleshooting.md: the project's users (people setting up a server). Contributors get only a short README pointer for now.
- **Scope:** README, docs/configuration.md, docs/troubleshooting.md. `0-start-here.md` folded into the README and replaced by a one-line pointer (show the maintainer the change first). `docs/agents/` deliberately left out (guidance for coding agents). No CONTRIBUTING.md (see Companion files).
- **README length cap:** about 100 lines
- **One-liner:** It turns a fresh Ubuntu server into a ready-to-use terminal setup you can reach from anywhere, by SSH or in a browser, all described in one settings file. (Reworded in row 9: no update command yet; restore the update promise when one exists.)
- **Assumed knowledge:** comfortable in a terminal and with SSH; has a fresh Ubuntu 24.04 server with root access and their SSH key already in root's `authorized_keys`.
- **Wrong uses:** running it on a server or laptop already in use, or on anything other than Ubuntu 24.04: it creates a user, installs packages system-wide, and the lock-down step turns off root and password SSH logins, so it can clash with an existing setup or lock the reader out. Not a dotfiles manager.
- **Code changes:** changing in the background (last checked: 26e3930, 2026-12-18). The #20 migration to `cutekit install` / `plan` (ADR-0003) is ongoing. Document what works today (`python3 cutekit.py generate`, then `sudo bash 3-setup.sh`) and mark `plan` and `install` as coming.
- **Code issues:** drafted here, for the maintainer to file on GitHub Issues (the tracker named in `docs/agents/issue-tracker.md`; not reachable from this clone).

## Coverage table

| # | Surface | Source pointer | Target doc | Status | Trigger used |
|---|---|---|---|---|---|
| 1 | Setup and installation (download, `generate`, `sudo bash 3-setup.sh`, prerequisites) | `README.md`, `0-start-here.md`, `cutekit.py:885-901`, `cutekit.py:283-560` | README | covered – unverified (step 3 `generate` verified in a temp clone of 26e3930 on 2026-12-18; steps 4–7 untested: no container tool on the maintainer's machine, maintainer declined installing Docker) | host-state: last fresh-server setup |
| 2 | What gets installed by default | `1-config.yaml:71-` (uncommented `tools:` entries) | README (one line) + docs/configuration.md "Default tools" | covered – verified (matches `generate` output in a temp clone) | none |
| 3 | Commands: `generate` now; `plan` and `install` coming | `cutekit.py:852-883`, `cutekit.py:931-965` | README | covered – verified (`--help` and `generate` run in a temp clone of 26e3930, 2026-12-18) | none |
| 4 | Server and shell settings (`system:`, `shell:`) | `1-config.yaml:14-70`, `cutekit.py:537-620` | docs/configuration.md | covered – verified (code read; `ssh_hardening: false` and `family` tested with `generate` in a temp clone; maintainer confirmed) | naive-reader playback (`target_password`) |
| 5 | Adding or changing a tool: backends and per-tool keys | `1-config.yaml:71-`, `cutekit.py:35-150` | docs/configuration.md | covered – verified (code read; bad entries tested with `generate` in a temp clone; maintainer confirmed defaults) | naive-reader playback (`installed_check` on APT tools) |
| 6 | Generated files and where each one ends up | `cutekit.py:1-17`, `cutekit.py:211-235`, `cutekit.py:450-480`, `cutekit.py:621-715` | README (short list) + docs/configuration.md | covered – verified (code read; files seen from `generate` in a temp clone) | none (purely factual) |
| 7 | After setup: shell, web terminal, reverse proxy (`4-post-install-steps.md`) | `cutekit.py:621-652`, `post_install:` entries in `1-config.yaml` | README | covered – verified (README step 7 checked against `1-config.yaml:314-366`; checklist steps themselves not run) | none (experience question on reboot: unknown) |
| 8 | SSH lock-down (`99-lock-doors.sh`) | `cutekit.py:716-817`, `1-config.yaml:18` | README (warning) + docs/configuration.md | covered – verified (code read; drop-in precedence verified with `sshd -T` on a throwaway config; not run on a real server) | none |
| 9 | Keeping the server up to date / rerunning | `cutekit.py:418-471` (rerun behaviour); maintainer answer | README | covered – verified (rerun warnings from code; update routine and fresh-server rebuild from the maintainer) | none |
| 10 | Troubleshooting: config errors, validation warnings, setup script failures | `cutekit.py:65-82`, `cutekit.py:122-150`, `cutekit.py:910-918`, `exit 1` sites in generated scripts (`cutekit.py:316`, `:737`, `:755`) | docs/troubleshooting.md | covered – verified (`generate` errors captured in a temp clone; after-setup fixes from `1-config.yaml` post_install, commit 06b4772 and the maintainer; not run on a server) | none |
| 11 | Contributing pointer: the #20 migration, ADRs and glossary | `docs/adr/`, `GLOSSARY.md`, `cutekit.py:931-938` | README (short pointer) | covered – verified (`docs/adr/`, `GLOSSARY.md` exist; #20 named in `cutekit.py:931-938` and commit 26e3930) | none |
| – | Environment variables | none: the code reads none | – | deliberately left out | none |
| – | Coding-agent guidance | `docs/agents/` | – | deliberately left out | none |

Status is one of: covered – unverified, covered – verified, to be written, deliberately left out. Judge it from the target doc's audience. Row 1 is always setup and is never left out.

## Unknowns

- Does the README smoke test (`zellij --version` as the new user over SSH) pass on a fresh server? (row 1): not run; no clean server or container available.
- Is `python3-yaml` preinstalled on Ubuntu 24.04 cloud images? (row 1): maintainer believes yes (cloud-init uses it) and that a minimal install needed it; unconfirmed, so the README says to check.
- Other places a fresh setup gets stuck, beyond the web terminal and the old shims bug (row 1): maintainer unsure of details.

- Is rerunning `3-setup.sh` on a set-up server otherwise safe (row 9)? Never tested; the maintainer rebuilds from a fresh server instead. README documents rebuilding as the tested path.

- Is the Zellij web terminal reachable after a reboot, before anyone logs in over SSH (row 7, `1-config.yaml:326`)? Maintainer never tested it.

- Do the cloud images you use ship `/etc/ssh/sshd_config.d/50-cloud-init.conf` with `PasswordAuthentication yes` (row 8)? Not checked.

## Contextual answers

- Never tested a password login after running the lock-down (row 8; role: maintainer)
- "No undo" means you can't get back in once locked out; while a session is open, deleting `99-hardening.conf` and reloading SSH undoes it. Docs reworded to say that (row 8; role: maintainer)
- Lock-down check: docs tell readers to run `sudo sshd -T | grep …` after `99-lock-doors.sh` (row 8; role: maintainer decision)

- Tested mostly on cheap VPSes and a local VM. Stumbles came after setup: the Zellij web terminal needs the reverse proxy and its login token sorted out; mise tools were missing in SSH login shells until the `--shims` fix (06b4772, now at `1-config.yaml:152`) (row 1, rows 7 and 10; role: maintainer)
- `python3-yaml` probably preinstalled on cloud images via cloud-init; a minimal install needed it — unconfirmed (row 1; role: maintainer)

- Moving CUTEkit's shell and mise config to `/etc` (ADR-0001) is planned under #20; today's `3-setup.sh` still writes `~/.zshrc`, `~/.zprofile`, `~/.config/mise/config.toml` (row 1, `cutekit.py:457-467`; role: maintainer)

- Document the working `generate` → `sudo bash 3-setup.sh` flow; mark `plan` and `install` as coming (Plan phase, interview answer; role: maintainer)

- Applying a changed config: has mostly rebuilt from a fresh server rather than rerun the script; didn't know a rerun replaces `authorized_keys`; keep both rerun risks as warnings (row 9; role: maintainer)
- Why it exists: the same terminal setup on any cheap server, reachable from a browser on any device, without redoing it by hand (README; role: maintainer)
- Help: no GitHub Discussions; questions and bug reports both go to GitHub Issues (README; role: maintainer)

- `ssh_hardening: false` breaking setup is a bug; document "leave it true for now" (row 4; role: maintainer)
- `shell.family` is left over from an earlier version; nothing is planned for it (row 4; role: maintainer)
- Filling in `target_password` works, but leaves it in plain text in `3-setup.sh`; leave it blank unless you delete the script right after setup (row 4; role: maintainer)

- `backend` and `version` are optional, defaulting to `mise` and `latest`; docs say so (row 5; role: maintainer)
- Meant `installed_check` to skip an APT tool's setup on reruns; never checked. Code skips only `custom_setup`; told the maintainer; docs follow the code (row 5; role: maintainer)

- Keeps tools current by running `mise upgrade` and `sudo apt upgrade` by hand now and then; nothing scheduled (row 9; role: maintainer). README adds `sudo apt update` before `apt upgrade` so APT sees new versions.
- One-liner reworded to drop "keep up to date" until an update command exists (row 9; role: maintainer decision)

- A rerun of `3-setup.sh` after a partial failure on a fresh server hasn't caused trouble; troubleshooting says fix the cause and rerun (row 10; role: maintainer)
- README length: "What you get" list moved to docs/configuration.md "Default tools" (row 10; role: maintainer decision)

## Promotion candidates

- Missing mise tools in SSH sessions: zsh login shells need `~/.zprofile` sourcing `~/.zshrc` and `mise activate zsh --shims` (source: commit 06b4772): docs/troubleshooting.md (row 10); written as the `zellij: command not found` entry.
- Zellij web terminal needs a login token (`zellij web --create-token`, shown once) and a reverse proxy on `localhost:8082` (source: maintainer answer, `1-config.yaml:325-329`): docs/troubleshooting.md "web terminal won't load" entry (row 10); README keeps only its checklist pointer. Accepted.

- `shell.family` is a leftover with no effect (source: maintainer answer, row 4): a comment at `1-config.yaml:21` saying it's ignored, for the maintainer to add; pending.

- "No undo" wording in the generated scripts (`cutekit.py:524`, `:725`, `:746`): suggest the maintainer reword the script messages to "you can't get back in once locked out; while a session is open, delete the file and reload SSH". Docs already say this. Pending (code change, maintainer's).

## Planned visuals

- Mermaid diagram of the file flow (`1-config.yaml` → `generate` → six files → copies in the new user's home), in docs/configuration.md "Generated files", with `accTitle`/`accDescr`. Built by `/doc-polish` 2026-12-18; not test-rendered (no Mermaid renderer locally).

- Screenshot of a Zellij session in a browser tab (the web terminal through Caddy), for the top of the README. Alt text: "A Zellij terminal session running in a browser tab, served from a CUTEkit server." Until it exists, the real `generate` output stands in. Maintainer will capture it on a real CUTEkit server (not locally); still planned. When it exists, it replaces the README's `generate` output block to stay within the cap.

## Companion files

- CONTRIBUTING.md (missing): would hold code layout, the #20 migration path, how to use the ADRs and glossary, and the issue labels in `docs/agents/triage-labels.md`; suggested to the maintainer, who will add it themselves. README carries a short pointer meanwhile.
- Issue and PR templates (missing): not raised; low value for a small project.

## Hazards

- `target_password` set in `1-config.yaml` is written in plain text into `3-setup.sh` (`cutekit.py:331`, `:340`): warning in docs/configuration.md next to the setting.
- Setup downloads and runs installers from the internet as root or as the new user (`curl … | bash` for curl tools, `cutekit.py:487-499`; custom apt repos for mise and caddy, `1-config.yaml` custom_setup): note in docs/configuration.md under tool backends.

- `99-lock-doors.sh` turns off root and password SSH logins with no undo; run before key login as the new user is confirmed, it can lock the reader out (`cutekit.py:716-790`): written in README Setup step 6 and docs/configuration.md "SSH lock-down".
- Rerunning `3-setup.sh` on a set-up server overwrites the user's `~/.zshrc` and `~/.zprofile` (losing edits the zsh post-install note invites, `1-config.yaml:318-319`) and replaces `~/.ssh/authorized_keys` with root's copy, dropping keys added since (`cutekit.py:443`, `:458-466`): written as a warning in README "Keeping a server up to date".
- `copy_root_ssh_keys: false` leaves the new user with no SSH key (`cutekit.py:438`); running `99-lock-doors.sh` afterwards turns off password login and locks the reader out unless they added a key themselves: warning in docs/configuration.md next to the setting (row 4).
- Setup on an already-used machine overwrites the new user's `~/.zshrc`, `~/.zprofile` and `~/.config/mise/config.toml` and installs packages system-wide (`cutekit.py:457-467`): written as a warning in README "Before you start".

## Code issues

- `generate` ends with `Next: bash 3-setup.sh`, but `3-setup.sh` refuses to run without root and says to use `sudo bash 3-setup.sh` (`cutekit.py:901`, `:315`). The README uses `sudo`. Drafted here.

- Current setup writes the user's own config files, against ADR-0001: `3-setup.sh` copies `.zshrc.setup` over `~/.zshrc`, writes `~/.zprofile`, and copies `mise.toml` to `~/.config/mise/config.toml` (`cutekit.py:457-467`); ADR-0001 says `/etc/zsh/*` and `/etc/mise/config.toml`. Maintainer confirmed: the move to `/etc` is planned under #20; document today's behaviour. Drafted here.

- Rerunning `3-setup.sh` replaces the user's `~/.ssh/authorized_keys` with root's copy, silently dropping keys added after setup (`cutekit.py:443`). Maintainer didn't know it did this. Drafted here.

- With `ssh_hardening: false`, `generate` writes no `99-lock-doors.sh`, but `3-setup.sh` still runs `cp "$SCRIPT_DIR/99-lock-doors.sh" …` (`cutekit.py:469`) under `set -euo pipefail` (`cutekit.py:303`), so setup stops after creating the user and installing apt packages, before mise tools. Verified in a temp clone (generated script line 116). Maintainer confirmed it's a bug; docs say leave `ssh_hardening: true` for now. Drafted here.
- `shell.family` (`1-config.yaml:21`) is read nowhere; the user's shell is always `/usr/bin/zsh` (`cutekit.py:421`, `:428-430`). Maintainer: left over from an earlier version, nothing planned; docs say it's ignored. Drafted here.
- `target_password` and `target_user` are written inside double quotes in `3-setup.sh` (`cutekit.py:334`, `:340`), so `$`, backtick, `"` or `\` in them get expanded or break the script. Docs warn against these characters. Drafted here.

- A tool with an unknown or misspelled `backend` (e.g. `crago`) is silently left out of every generated file, with no warning (`cutekit.py:121`, `:127-138`, `:156`, `:263`, `:278`). Verified in a temp clone. Drafted here.
- A mise-managed backend other than `mise` with no `source` only warns, then writes `"cargo:None" = "latest"` into `mise.toml` (`cutekit.py:131-132`, `:172`), so `mise install` will fail during setup. Verified in a temp clone. Drafted here.
- Misspelled per-tool keys (e.g. `shell-setup`) are silently ignored (`cutekit.py:91-108` uses `.get`), although the comment at `cutekit.py:33` says named fields catch typos. Verified in a temp clone. Drafted here.
- `expose` is parsed (`cutekit.py:46`, `:106`) but never used, and is not in the config examples. Left out of docs. Drafted here.

- `99-lock-doors.sh` writes `/etc/ssh/sshd_config.d/99-hardening.conf` (`cutekit.py:763`). sshd keeps the first value it reads and reads drop-ins in name order, so an earlier file such as cloud-init's `50-cloud-init.conf` with `PasswordAuthentication yes` wins and password login stays on, while the script reports "Doors locked." Precedence verified locally with `sshd -T` on a throwaway config; not tested on a real Ubuntu 24.04 cloud image. Drafted here.
- `99-lock-doors.sh` writes the drop-in before `sshd -t` (`cutekit.py:763-779`); if the test fails, the script stops but leaves the file in place, to take effect at the next sshd restart or reboot. Drafted here.

- An APT tool with no `package` warns, then still appears in the printed APT list and `tool-reference.md`, but is left out of `3-setup.sh` (`cutekit.py:263` vs the summary list). Verified in a temp clone. Drafted here.
- An empty config file crashes `generate` with `AttributeError: 'NoneType' object has no attribute 'get'` instead of a clear message (`cutekit.py:912-914`). Verified in a temp clone. Drafted here.

## Drift found

- README Setup step 7 said the checklist covers git; `git` has only `reference` notes (`1-config.yaml:176-181`), which go to `tool-reference.md`. The checklist covers zsh, the Zellij web terminal, ufw, Caddy and SSH lock-down (`1-config.yaml:314-366`). Fixed in README step 7.
- `1-config.yaml:77` and `:102` mark `backend` and `version` REQUIRED, but the code defaults them to `mise` and `latest` (`cutekit.py:96`, `:194`). Docs call them optional (maintainer's decision); the config comments still say REQUIRED, for the maintainer to update.
- `1-config.yaml:90` says "setup is skipped if it exits 0", but for APT tools `installed_check` skips only `custom_setup` (`cutekit.py:373-375`). Docs follow the code; comment fix for the maintainer.

- README "Default install" omits tools the config enables: caddy, ufw, node, rust, qemu-guest-agent, openssh-server, csh, mc, build-essential and others (`1-config.yaml:71-`). Fix in docs (row 2).
- README setup ends at "read 4-post-install-steps.md"; it skips the checks `3-setup.sh` prints at the end: log in as the new user from a new terminal before running `sudo bash ~/CUTEkit-main/99-lock-doors.sh` (`cutekit.py:500-523`). Fixed in README Setup steps 5–6.

- README says `generate` writes `~/.config/mise/config.toml`; it writes `mise.toml` in the current folder, and `3-setup.sh` later copies it to `~/.config/mise/config.toml` (`cutekit.py:216-235`, `:457-458`). Fixed: removed from README; full file list goes in docs/configuration.md (row 6).
- README "3. Generate the files" lists the generated files but omits `99-lock-doors.sh` (written by `write_lock_doors_sh`, `cutekit.py:798`). Fixed: README Setup step 3 says six files; step 6 runs it.
