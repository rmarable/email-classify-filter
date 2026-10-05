# M5 Linux verification

**Status: parked 2026-10-04** (operator decision; SPEC OD-421 on `main`). Drafted 2026-10-03 as milestone V1.6; moved to roadmap milestone M5, after M4. v1.0.0 is macOS-only.

**On resume:** rebase branch `m5-linux` onto `main`; check that OD-411 to OD-420 (used in this branch's SPEC edits) are still free, and renumber if not; re-create the VMs (below; the images are re-downloaded); re-check the facts in "Step 0 facts" (versions move). Real-service tests need the operator's go-ahead each time; their code stays in the session scratchpad.

Scope: design plan §V1.6 (now M5), SPEC §21.1 (two Linux rows), §21.2 (Linux line), OD-224 (polkit + `jeepney`).

## Decisions (operator, 2026-10-03/04; SPEC OD-411 to OD-420 on this branch)

- E1: headless tests in Lima VMs on the Mac; E2: performance run in the VM, CPU-only Ollama, recorded as a lower bound for CPU-only Linux, not as typical; E3: polkit built in this milestone (OD-224).
- D1: Ubuntu 26.04 LTS (main), Debian 13, Rocky Linux 10 (RHEL-style; AlmaLinux 10 if no arm64 Rocky image); Fedora dropped; all arm64; x86_64 covered by CI only.
- D2 (a): the CLI rewrites the unit (widened by R3; revisit after step 2b per R2). D3 (locked keyring before login: limit + pause, or prefer systemd-creds under linger): decided after step 2a.
- D4: Linux shadow run with the real test mailbox and test Slack workspace. D5: commit per step, split when large. D6: one plan review, findings R1-R17 below, all accepted.
- R14: the desktop VM is UTM (free), one Ubuntu 26.04 desktop VM, for Secret Service after a graphical login, polkit and `notify-send`.

Real-service tests (steps 2, 4, 5a, 6, 8, 9): operator go-ahead each time; throwaway code in the session scratchpad only (R13).

## Steps

0. **Decisions + VMs.** SPEC: OD rows for the above, §1.3 M5 environment, §21.1 note that real-service tests run on arm64 only (R16). Create Lima VMs from a scratch config with `mounts: []` and no port forwards (R12): Ubuntu 26.04, Debian 13, Rocky 10. Install UTM (`brew install --cask utm`) and one Ubuntu 26.04 desktop VM. Record distro, systemd, PAM, faillock, polkit, gnome-keyring versions, SELinux mode.
1. **Test suite on Linux** in the Ubuntu VM: `uv sync`, ruff, pyright, pytest (arm64; CI covers x86_64). `imap` tests via Docker/Podman in the VM or skip with the reason recorded. Fix what breaks.
2. **Real-service test: Linux secrets** (§21.1 row 1).
   a. Secret Service from a systemd user unit: under linger before any login, after an SSH login, after a desktop login (UTM); locked keyring; keyring's SecretService priority under linger; whether a `gcr` unlock prompt blocks the caller (R4).
   b. `systemd-creds --user` encrypt/decrypt unprivileged on Ubuntu, Debian, Rocky (SELinux enforcing); `LoadCredentialEncrypted=` in a user unit; path quoting; a listed `.cred` that was deleted (R3); unprivileged `systemd-creds decrypt --user` outside a unit (R2).
3. **Secret-store fixes** (split 3a/3b as needed):
   - R2: if 2b shows decrypt works outside a unit, `SystemdCredsStore.get` falls back to it (foreground `ecf watch`, `ecf-server destroy`); revisit D2 if that removes the need for restarts.
   - R3: at startup the service compares `creds/*.cred` with what it loaded and reports "unit out of date"; `ecf service start`, `ecf doctor` and `ecf upgrade` re-render the unit and restart, whichever command wrote the secret (addresses add/change/remove, Slack install/rotation, models API key, export key, restore).
   - R4: record the backend at the first secret write; on a later mismatch raise an alert instead of switching.
   - R1: on non-keychain backends record the new interpreter hash and don't flag `interpreter_changed`; unit test.
   - R10: unit passes `XDG_DATA_HOME` when set (or docs; decide in the step).
4. **Real-service test: PAM step-up** (§21.1 row 2, PAM half): python-pam from a systemd user unit, password over the socket; PAM service name per distro; running user only; `pam_faillock` deny count and tally dir when unprivileged (Rocky) (R6). Fixes: user from `pwd.getpwuid(os.getuid())`; ecf's limit below faillock's deny on Linux (or read `faillock.conf`).
5. **polkit step-up** (OD-224).
   a. Scratch probe on the UTM desktop (R7): subject = the CLI process via `SO_PEERCRED` (pidfd or pid + start time); service under linger; policy defaults `allow_active=auth_self`, `allow_inactive=no`, `allow_any=no`; per-request text via `$(key)` from a non-root caller.
   b. Build: `jeepney` direct dependency + license row, forbidden in the client's import-linter contract; policy file; one-time `sudo` install at `ecf service install`, removed at uninstall and destroy, updated on upgrade; `CheckAuthorization`; PAM fallback when no agent or policy; fake-bus tests.
6. **Real-service test: polkit dialog** on the UTM desktop.
7. **Rest of the Linux service path** (split as needed): linger check (doctor row; prompt in init and `ecf service install`; OD-098 documented) (R5); Ollama via the official installer, its system `ollama.service` on 11434 and the readiness check, `systemctl disable ollama` documented, `StandardError=append:` quoting (R8); Ollama memory/runner error wording; Ollama log rotation under systemd; power-source fixtures for USB-C `USB` chargers and `scope=Device` batteries (R9); crash loop under systemd vs ecf's breaker (R11); `notify-send` on the desktop; `ecf doctor`, `ecf upgrade`, `ecf destroy` on Linux.
8. **Performance run (E2):** Gemma 4 12B CPU-only in the Ubuntu VM, the step-8d synthetic load, recorded as a lower bound.
9. **Linux shadow run** (D4): a new install name (not `shadow`; the Mac shadow stays stopped, keywords second-install pause); `systemd-creds` headless backend in Lima, plus polkit approval on the UTM desktop; test mailbox and test workspace, preset A, shadow; init, checks, one approval with step-up, upgrade, destroy. Afterwards: Slack teardown checked (channels archived, app deleted); VM credentials removed and the VMs deleted (R13).
10. **Docs:** README, operator and admin guides (incl. locked secret store section), SECURITY.md Linux sections; CONTRIBUTING (Linux, VM how-to); `THIRD_PARTY_NOTICES` regenerated (jeepney); SPEC line 24, §11 status row, §11.6 distros (KWallet, KeePassXC untested), §21.1 results, §21.2; `ecf doctor` platform row; "unverified until M5" comments; arm64-only coverage stated (R15, R16); ADR only if a result changes a decision; CHANGELOG.
11. **Closing:** triage the two open minor findings against §1.5 item 5 (R17); full suite on macOS (0 skipped) and in the VM; tag request `ms-m5-linux`; merge.

## Plan review findings (2026-10-03, accepted 2026-10-04)

Code references are as of `86dc450`. "Unverified" items were not checked on Linux.

- **R1 Interpreter-hash warning never clears on Linux.** `_secret_store_report` (`service.py` ~548) flags `interpreter_changed` on every backend, while `ecf-server regrant` (`regrant.py` ~97) and `ecf service regrant` say "no re-grant needed" on Linux and record nothing; after a Python patch release `status`/`doctor` ask for a regrant forever. Fix: on non-Keychain backends record the new hash and don't flag; unit test.
- **R2 Foreground runs can't read systemd-creds secrets.** `SystemdCredsStore.get` reads only `$CREDENTIALS_DIRECTORY` (`systemd_creds.py`), unset under `ecf watch` (`watch.py` environment allow-list; the child isn't a unit) and under `ecf-server destroy` (needs the Slack token to revoke). Fix: test unprivileged `systemd-creds decrypt --user <file>` in 2b; if it works, fall back to it (may remove the need for D2's restart).
- **R3 Secret writers beyond D2's list.** Also: address password change and removal (`addresses.py`), Slack rotation (`slack_admin.py`), `models-api-key` (`model_watch.py`), export key (`export_keys.py`), restore (`restore.py`). A removed `.cred` the unit still lists probably fails the unit start (unverified, 2b); the new value lives only in memory until restart. Fix: at startup the service compares `creds/*.cred` with what it loaded and reports "unit out of date"; `ecf service start`, `doctor` and `ecf upgrade` (which never re-renders the unit, `upgrade_run.py`) fix it.
- **R4 Backend re-chosen at every process start.** `choose_backend` (`select.py`) depends on the process's `DBUS_SESSION_BUS_ADDRESS`: the lingering unit, `ecf watch` from a desktop shell and the foreground destroy can pick different backends. Fix: record the backend at the first secret write; alert on mismatch. In 2a also test keyring's SecretService priority under linger and whether a `gcr` unlock prompt blocks (needs a timeout) (unverified).
- **R5 Linger is in no code.** `service install`, `init` and `doctor` neither check nor offer it; the service stops at logout. Fix: doctor row and prompt (`loginctl show-user -p Linger`); document OD-098 (minimum distros, linger, importing the session environment).
- **R6 PAM.** `pam_faillock` default deny=3 (unverified) is below ecf's `MAX_TRIES` 5 (`stepup.py`), so ecf could lock the account: lower ecf's limit on Linux or read `faillock.conf`. Unprivileged faillock may fail to write its tally dir (unverified, Rocky). `getpass.getuser()` (`stepper.py`) trusts `USER`/`LOGNAME`: use `pwd.getpwuid(os.getuid())`.
- **R7 polkit probe before building.** Subject must be the CLI process (via `SO_PEERCRED` → pidfd or pid + start time); the service under linger has no session or agent. Policy defaults `allow_active=auth_self`, `allow_inactive=no`, `allow_any=no`. Non-root callers can't set `polkit.*` details; per-request text needs `$(key)` substitution (unverified). Removing the policy (sudo) at uninstall and destroy and updating it on upgrade are missing. Forbid `jeepney` in the client's import-linter contract (`pyproject.toml`).
- **R8 Ollama on Linux.** The official install script creates a system `ollama.service` on 11434 (unverified); its `/proc/<pid>/environ` is unreadable to the user, so the readiness check stays "unconfirmed" (OD-242). Install the official way, record it, document `systemctl disable ollama`. `StandardError=append:` is unquoted (`ollama_unit.py`).
- **R9 Power detection** (`schedule.py`): a USB-C charger reports type `USB`, not `Mains` (laptop reads as on battery); a wireless-mouse battery (`scope=Device`) makes a desktop look like a laptop. Add fixture tests.
- **R10 Paths.** `data_root` honours `XDG_DATA_HOME` (`paths.py`) but the unit passes only `ECF_HOME` (`service_unit.py`): CLI and service can use different folders. Fix code or docs.
- **R11 Crash loop under systemd** untested: `StartLimitBurst=5` races ecf's own breaker (5 crashes / 10 min; SPEC §11.1 says ecf's is authoritative). Add a kill loop to step 7.
- **R12 Lima defaults.** Lima mounts the Mac's home and forwards guest ports (incl. 11434), exposing ecf's data folder and possibly taking the Mac's Ollama port (breaks the merge gate). Use `mounts: []` and ignore all port forwards.
- **R13 Real-service rules.** Steps 2, 4, 5a, 6, 8, 9 are real-service tests (go-ahead, scratchpad code). Step 9: check Slack teardown (channels archived, app deleted); afterwards remove the VM credentials and delete the VMs (their disks hold the app password); use a new install name (not `shadow`) and keep the Mac shadow stopped (keywords second-install pause); run it on the systemd-creds headless backend plus polkit on the desktop.
- **R14 No desktop in Lima.** Without one the polkit dialog test can't pass. Decided: UTM.
- **R15 Docs.** CONTRIBUTING (Linux, VM how-to); `THIRD_PARTY_NOTICES` regenerated (`jeepney` becomes direct; SPEC §17 row); SPEC platforms line, §11 status row, §11.6 distros (KWallet, KeePassXC untested), the design-plan TPM2/host-key note; admin guide "locked secret store" section.
- **R16** Real-service tests run on arm64 only; x86_64 gets CI unit tests only; say so (done: OD-420).
- **R17** Triage the open minor findings (`grants.stepup_nonce_id` never written; destroy shows "(prod)" for an install without init) against SPEC §1.5 item 5 ("critical").

