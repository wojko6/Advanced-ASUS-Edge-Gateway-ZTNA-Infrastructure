# Operations and recovery

> **Separate Fedora observability checkpoint — 2026-11-09:** [VictoriaMetrics v1.156.0 evidence](../evidence/2026-11-09/fedora-victoriametrics-v1.156.0-live-upgrade.md) · [Fedora maintenance policy](operations/fedora-homelab-automatic-updates.md) · [worklog](worklog/2026-11-09.md). Operator-reported 7/7 successful scrapes, not Blackbox `probe_success` or off-host restore. No ASUS router production change.

## Current reference-state status

The reference deployment completed its SSD migration and controlled reboot validation on 2026-09-11. The unchanged-state observation was deliberately closed on 2026-09-22 after continuous 24/7 operation from 2026-09-11 through 2026-09-22; the project does not claim the originally planned full 14-day window through 2026-09-25.

Routine router changes may now proceed only as deliberate maintenance with backup, rollback planning, repository/CI validation and post-change live verification. Read-only inspection remains preferred when it can answer the question without changing the reference state.

## Issue #235 operational status — 2026-12-08

DUFS #4 and SSD #245 have merged source and remain undeployed. The operator accepted the residual ownership risk for the full `services-start` hook and DNS Guard v3.2 with #351, and deferred both ownership repairs. There is no approved maintenance window or verified persistent execution barrier. Keep Issue #235 open and `DEPLOYMENT_GATE=HOLD`. [Decision, compensating measures and separate deployment gates](operations/issue235-closeout-2026-12-08.md).

## Unbound 1.26.2 and DNS Guard checkpoint — 2026-10-24

**Current production:** the operator-authorized R2 upgrade installed all five ARMv7 Unbound `1.26.2-1` packages on the ASUS. The preserved custom Entware Manager `S61unbound` was restored and verified; direct Unbound DNSSEC validated signed answers (`AD=1`) and deliberately invalid answers (`SERVFAIL`) over **UDP and TCP**, and router dnsmasq/Pi-hole DNS paths passed bounded checks. **An actual later router reboot** retained all five packages, the listeners and the same DNSSEC/client-path results. This does not prove power-loss cold-boot reliability, continuous client DNS through the upgrade, an extended soak or full disaster recovery.

**Incident retained:** the first maintenance attempt caused Unbound to exit when its unprivileged chroot could not create the RFC5011 trust-anchor temporary file. Merely restoring the previous 1.26.1 packages did not recover the daemon; a dedicated service-owned `dnssec-auto` directory fixed the write-boundary problem. The later R2 upgrade succeeded independently. [Production acceptance and rollback boundaries](operations/unbound-1.26.2-production-deployment-2026-10-24.md) · [incident and recovery](case-studies/unbound-dnssec-autotrust-opkg-incident-2026-10-24.md).

