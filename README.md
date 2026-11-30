# ubuntu-packer

Builds the **Ubuntu Server golden images** for the homelab — Proxmox templates that
every non-Talos Linux VM is cloned from.

The build runs **unattended, nightly, on `ubuntu1`**, so a freshly cloned VM is current
the moment it hits the wire, with the standard site config already in place. The schedule
is two systemd timers managed by `ansible-homelab` (`playbooks/scheduled_jobs.yml`,
`inventory/host_vars/ubuntu1.yml`): `job-packer-build-resolute.timer` at 10:00 and
`job-packer-build-noble.timer` at 12:00 America/Chicago, run as `matt`, sharing one lock
so the two never overlap.

| Release | Template | Build slots (VMID rotates) |
|---------|----------|----------------------------|
| Ubuntu 24.04 LTS (Noble Numbat) | `ubuntu-noble-template` | 9100 / 9101 |
| Ubuntu 26.04 LTS (Resolute Raccoon) | `ubuntu-resolute-template` | 9500 / 9501 |

## What is baked into the image

The dividing line between what this repo bakes in and what Ansible configures afterward:

> **Bake it into the image only if it must be true before Ansible can reach the host.**
> Everything else belongs in `ansible-homelab`.

So this repo owns: the `ansible` user and its authorized key, the `ConnleyHome-CA` trust
anchor, `qemu-guest-agent`, the disk layout, the NTP source, the NFS mounts, the base
package set, and the cloud-init/machine-id reset. Day-2 configuration, service setup and
drift correction are Ansible's, not this repo's.

Kubernetes nodes are **not** built here — Talos nodes come from Talos factory images and
the `talos-configs` repo.

## Usage

```sh
./build.sh                 # every release, sequentially
./build.sh noble           # just one
./build.sh noble resolute
```

Builds run sequentially by design: the autoinstall uses a fixed build-time IP
(`192.168.2.233`), so concurrent builds would collide on it. `build.sh` exits non-zero if
any release fails, and still attempts the rest.