## Step 0 facts (seen 2026-10-04, then the VMs were deleted)

- Mac: Apple M5, 24 GB, macOS 27.0; Lima 2.2.0 (Homebrew), UTM 4.7.5 (`brew install --cask utm`; `utmctl` needs UTM running).
- Scratch Lima config per VM (not in the repo):
  ```yaml
  base:
  - template:_images/ubuntu-26.04   # debian-13, rocky-10
  vmType: vz
  cpus: 4
  memory: 6GiB
  disk: 30GiB
  mounts: []
  portForwards:
  - guestIP: "0.0.0.0"
    guestPortRange: [1, 65535]
    hostPortRange: [1, 65535]
    ignore: true
    proto: any
  ```
  `limactl start --tty=false --name=ecf-ubuntu <file>`. Two first-time starts in parallel race on generating `~/.lima/_config/user` (one fails); start the first VM alone.
- | VM | OS | kernel | systemd | PAM | polkit | Python |
  |---|---|---|---|---|---|---|
  | ecf-ubuntu | Ubuntu 26.04 LTS | 7.0.0-28 | 259 (259.5-0ubuntu3) | 1.7.0 | 127 | 3.14.3 |
  | ecf-debian | Debian 13 | 6.12.95 | 257 (257.13) | 1.7.0 | 126 | 3.13.5 |
  | ecf-rocky | Rocky Linux 10.2 | 6.12.0-211 | 257 | 1.6.1 | 125 | 3.12.13 |
- All three: `Linger=yes` by default (Lima), the user's password locked (set one for PAM tests), no TPM (`systemd-creds` uses the host key only), `pam_faillock` not in the default PAM stack (Rocky authselect profile `local`, no features), no `/Users` mounts, `gnome-keyring` not installed. Rocky SELinux: Permissive (set enforcing for its tests).
- Rocky 10.2 has an aarch64 GenericCloud image (Lima template `rocky-10`).
- Desktop: `ubuntu-26.04.1-desktop-arm64.iso` from cdimage.ubuntu.com/releases/26.04/release/, 3.9 GB, sha256 `c54d196489d3c867975fb3bbb72ca52ec2e137456e305481f81096304e4d2517`. UTM VM plan: Virtualize → Linux (QEMU), 6144 MB, 4 cores, 30 GB, no shared directory, name `ecf-desktop`; install with a throwaway password and login password on; then `openssh-server` and a scratch SSH key.