**Open security hardening, not an outstanding package upgrade:** after the successful reboot the active `root.key` was owned by UID/GID 65534 under a private `0700` directory but had mode **0666**, not the desired `0600`. Fedora-only real ARMv7 tests confirmed child-scoped `umask 077` produces `0600`, but also a newly created Unbound PID file of `root:root 0600`, requiring separate manager compatibility assessment. [#298 — RFC5011 anchor permissions](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/298) and [#299 — PID/Manager compatibility](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/299) remain **OPEN / DEPLOYMENT HOLD**. No production `umask`, `chmod`, `chown` or service-launch modification is authorized.

**DNS Guard v3.2 was unchanged at this October 24 checkpoint.** During the first, unplanned resolver outage, read-only log analysis found genuine **router-system** WAN bootstrap selection at **10:25:02** and return to Pi-hole at **11:08:01**. This was not a controlled outage test and does **not** establish LAN/Tailscale client DNS continuity: both Pi-hole and firmware dnsmasq still depend on the same Unbound. Monitoring showed **83/121 failed direct router-DNS Blackbox samples**, while tested IP/HTTPS probes stayed healthy. Grafana recorded **14 notifier errors** associated with DNS/timeout/retries, and its FIRING email arrived around **30m33s** after the alert-observation timestamp stated in that email; the exact per-channel cause remains unproven.

**DNS Guard residuals:** a scoped same-day log analysis counted **565 `dig is installed but not runnable; skipping active TCP DNS query probe`** warnings. Direct `dig -v` worked outside the affected Cron context. On November 2, deployed [PR #351](worklog/2026-11-02.md#3-fix-pr-351-and-controlled-deployment) corrected the scoped Entware loader issue and passed a bounded TCP probe check. Extended automatic probe and failover acceptance remain open. Fedora-only #287 reproduced a timer-child `sleep` survivor and researched cancellation alternatives; an unrelated PID-reuse kill was **not demonstrated**. The root-Cron target and startup-file trust concerns remain separately **#235 HOLD**. Independent monitor DNS, full notification-delivery matrix, full controlled local/bootstrap failure injection and automatic client failover have **not** been deployed or proved. [DNS Guard incident and delayed alerts](case-studies/dns-guard-grafana-alert-delivery-dns-failure-2026-10-24.md) · [v3.2 validation and waivers](dns-guard-v3.2-recovery-audit-live-validation.md) · [#287](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/287).

**Safety:** historical test commands that stop resolvers, manipulate `iptables`, invoke manual break-glass or restart WAN are **not** ordinary maintenance instructions. Run such tests only with separately approved supervised recovery and rollback. This update changes documentation only.

<details><summary>Historical 2026-10-23 Fedora-only release-readiness plan (superseded by R2)</summary>

## Unbound 1.26.2 pending maintenance — Fedora-only readiness (2026-10-23)

The current live ASUS resolver remains Unbound `1.26.1-1` (five packages). Verified `1.26.2-1` ARMv7 IPKs, original `1.26.1-1` rollback IPKs and the Manager start-script restore source are staged **only on Fedora**. An isolated rootless QEMU/`opkg` lab reproduced successful real-package installation, upgrade and downgrade as **file/db transactions** with stubbed external dependencies; no router/runtime acceptance or independent direct DNS recursion is claimed.

**Hard precondition:** Package operations replace the non-conffile `/opt/etc/init.d/S61unbound` on both upgrade and rollback. Restore and verify the Manager script **before** restarting Unbound. Its `rc.func` start path invokes a dnsmasq restart; do not use a blind service `restart` as an atomic maintenance operation. The active trust anchor is separate from the legacy package root key. DNS Guard Cron registration and live service listeners were observed, but watchdog last execution and uninterrupted DNS during a resolver stop remain **unproven**. A separately approved maintenance window must explicitly accept possible DNS interruption and include tested off-router rollback materials.

**Router staging:** NOT PERFORMED. **Installation:** NOT PERFORMED. **`DEPLOYMENT_GATE=HOLD`.** Full [readiness evidence, limitations and maintenance sequencing](operations/unbound-1.26.2-armv7-release-readiness-2026-10-23.md).

</details>

## SSD root mode after boot — Issue #235 HOLD (2026-10-16)

A read-only ASUS observation on 2026-10-15 found both physical ext4 mount roots (`ROUTER_DATA` and `ENTWARE`) root-owned and mode `0777` again after mount/reboot; this does **not** invalidate the prior one-time, bounded 2026-10-14 Stage 1 acceptance of the `ROUTER_DATA` `0755` change. It **does** show mount-root mode persistence was not achieved. Installed GNUton firmware source includes `chmod(mountpoint, 0777)` before `post-mount`. Private RouterCloud state-directory `0700` remained a separately observed condition.

Do **not** apply a blanket/recursive `chmod`, copy the research SSD Trust Helper v1 into `post-mount`, use a generic installer to overwrite existing JFFS hooks, or treat a QEMU/HOLD snapshot as permission-change authorization. The source of the [PR #245 mount-mode helper](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/245) was merged on December 8 and remains uninstalled. The [Native SSD Trust Helper v1 branch](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/tree/security/issue235-native-ssd-trust-v1-lab-20261016) is a separate research candidate. The native v1 helper has **no mutation path** and cannot return GO (`RC=0`). A future live maintenance change requires reviewed private media/UUID binding, mount and writer compatibility, preservation of **swap-before-AMTM** startup ordering, verified off-router rollback and **explicit separate approvals** for JFFS staging, hook activation, permission mutation and reboot. Production `DEPLOYMENT_GATE=HOLD`. See [Issue #235](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/235), [2026-10-16 worklog](worklog/2026-10-16.md) and the [2026-10-16 audit](audits/2026-10-16-repository-documentation-review.md).

## Historical DNS Guard privileged Cron target ownership — 2026-10-18

An explicitly approved **read-only** V2.8 audit on the ASUS matched the exact two project-owned root-Cron jobs. The `AsusEdgeDNSGuard` executable target is owner-writable and has **nonroot UID and GID**, while the `AsusEdgeWebUIStatus` target was root:root. The production DNS Guard content SHA-256 matched reviewed v3.2 source at PR #197 merge commit `01d6a7e00530ee8e9212820456047e2dee71a0a9` (`ecd44c59532073d33290b8eb500144e12ecfb4537542bc58a4c75be8753ab0db`). Content match is **not** ownership trust or a provenance attestation.

The generic `scripts/install.sh` uses root-run `cp` followed by `chmod` without an explicit owner/group normalization for an existing destination. This may retain previous nonroot ownership but is **not a proven installation history**. V0.1 (22/22), V0.2 (26/26) and V0.3 (9/9) Fedora-only synthetic tests evaluated independent backups, atomic file replacement, open readers and rollback; an independent disposable-container DAC test was 4/4 PASS. None authorizes or verifies an ASUS owner repair, JFFS2 power-loss recovery or safe concurrent root-Cron execution.

**Operational prohibition:** do not run the general installer, `chown`/`chmod` the live DNS Guard, delete/reschedule its Cron job, rewrite its parent directories, or deploy the test scripts as a quick fix. Preserve independent off-router verified recovery material and require separate operator approval, a trusted-parent/writer preflight, a secure owner/mode-preserving rollback and evaluated JFFS2 failure recovery. The [December ownership decision](operations/issue235-closeout-2026-12-08.md#privileged-script-ownership-decision) covers this issue separately from the SSD mode repair.

[Full dated evidence and limitations](worklog/2026-10-18.md). `PRIVILEGED_EXECUTION_TRUST_GATE=HOLD`; `DEPLOYMENT_GATE=HOLD`.

## Change workflow

Use this workflow for a planned maintenance window outside an active unchanged-state observation:

1. Back up JFFS and relevant Entware configuration.
2. Edit the repository copy, not the live file first.
3. Run static/mock tests.
4. Keep a LAN recovery session open.
5. Install without `--apply`, inspect deployed files, and review the quarantined legacy hooks.
6. Keep `EDGE_RUN_LEGACY_HOOKS="0"` unless each previous hook is proven compatible.
7. Apply the firewall and run health checks.
8. Run the remote security matrix and inspect counters/logs.
9. Commit sanitized evidence and the configuration change.

## Backup

```sh
./scripts/backup.sh /opt/backups/asus-edge
BACKUP=/opt/backups/asus-edge/asus-edge-YYYYMMDD-HHMMSS.tar.gz
(cd "$(dirname "$BACKUP")" && sha256sum -c "$(basename "$BACKUP").sha256")
```

Replace the placeholder with the actual path printed by `backup.sh`. The sidecar records the archive basename, so run `sha256sum -c` from the archive's directory; the same rule applies after copying both files to independent storage. The backup is created with a restrictive umask and the resulting archive plus sidecar checksum are set to mode `0600`. The archive contains an internal `SHA256SUMS` manifest covering every backed-up payload file. This provides corruption/integrity checking for the backup contents, but neither the internal manifest nor the sidecar checksum authenticates a backup obtained from an untrusted source. The script intentionally excludes Tailscale state and authentication material.

Move backups off the router-attached SSD and keep an independent copy on another trusted system. Other included configs can still contain internal data; encrypt backups at rest outside this repository.

Do not treat the router-attached SSD as the only backup merely because it is now the persistent Entware/data device. A failure, filesystem corruption, operator error, or compromise affecting the router can affect locally attached storage at the same time.

The project backup is deliberately **not** a complete router image. NVRAM, addon ownership, Entware/package reconstruction, storage layout and intentionally excluded authentication state are tracked in the [router disaster-recovery baseline](router-disaster-recovery.md). Keep the private native ASUS/Merlin settings export and at least one verified project archive off-router before a material experiment.

After the 2026-09-28 Pi-hole adoption, the project archive also does **not** yet
represent a complete Pi-hole rebuild. Treat Pi-hole/FTL package/service state,
the dedicated LAN alias/startup integration and filtering-policy reconstruction
as a documented DR follow-up. The live query-history database is private
operational data and is not required to recover gateway DNS service.

For a sanitized, read-only reconstruction inventory during a planned DR review:

```sh
./scripts/collect-dr-manifest.sh /tmp/asus-edge-dr-manifest
```

Review the generated files before copying any of them into public evidence.

## Restore

Restore is dry-run by default:

```sh
./scripts/restore.sh BACKUP.tar.gz --dry-run
./scripts/restore.sh BACKUP.tar.gz --apply
```

For a non-destructive clean-room acceptance test on a workstation, use an existing disposable directory as an alternate root:

```sh
mkdir -p /tmp/asus-edge-dr-cleanroom
EDGE_RESTORE_ROOT=/tmp/asus-edge-dr-cleanroom \
  ./scripts/restore.sh BACKUP.tar.gz --apply
```

Do not set `EDGE_RESTORE_ROOT` during an actual router restore. The default live behavior remains `/jffs` and `/opt`.

The current `post-mount` hook is backed up only as a review reference. It is not automatically restored because AMTM can own/regenerate part of that file. `restore.sh` also refuses to auto-apply `jffs/scripts/post-mount` from older archives; merge the validated swap-order logic manually after rebuilding the AMTM baseline.

The restore rejects links, special files, unsafe paths, duplicate archive
entries and multiple top-level roots. It requires every payload file to appear
exactly once in the internal SHA-256 manifest before copying anything to the
router. Hashes detect corruption; they do not authenticate an untrusted backup.
Only regular files and directories with simple path names (letters, digits,
underscore, dot, dollar sign, hyphen and slash) are accepted. Before `--apply`
changes live paths, it snapshots every path covered by the archive into a
private temporary workspace and records which paths were previously absent.
If the snapshot fails, copying does not start. If copying fails, the script
returns non-zero and attempts to remove newly created paths and restore the
pre-restore state. A successful rollback is reported; a rollback error is
reported separately and may leave a partial restore requiring manual recovery.
This is a failure-recovery mechanism, not an atomic filesystem transaction.
Keep local access and review the live paths and service state after any error.

`--dry-run` validates the archive structure, accepted entry types, manifest coverage and file hashes without copying payload files into `/jffs` or `/opt`. Use it before every planned restore. `--apply` then copies only the `jffs` and `opt` trees present in the verified archive. It does not delete unrelated files that are absent from the backup, does not restore Tailscale state, and does not automatically restart services or reboot the router. Review the restored files before choosing the required recovery action.

The installer snapshots the configuration, all three managed hooks (`firewall-start`,
`services-start`, and `wan-event`), managed binaries and preserved legacy hooks
before changing live files. A failed copy or failed `--apply` restores that entire
set, including removing files that did not exist before a first install. After a
failed firewall apply it restarts the firmware firewall only if file rollback
succeeds. Recovery errors retain the current snapshot and require local
intervention.

Installer rollback snapshots are bounded on JFFS. After a complete new snapshot
has been created, but before any live file is changed, the installer retains the
newest three managed snapshots by default and removes older managed snapshots.
Both the historical `install-YYYYMMDD-HHMMSS` format and the current
`install-YYYYMMDD-HHMMSS-N` format are recognized, so existing deployments are
cleaned up on the next controlled install. Set the environment variable
`EDGE_INSTALL_BACKUP_KEEP=N` to another positive integer for a planned
installation. The current snapshot is never selected for pruning. A retention
failure aborts before live changes. Snapshot directories use a timestamp plus an atomically allocated numeric suffix; the installer tries up to 100 suffixes before aborting, and no live file is changed unless a unique snapshot directory has been created. Do not run concurrent installations.

## Fedora clean-room Disaster Recovery

The repository also contains the host-side Fedora restore finalization helper used during clean-room recovery validation:

```sh
sudo sh ./scripts/fedora-dr-restore.sh /mnt/sysroot --dry-run
sudo sh ./scripts/fedora-dr-restore.sh /mnt/sysroot --apply
```

Run it from Fedora Live/rescue after the restored Fedora root, `/boot`, and `/boot/efi` filesystems are mounted below the target root. The helper refuses `/`, refuses a target backed by the same filesystem source as the running root, and requires the target root, `/boot`, and `/boot/efi` to be exact mountpoints rather than ordinary directories. **Do not point it at the running host.**

The helper is dry-run by default. Before changing anything it:

1. identifies the filesystem currently mounted as the target `/boot`;
2. obtains its current filesystem UUID;
3. checks the target `/etc/fstab` `/boot` entry;
4. checks the Fedora GRUB configuration locations for a stale old `/boot` UUID;
5. reports the SELinux relabel that will be performed.

With `--apply`, it creates an atomically unique private rollback directory under `/var/tmp`, updates the target `/boot` UUID references, and runs the restored system's `restorecon -RF /boot` through `chroot`. If the finalization step fails, it restores the backed-up configuration files. SELinux relabel changes are policy-derived and are not reverse-applied by the rollback path.

This helper is deliberately a **finalization helper**, not the complete restore engine. Partition creation, filesystem creation, Btrfs receive/snapshot work, restoring root/home/boot/EFI payloads, adapting non-`/boot` filesystem identities, regenerating kernel/initramfs/GRUB state where required, and creating/verifying the firmware boot entry remain explicit recovery steps until they receive equivalent automation and regression coverage.

This procedure was validated in the 2026-09-18 clean-room VMware restore. The validation found that the restored target could have a different `/boot` filesystem identity and that the restored `/boot` tree initially carried `unlabeled_t` SELinux labels. The helper turns those observed recovery steps into an explicit, repeatable procedure. The detailed sanitized validation record is [FEDORA-DR-RESTORE-VALIDATION-2026-09-18.md](FEDORA-DR-RESTORE-VALIDATION-2026-09-18.md).

## Router post-restore acceptance

After any actual router restore, do not treat file copy success as service recovery. Validate, in order:

- intended storage mounts and `/opt`;
- required swap in `/proc/swaps`;
- Tailscale daemon/runtime version and intentional `netfilter-mode=off`;
- Unbound runtime ownership, configuration, loopback:53535 listener and direct DNSSEC resolution;
- Pi-hole dedicated LAN alias and FTL service state;
- main-LAN DHCP advertises only Pi-hole, with ordinary resolution, synthetic blocking, DNSSEC-negative and active-lease reverse-DNS checks;
- Pi-hole-to-Unbound forwarding plus the separate dnsmasq-to-Unbound interception/local path;
- project firewall chain ownership/default-deny behavior;
- final `/jffs/addons/asus-edge/bin/healthcheck.sh`.

The detailed recovery contract, including the reference Unbound runtime-directory ownership reconstruction, is maintained in [router-disaster-recovery.md](router-disaster-recovery.md).

## Emergency rollback

From a LAN/serial recovery session:

```sh
./scripts/uninstall.sh
service restart_firewall
```

`uninstall.sh` first asks DNS Guard to restore a validated independent WAN bootstrap resolver and only then removes the DNS Guard watchdog. If bootstrap restoration fails, if the watchdog cannot be verified as removed, or if the watchdog exists while the Guard binary is unavailable, uninstall aborts before project firewall cleanup. After that DNS preflight it removes the project-owned IPv4 and IPv6 runtime chains/jumps and restores a preserved pre-project hook only when the current hook is marked as ASUS Edge managed. It intentionally leaves the project configuration and backups in place for review. It does **not** itself restart the firmware firewall, stop Pi-hole/Tailscale/Unbound/syslog-ng, remove packages, erase Tailscale state, or delete unrelated router configuration. Treat `service restart_firewall` as a separate recovery action and verify the resulting state locally.

If hook restoration or managed-hook removal fails, `uninstall.sh` returns non-zero and reports an incomplete uninstall. Do not continue with a remote-only recovery assumption; inspect `/jffs/scripts` through local access before deciding whether to restart the firewall.

If hooks cannot run, rename the managed hook files under `/jffs/scripts/`, restore the corresponding installer backup, and restart the router. The installer prints its timestamped backup path.

An emergency rollback during any declared unchanged-state observation interrupts that observation. Record why it was necessary and establish a new known-good baseline before starting a new observation period.

## SFTP administrative file transfer

The reference router was live-validated on 2026-09-29 with the Entware
`openssh-sftp-server` package. The current GNUton/Dropbear build has SFTP
subsystem support enabled and delegates that subsystem to:

```text
/opt/libexec/sftp-server
```

On the reference Entware installation this path is supplied as a symlink to the
packaged SFTP server binary. No second SSH daemon or additional listening port
is required; SFTP runs through the existing Dropbear SSH service and therefore
inherits the same SSH port, authentication and management-source restrictions.

Install or verify the package during a planned maintenance action:

```sh
opkg update
opkg list | grep '^openssh-sftp-server '
opkg install openssh-sftp-server
ls -l /opt/libexec/sftp-server
```

Validate from a trusted workstation through the existing SSH management path:

```sh
sftp -P SSH_PORT admin@ROUTER_LAN_IP
```

A successful reference test reached the SFTP prompt and reported the remote
working directory. This allows current OpenSSH clients to use normal `scp`
syntax with the default SFTP transport. The `scp -O` option forces the legacy
SCP protocol and should be treated as a compatibility fallback, not the
preferred steady-state transfer method.

Installing `openssh-sftp-server` does not by itself broaden network exposure,
but it adds a file-transfer subsystem to every SSH session that passes the
existing SSH access controls. Keep the current SSH source restrictions and
authentication policy in place and do not expose a separate SSH/SFTP listener
for this feature.

## Updates

### Fedora off-router monitoring updates (2026-10-18)

The Fedora observability host now has a **check-only** `homelab-update-check.timer` and a **manually accepted** Grafana 13.2.4 single-package pilot (backup and bounded postflight verified). **No unattended installer** is deployed. Existing RouterCloud backup wrappers have `flock` hints, but their runtime lock lifetime and production cooperation with a root-owned update agent are unproven. Do not enable a generic DNF timer or touch the backup scripts before the separate RouterCloud integration review. [Canonical Fedora controlled-update runbook](operations/fedora-homelab-automatic-updates.md) · [2026-10-18 worklog](worklog/2026-10-18.md) · [sanitized evidence](../evidence/2026-10-18/fedora-update-operator-validation.md).

This off-router work is separate from ASUS Entware/firmware updates and from the explicitly disabled Tailscale automatic update application described below.

**Later Fedora monitoring checkpoint (2026-10-27):** [merged PR #324](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/324) documents operator-validated Grafana **13.3.0** and Loki **3.7.9** in a bounded DNS-query follow-up ([evidence](../evidence/2026-10-27/fedora-grafana-1330-loki-series-cap.md)). The earlier 13.2.4 statement is the **historical October 18 pilot**. VictoriaMetrics **1.155.0** and manual HCC source/history work are recorded in the [published October 27 worklog](worklog/2026-10-27.md) via [merged PR #325](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/325); the superseded partial [Draft PR #317](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/317) should not be merged separately. Unattended installation remains **HOLD**.


### Reference Tailscale runtime — dated evidence, not package-feed metadata

**2026-10-21 accepted router checkpoint:** the ASUS reference runtime moved from the earlier 1.103.375 unstable/dev build to operator-compiled stable **1.104.2 ARMv7**. Bounded version, service restart, exit-node/DNS prerequisites and project healthcheck checks passed; this does **not** prove a subsequent reboot. [Dated live validation](../evidence/2026-10-21/tailscale-1.104.2-armv7-live-validation.md).

**2026-10-28 operator-reported Tailscale maintenance (published worklog):** stable **1.104.4 ARMv7** on the ASUS, Fedora 1.104.4 and a separately signed Android development build are documented in the [October 28 worklog](worklog/2026-10-28.md) ([merged PR #326](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/326)). The record distinguishes source-pinned staging/rollback, native runtime postflight and Android Pi-hole/IPv4 exit-node tests from **untested cold boot, long soak, full rollback and IPv6**. The October 21 1.104.2 evidence below remains a valid historical deployment baseline, not the latest operator-reported installed version.

Historical **2026-10-06** baseline: 1.103.375 unstable/dev came from the official ARM tarball after checksum and rollback preparation; 1.102.3 was an even older baseline. These are **not** current-version claims.

Until the Entware feed catches up or the repository gains a separately
validated official-tarball transaction mode:

- keep `AutoUpdate.Apply=false`;
- do not use an Entware package transaction that would implicitly replace the
  newer live runtime with an older candidate;
- retain known-good binaries before any future manual runtime replacement;
- verify archive/binary integrity, daemon restart, route/exit-node advertisement,
  project health and reboot persistence after a material Tailscale change.

See
[Tailscale 1.103.375 router runtime upgrade](../evidence/2026-10-06/tailscale-1.103.375-router-upgrade-validation.md).

Never place `opkg update` or package upgrades in a boot hook. Use a planned maintenance window:

```sh
./scripts/backup.sh /opt/backups/asus-edge
./scripts/update-tailscale.sh
```

`update-tailscale.sh` is deliberately coupled to the managed recovery path. Before it touches Entware package metadata, it requires both `/jffs/addons/asus-edge/bin/services-start` and `/jffs/addons/asus-edge/bin/healthcheck.sh` to exist and be executable. A failed `opkg update`, failed upgradable-package query, failed Tailscale package upgrade, failed post-update service recovery, or failed final health check returns non-zero. If no Tailscale update is advertised, the script exits without changing the package. Treat any non-zero result after `opkg upgrade tailscale` as a maintenance incident: keep local/LAN recovery access, inspect the managed service logs and health output, and do not assume that the package transaction itself was rolled back.

On the current reference router, this helper is also a **downgrade guard**:
Entware package metadata can lag behind the live manually deployed runtime.
The helper must therefore refuse an older package candidate rather than treating
the package database as authoritative for the active binary version.

Entware may not retain a previous package version. Download/retain the known-good package before an upgrade if a package-level rollback is required. The maintenance helper does not implement package rollback; its recovery contract is to restore the managed runtime path where possible and fail visibly when that cannot be verified.

## Resolver ownership

### Router system resolver policy

**Current validated router-system resolver baseline: DNS Guard v3.2 with the November 2 PR #351 fix.** The deployed [Cron/Entware TCP probe correction](worklog/2026-11-02.md#3-fix-pr-351-and-controlled-deployment) has bounded postflight evidence. The recovery hardening was merged in [PR #197](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/197) on 2026-10-08 after the earlier [PR #193](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/193) development and [Issue #192](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/192) closeout. The 2026-10-08 bounded manual sticky break-glass ON/OFF test, supervised WAN dispatch and physical power-cycle (with mounted Entware) passed; the existing router's 2026-10-09 reboot also recovered its Pi-hole-aware services. This is **not** a blank-device Disaster Recovery pass and does not cover simultaneous bootstrap/local DNS faults or failed Entware mounts. v3.1 is the *historical* 2026-10-06 milestone, **not** the current deployed reference. See the [accepted v3.2 production evidence](dns-guard-v3.2-recovery-audit-live-validation.md), [startup dependency diagram](architecture/boot-service-dependency-flow.md) and [#129](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/129).

The router system resolver remains separate from the client-facing DNS listeners.

The reference policy is:

```text
cold boot / unhealthy local DNS / sticky break-glass
    -> current WAN bootstrap DNS

healthy steady state
    -> Pi-hole dedicated LAN alias
    -> Unbound 127.0.0.1:53535
```

Do not restore the historical hard-coded `nameserver 127.0.0.1` WAN-event
behavior. That design contributed to the validated NTP/DNS/Unbound cold-boot
dependency cycle. Resolver state changes should go through
`/jffs/addons/asus-edge/bin/dns-guard`.

The watchdog is recreated by `services-start` and runs `dns-guard auto`
once per minute. Sticky break-glass must be cleared explicitly before automatic
Pi-hole promotion can resume. In the current v3.2 design, fail-open remains immediate
while automatic failback requires the configured consecutive-success threshold
(default: three). The runtime streak and coarse transition state are kept under
`/tmp`, so reboot resets the counter without adding minute-by-minute JFFS writes.
Use `dns-guard metrics` for the privacy-safe mode/break-glass/transition view.


The current reference design has **two local resolver front ends with one
validating upstream**:

- DHCP-managed main-LAN clients -> Pi-hole FTL -> Unbound:53535;
- firmware dnsmasq -> Unbound:53535 for DHCP/local naming support and the
  existing classic-DNS interception/Tailscale-local listener paths.

Main-LAN DHCP must advertise only the dedicated Pi-hole resolver. Pi-hole DHCP
remains disabled.

Do not collapse these roles during maintenance merely because both front ends
use the same Unbound upstream. Before changing `dnsmasq.postconf`, Pi-hole
listener addressing or DHCP option 6, review
[dns-enforcement-flow.md](architecture/dns-enforcement-flow.md) and the
[Pi-hole case study](pi-hole-on-router-case-study.md). A healthy Unbound process
does not prove that either front-end path is wired correctly.

For amtm Unbound Manager, treat `/opt/var/lib/unbound/unbound.conf` as the generated runtime configuration. Do not replace it with the standard Entware example. Back up and review both the manager hook and runtime configuration before changes.

With amtm, `post-mount` sources `mount-entware.mod`, which already runs `rc.unslung`. Keep `EDGE_RUN_RC_UNSLUNG="0"` so the project does not launch a parallel Entware startup. The project waits for NTP readiness and a configurable quiet interval after amtm startup activity and preserves a stable Unbound or syslog-ng process. If amtm does not leave Unbound running, recovery validates the generated configuration and starts `/opt/sbin/unbound` directly. Validation and launch receive a command-scoped `LD_LIBRARY_PATH=/opt/lib:/opt/usr/lib`; this prevents the early-boot loader from pairing Entware's `libunbound` with the older firmware libc, without changing the global environment that `rc.unslung` manages. Recovery intentionally bypasses `S61unbound` because that wrapper restarts dnsmasq after every launch attempt, including a failed one, which can feed the boot-time socket race. Before direct recovery it removes the Unbound PID file only when no Unbound process exists. Required-service failures are returned as a non-zero `services-start` status instead of being masked. Set `EDGE_RUN_RC_UNSLUNG="1"` only on deployments where no external hook owns Entware startup. Inspect `/tmp/asus-edge-entware-start.log`, `/tmp/asus-edge-unbound-start.log`, or `/tmp/asus-edge-syslog-ng-start.log` when startup fails.

## DNS analytics operational boundary

Issue #108 is an **off-router observability capability**, not a resolver-policy change.

The deployed analytics path keeps Pi-hole, dnsmasq, Unbound, DHCP and firewall
ownership unchanged. Collector checkpoint/journal state, the private NDJSON
spool, Alloy, Loki and Grafana processing remain on Fedora. The tested stack
survived a controlled Fedora reboot and distinguished two controlled main-LAN
clients.

Operational rules:

- never write collector state into the Pi-hole database;
- do not enable broad dnsmasq query logging merely to duplicate Pi-hole data;
- fail visibly on Pi-hole schema drift instead of guessing field meanings;
- keep domain/client values out of persistent high-cardinality Loki labels;
- keep raw household query history and the live FTL database private;
- keep Alloy/Loki HTTP and gRPC listeners loopback-only unless separately
  reviewed;
- after Fedora boot, allow Loki to finish ring/WAL recovery before treating an
  initial `/ready` HTTP 503 as a persistent fault;
- preserve the collector checkpoint/journal and verify duplicate-free ordering
  after outages or recovery;
- measure storage growth before extending the current seven-day Loki retention;
- treat the hard-coded LAN interception path, Tailscale classic DNS and
  encrypted-DNS paths as separate coverage domains rather than implied coverage
  of the Pi-hole dashboard.

The tested Tailscale classic-DNS boundary is now explicit: a controlled Windows
query carried over `tailscale0` was absent from Pi-hole history, while the same
client became visible when using the ordinary main-LAN Pi-hole path.

See [Network DNS Visibility / Client Activity Analytics](network-dns-visibility-client-activity-analytics.md).

## Tailscale OOM during boot

On this low-memory 32-bit router, `tailscaled` has previously failed with `out of memory
allocating heap arena map` even when its resident memory was modest. With strict
kernel overcommit, the daemon's virtual-memory reservation can be rejected if
swap has not yet been activated by `post-mount`.

The current reference deployment uses SSD-backed persistent storage and active swap validated after the 2026-09-11 controlled reboot. The original failure mode remains relevant to startup ordering, but references to USB-flash-backed swap describe the pre-migration state rather than the current storage layout.

Keep `EDGE_REQUIRE_SWAP="auto"` or set it explicitly to `1`. The managed
`services-start` hook waits for active swap, removes an orphaned socket, and
retries the daemon using the general service-attempt settings. It keeps the
previous daemon log as `/opt/var/log/tailscaled.log.previous`.

Verify recovery during a scheduled maintenance/validation window:

```sh
cat /proc/swaps
pidof tailscaled
/jffs/addons/asus-edge/bin/healthcheck.sh
```

Review and sanitize daemon logs before sharing or publishing them.

## Android printer troubleshooting over Tailscale

Keep only one Android print service enabled while testing and add the printer by
its LAN address. First verify the printer web interface through the Tailscale
subnet route, then inspect the managed forward-chain counters while submitting
one small job.

A working SNMP exchange proves reachability and printer-status access, not job
submission. If packet capture shows UDP/161 request/response traffic but no TCP
connection to the configured IPP or raw-print port, the job stopped inside the
Android print stack. Opening more firewall ports will not correct that state.

Use a header-only capture when diagnosis is required and live-router capture is appropriate for the current validation phase:

```sh
tcpdump -ni any -nn -s 96 \
  'host PRINTER_LAN_IP and (tcp port 80 or tcp port 631 or tcp port 9100 or udp port 161)'
```

Before retrying, cancel the job, force-stop the Android print spooler and print
plugin, clear the spooler's pending-job data, and restart the phone. Test with a
single small page. Some mobile print services do not submit jobs while cellular
data is the active transport even though Tailscale routing and SNMP work. An
external Wi-Fi connection or hotspot with Tailscale enabled was validated as a
working remote-print path for the tested Samsung plugin.

Unrelated denied traffic must remain denied. For example, a phone attempting to
reach a workstation service such as TCP/1716 is not printer traffic and is not a
reason to expand `EDGE_PRINTER_TCP_PORTS`.

## Collector log retention

The centralized collector has a separate retention helper, `scripts/asus-edge-log-retention.sh`. It is not a router boot hook and does not modify the reference router. Run it on the collector host first in its default dry-run mode and inspect the candidate files before applying retention:

```sh
./scripts/asus-edge-log-retention.sh --dry-run
./scripts/asus-edge-log-retention.sh --apply
```

By default it operates under `/var/log/asus-edge`, compresses eligible older logs after 1440 minutes, deletes eligible compressed logs after 43200 minutes, and excludes the current day's log from those actions. Override its environment settings only on the collector after reviewing the target directory and retention requirements. Keep collector retention evidence separate from router stability evidence.

## Log rotation

Use unique `cru` identifiers for every job:

```sh
cru a ASUS_Edge_LogRotate_1200 "0 12 * * * /opt/sbin/logrotate /opt/etc/logrotate.conf"
cru a ASUS_Edge_LogRotate_1800 "0 18 * * * /opt/sbin/logrotate /opt/etc/logrotate.conf"
cru l | grep ASUS_Edge
```

Do not reuse one identifier for multiple schedules because the later entry can replace the earlier task.

## Historical Issue #235 evidence — 2026-10-19–20 (reconciled 2026-11-26)

Design/evidence only, not an executable runbook: [privileged startup trust](operations/issue235-privileged-startup-trust-maintenance-design-2026-10-20.md), [two-target trusted publisher](operations/issue235-two-target-trusted-publisher-design-2026-10-20.md), [separate offline approval authority](operations/issue235-two-script-offline-approval-authority-v27-2026-10-20.md), [independent recovery options](operations/issue235-independent-script-recovery-options-v210-2026-10-20.md). Preserve the distinct SSD PR #245 scope; no generic installer, live ownership changes, Cron/boot changes, new backup operations or production repair authorized. Trusted publisher, old-writer exclusion, JFFS2 crash recovery and independent DNS recovery remain unproven. See [historical evidence register](../evidence/README.md#historical-issue-235-evidence--2026-10-1920-reconciled-2026-11-26). HOLD.