Each release runs three steps (see [How a build is published](#how-a-build-is-published)):
`ensure_iso` pre-stages the installer ISO in the pool, `packer build` builds into a
disposable VMID, and `promote` publishes that onto the production VMID **only on success**.

### Prerequisites

1. **`sensitive.pkrvars.hcl`** — copy the example and fill it in. It is gitignored.

   ```sh
   cp sensitive.pkrvars.hcl.example sensitive.pkrvars.hcl
   ```

2. **The internal root CA** at `files/secure/homelabrootcert.crt` (also gitignored).

3. **Packer ≥ 1.10**, plus `packer init .` once to fetch the Proxmox plugin.

## Layout

```
build.sh                         orchestrates ensure_iso -> packer build -> promote
ubuntu.pkr.hcl                   one source + one build, parameterized by release
variables.pkr.hcl                variable declarations and documentation
common.pkrvars.hcl               settings shared by every release
releases/
  noble.pkrvars.hcl              per-release: ISO, filename, template name, build/prod VMIDs
  resolute.pkrvars.hcl
http/user-data.pkrtpl.hcl        the autoinstall, shared by every release
scripts/setup_ubuntu.sh          provision, harden, generalize, verify (runs in the guest)
scripts/pve-api.sh               Proxmox API helpers: ensure_iso + promote (run on ubuntu1)
files/                           configuration copied into the image
sensitive.pkrvars.hcl.example    the credential contract
docs/modernization-plan.md       rationale for the current structure
```

### Adding a release

Drop a new file in `releases/` (copy an existing one; set `iso_url`, `iso_filename`,
`template_name`, and a unique `build_vm_id`/`template_vm_id` pair), add its codename to the
default `RELEASES` in `build.sh`, and to the CI matrix. Nothing else should need to change.

There is deliberately **one** source block rather than one per release. Packer's
build-block source overrides can only set top-level attributes, and the ISO lives in the
nested `boot_iso` block, so a per-release ISO cannot be expressed that way. Parameterizing
a single source keeps duplication at zero.

## How a build is published

Clones select the template **by name** (`ubuntu-noble-template`), so `build.sh` never
builds directly onto the live template — publishing is a **rename**, not a clone.

Each release has **two disposable build slots** (`build_vm_id_a`/`build_vm_id_b`, e.g.
`9500`/`9501`). Per run, `build.sh` builds into whichever slot does **not** currently hold
the live template — so the build (with `-force`) can never land on it — under the
temporary name `<template_name>-building`. The live template keeps its name throughout.

On a **successful** build, `promote_by_name` (in `scripts/pve-api.sh`) publishes by rename
(blue/green):

1. rename the current `<template_name>` to `<template_name>-old`,
2. rename the fresh build to `<template_name>`,
3. delete the retired `-old`.

On a **failed** build, promote never runs, so the live template is untouched — the old
failure mode where `-force` on a fixed VMID destroyed the template up front is gone. The
two slots simply alternate across nightly builds.

**Fail-safety:** nothing valid is removed before the new template holds the name. The only
window is the sub-second between renames 1 and 2 (briefly no `<template_name>`); the only
deletion is the redundant old, *after* the new one is live. A mid-way failure leaves at
worst a harmless duplicate that the next run cleans up. Compared with a clone, this moves
no disk data, needs no `VM.Clone` permission, and has no minutes-long empty window.

**ISO caching.** `ensure_iso` stores each installer ISO in the pool under its stable
basename (`iso_filename`) via Proxmox's server-side `download-url`, and Packer boots it
with `iso_file`. So the 2.7 GB ISO is fetched **once** and reused every night; a
point-release bump changes `iso_filename`, misses the cache, and pulls the new one
automatically. (Previously Packer re-downloaded and re-uploaded it every run.)

### Dry-run the Proxmox side first

`ensure_iso` and `promote_by_name` make real Proxmox API calls, and they need a token with
more than build permissions — at least `Datastore.Allocate*` (ISO download) plus
`VM.Config.Options` (rename) and `VM.Allocate` (delete). No `VM.Clone` is needed. Before
trusting the nightly cron, dry-run once:

```sh
PVE_DRY_RUN=1 ./build.sh resolute
```

This prints every mutating API call instead of making it (and skips the packer build), so
you can confirm the slot choice and the rename/delete plan against current cluster state.
If your build token lacks the permissions, a real run fails at `ensure_iso` or the publish
step — and because publish is fail-safe, the live template is left intact.

## Credentials

No credential is committed, and the build user has none worth stealing:

- **`packer`** (build user) — password is regenerated per run (`uuidv4`), injected into
  the autoinstall over Packer's in-memory HTTP server, and the account is deleted in the
  SEAL section of `scripts/setup_ubuntu.sh`. Nothing is stored, and there is no committed
  hash to keep in sync.

  > The deletion lives in the provisioning script, not a `shutdown_command`, because
  > **the `proxmox-iso` builder does not support `shutdown_command`** — it powers the VM
  > off through the Proxmox API. `setup_ubuntu.sh` is the last code that runs inside the
  > guest, so it is the last opportunity. `packer validate` rejects the option outright,
  > which is one reason CI runs it.
- **`matt`** and **`ansible`** — key only, no password in the image. Public keys are in
  `common.pkrvars.hcl`; public keys are not secrets.

`matt`'s console password is deliberately **not** baked in. A password in an image cannot
be rotated without a rebuild-and-reclone, and this repo previously demonstrated the
failure mode by shipping the same hash for years. It belongs post-boot, in
`ansible-homelab`'s `configure_users` role, sourced from OpenBao.

> **Break-glass trade-off:** between a clone's first boot and its first Ansible run, no
> account can log in at the Proxmox console — only over SSH by key. Recovery on a clone
> with broken networking means a GRUB edit (`init=/bin/bash`). If you would rather trade
> that back, add a `passwd:` line for `matt` in `http/user-data.pkrtpl.hcl` with a hash
> from `openssl passwd -6`, and re-add a `matt_password_hash` sensitive variable.

The image ships with `PasswordAuthentication no` and `PermitRootLogin no`. Password auth
is enabled only for the duration of the build and reverted by `setup_ubuntu.sh` before
sealing — without reloading sshd, so the running session survives long enough to shut the
VM down cleanly.

> **History:** before 2026-07, the `packer` and `matt` password hashes were committed to
> this public repo, and the build user was never actually deleted — its `userdel` lived in
> a `vm_shutdown_command_text` variable that nothing referenced, and the builder would not
> have supported it anyway. Both are fixed, but any hash visible in git history before
> that date should be treated as public forever.

## Debugging a failed build

**Start with the nightly run's log.** Every line of each nightly run is in Loki
(homelab-gitops ADR-0045), one stream per release. In Grafana Explore, datasource
`loki-standalone`:

```logql
{instance="ubuntu1", task="packer-build", variant="noble"}
{task="packer-build"} |= "event=end" | logfmt | status="fail"
```

On `ubuntu1` itself: `journalctl -t job-packer-build@noble`. Each run opens with
`event=start` and closes with `event=end … status= exit= duration_s=`.

**Boot phase** (the VM never reaches the installer). The log shows `Typing the boot
command`, then nothing until `Timeout waiting for SSH` 90 minutes later. The VM is
destroyed by then, so read its metrics instead: `pve_disk_read_bytes_total`,
`pve_memory_usage_bytes` and `pve_network_transmit_bytes_total` for `id="qemu/<vmid>"`
in Mimir. A healthy build reads gigabytes and uses ~1.9 GB of RAM within two minutes.
On 2026-11-29 Noble (9101) stayed flat at 17 MB read, ~70 MB RAM, zero bytes sent and one
vCPU pegged: stuck at the GRUB prompt or early kernel, most likely a dropped keystroke
in `vm_boot_command`. To watch one live, run with `PACKER_ON_ERROR=ask` and open the
Proxmox console.

Because the build user's password is a per-run `uuidv4` that is never stored, a failed
build cannot normally be logged into. How you diagnose one depends on **which phase**
failed — and the two phases need different tools.

**Provisioning phase** (after first boot, while `setup_ubuntu.sh` runs). The installed
system and the `packer` user exist, so SSH works — once you authorize a key and stop
Packer from tearing the VM down:

```sh
PACKER_ON_ERROR=ask ./build.sh resolute -- \
  -var "debug_authorized_key=$(cat ~/.ssh/id_ed25519.pub)"
```

Everything after `--` is forwarded to `packer build`; `PACKER_ON_ERROR` is read by
Packer directly.

On failure, `PACKER_ON_ERROR=ask` leaves the VM running (choose to keep it at the
prompt). `debug_authorized_key` authorizes your key on the **build user only**, so:

```sh
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519 packer@192.168.2.233
```

`debug_authorized_key` is empty in every normal build, so nothing is baked in; and even
when set, the key dies with the build user at seal time, so it never reaches a clone. Do
**not** commit it to `common.pkrvars.hcl` — pass it with `-var` for the debug run only.

**Installer phase** (subiquity, before first boot — e.g. an out-of-space during install).
There is **no installed system to SSH into**, and the installer's own sshd is stopped by
`early-commands`, so `debug_authorized_key` cannot help here. Instead:

- Run with `PACKER_ON_ERROR=ask` so the VM is not destroyed.
- Open the VM's **console in Proxmox**. A failed subiquity run offers a shell; from it,
  `df -h` shows a full `/target`, and `/var/log/installer/` (`subiquity-server-debug.log`,
  `curtin-install.log`) has the detail.
- The usual culprit is a too-small `vm_disk_size` — see the note on that variable.

## Ubuntu 26.04 notes

Two changes in Resolute affect this build; both are handled in shared code:

- **`sudo-rs` replaces `sudo`.** It does not support `-E`/`--preserve-env`
  ([sudo-rs#1299](https://github.com/trifectatechfoundation/sudo-rs/issues/1299), open),
  so the provisioner uses `sudo env {{.Vars}}` rather than `sudo -E`. Correct on every
  release.
- **uutils replaces GNU coreutils** at roughly 88% test-suite parity. Only basic
  invocations are used, and `set -euo pipefail` turns any surprise into a failed build.

Verified unchanged: the `/casper/vmlinuz` + `/casper/initrd` boot paths, the `autoinstall`
kernel argument, and the subiquity `version: 1` schema. Post-quantum SSH defaults are a
non-issue for Packer's Go SSH client.

## CI

`.github/workflows/validate.yml` runs `packer fmt -check`, `packer validate` for each
release, and `shellcheck`. It exists because of a specific past failure: a variable that
was set but referenced by nothing, which silently left the build user in every clone.

## Open items

- **`sensitive.pkrvars.hcl` on `ubuntu1` still has `check_mk_*` keys.** Checkmk agent
  install and first-boot registration were removed from the build (Checkmk itself is
  being retired — see `homelab-gitops` Phase 9 of `observability-migration.md`), but that
  file is gitignored and lives only on `ubuntu1`; `git pull` there does not touch it. The
  four `check_mk_*` lines are now unrecognized by `variables.pkr.hcl` and must be deleted
  from `/home/matt/code/ubuntu-packer/sensitive.pkrvars.hcl` by hand before the next
  nightly run, or `packer validate` fails on an undeclared variable.
- **Nothing reconciles the checkout at `/home/matt/code/ubuntu-packer` on `ubuntu1`.**
  Merging here does not deploy; the nightly timers run whatever that working copy
  happens to contain. It ran two days of builds against a Jul 23 copy after
  `800fb77` added the Uptime Kuma heartbeat, so both Packer monitors read DOWN in
  Kuma while Cronitor read passing, and on 2026-11-30 it was still at `3c46598`,
  without `227def5` (multipath dropped, 2026-09-10). Moving the schedule to timers
  did not change this: **`git pull` on ubuntu1 is part of shipping any change here**.
  Verify with `git -C /home/matt/code/ubuntu-packer log --oneline -1` against this
  repo's HEAD.
- **Consider key-based auth for the build user**, removing password auth from the
  installer entirely.
- **Stale branches.** This repo now works trunk-based on `main`. `develop` is 25 commits
  behind and unused, and `feature/ansible-setup` is fully merged; both can be deleted
  locally and on the remote.
