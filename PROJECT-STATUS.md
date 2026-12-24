# Project status

## Issue #235 — 2026-12-08

- **DUFS #4 and SSD #245:** source merged, deployment pending under HOLD. Historical artifacts and test results retain their original scope.
- **Privileged-script ownership:** the operator accepted the residual risk for the full `services-start` hook and deployed DNS Guard v3.2 with #351. The read-only attestation matched approved bytes and confirmed nonroot ownership of both scripts. Ownership remains unfixed.
- **Issue #235 stays open.** See the [CLOSE.01–CLOSE.12 record, operator decision and deployment gates](docs/operations/issue235-closeout-2026-12-08.md). `DEPLOYMENT_GATE=HOLD`.

> **2026-11-26 operator-reported read-only ASUS checkpoint (not a deployment):** Unbound, Pi-hole FTL, syslog-ng, Tailscale and custom RouterCloud/DUFS processes present; loopback DNS A/AAAA resolution passed, direct Tailscale peer and RouterCloud LAN HTTPS listener observed. No forwarding, login, transfer, end-to-end telemetry, replay or controlled reboot test. Separate Fedora logrotate duplicate-rule repair succeeded. Nov 20 remains the latest documented router change; existing HOLD gates unchanged. [Dated worklog](docs/worklog/2026-11-26.md).

> **Current operator-reported ASUS router production checkpoint — 2026-11-20:** a
> separately performed, attended Entware ARMv7 syslog-ng upgrade
> **4.12.0-3 → 4.13.0-1** passed new package/binary version, two running
> service processes, unchanged custom configuration hash, and one router log
> observed in Fedora Loki via Grafana Explore. Original IPK, on/off-router
> installation and TLS backups and a stopped-state reliable queue snapshot
> were preserved. **Downgrade/restore and queued-message replay, control
> socket statistics, reboot/power-loss persistence, extended soak, and
> full positive/negative mTLS regression remain unverified.** This is the
> latest dated ASUS change; Nov 17 Tailscale and Nov 2 DNS Guard results
> below are historical and still valid within their scopes. No unrelated
> Issue #235, HCC/agent, DNS, privileged trust or router DR HOLD is lifted.
> [Worklog](docs/worklog/2026-11-20.md) ·
> [Operational record](docs/operations/syslog-ng-4.13.0-production-upgrade-2026-11-20.md).


> **Separate 2026-11-20 GitHub-only engineering (no router change):**
> [Issue #286](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/286)
> was closed after [test-only PR #382](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/382)
> merged (commit `772ce2f`, 4/4 CI PASS). Firewall assertion and isolated
> installer test improvements did **not** change production code.
> [Issue #285](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/285)
> remains OPEN, with [test/documentation-only Draft PR #383](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/383)
> unmerged (4/4 CI PASS). Its synthetic NAT tests reproduced masked `-X`
> cleanup errors; a diagnostic-only copied-uninstaller postflight succeeded
> in the isolated lab. An interface-unqualified historical project-owned jump
> is **not verified**; no broadened deletion, production uninstaller patch,
> actual firewall change, or deployment is authorized. `DEPLOYMENT_GATE=HOLD`
> for #285 and unrelated security work. [Dated worklog](docs/worklog/2026-11-20.md).


> **2026-11-19 Fedora-only ARMv7 syslog-ng build LAB (operator-reported; no ASUS change):**
> Entware armv7-3.2/glibc 2.27 completed **44/44 host tools** and **7/7 GCC 8.4.0/binutils 2.34/Linux 3.2.40/glibc 2.27 toolchain stages**; independent stage A77 smoke audit PASS. Six of eight direct syslog-ng **4.13.0** target dependencies have valid ARM ELF32/staging/IPK checks: ivykis, libpcre2, libjson-c, libdbi, libuuid and libopenssl **3.5.9-3** (A90 PASS). Transitive zlib and native ncurses/host are also built.
> **As of 2026-11-19, libcurl and GLib2 remained; no syslog-ng 4.13.0 IPK had yet been built or tested on ARM hardware.** At this dated checkpoint, the separately reported Nov 17 ASUS Tailscale deployment remained the latest router change; later events are documented in their own dated entries. `ROUTER_MODIFIED=NO`, `DEPLOYMENT_GATE=HOLD` for this LAB stage.
> [Sanitized worklog](docs/worklog/2026-11-19.md).

> **Later 2026-11-17 G9K–G9O post-reboot checks (operator-reported):**
> Following an ordinary ASUS restart, both active Tailscale executables
> still reported **1.104.7** and retained their SHA-256 hashes; Local
> API returned `Running`, tailnet IPv4 identity was unchanged and the
> Tailscale, Pi-hole FTL, Unbound and dnsmasq processes were present
> (`G9K=PASS_BOUNDED`). Subsequently a cellular client using the ASUS
> exit node observed the router WAN public IPv4. DNS Guard v3.2
> reported `LOCAL_DNS_READY`; a unique phone-requested hostname
> appeared in Pi-hole's Query Log, and an advertising hostname was
> observed with a blocking decision (`G9L–G9O=PASS_BOUNDED`).
> This does **not** prove all-app or encrypted-DNS DoH/DoT coverage,
> identify the precise blocking rule, or validate failover, rollback,
> full restoration or an extended soak.
> **These are later dated supplements, not retroactive G9H–G9J tests.**
> [Dated evidence and scope](docs/worklog/2026-11-17.md).
>
> **Current operator-reported ASUS runtime checkpoint — 2026-11-17:**
> a separately authorized, attended ARMv7 Tailscale manual binary update
> **1.104.4 → 1.104.7** was deployed on the reference TUF-AX5400 (Go
> 1.27.4); the active daemon executable/version and both binary SHA-256
> hashes were verified after restart. Local API reported
> `BackendState=Running`, exit-node advertising remained present,
> and a mobile/cellular public-IPv4 comparison confirmed the home egress
> when the ASUS exit node was selected. ASUS WAN IPv6 remained
> `disabled` with no default IPv6 route. The pre-change binaries/state
> were backed up locally; **at the original G9H–G9J checkpoint,
> rollback execution, reboot persistence and DNS path validation were
> not yet tested**. The subsequent G9K–G9O bounded outcomes are noted
> immediately above. Rollback exercise and long-term soak remain untested. Entware package metadata continues to show its older
> 1.96.1-1 release. This bounded router runtime change **supersedes the
> dated Nov 2 statement below only as the latest ASUS production-change
> date**; Nov 2 remains the latest DNS Guard repair, and no HCC/agent,
> privileged storage, router DR or unrelated deployment HOLD was lifted.
> [Dated worklog](docs/worklog/2026-11-17.md) ·
> [maintenance record](docs/tailscale-maintenance.md).


> **Documentation/source-state reconciliation — 2026-11-15 (not a live audit):**
> The **2026-11-09 Fedora 44** monitoring-host snapshot below is historical;
> the workstation was subsequently reported upgraded on
> [2026-11-10 to Fedora 45 / KDE Plasma 6.8.2 / NVIDIA 620.70.06](https://github.com/wojko6/fedora-workstation-setup/blob/main/docs/WORKLOG-2026-11-10.md).
> The bounded [VictoriaMetrics v1.156.0 observation](evidence/2026-11-09/fedora-victoriametrics-v1.156.0-live-upgrade.md)
> remains a Nov 9 result, **not** a November 15 remeasurement.
> [Nov 6 supervised-Qwen/Loki observations](docs/worklog/2026-11-06.md)
> are now on `main` through [PR #370](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/370);
> the root cause of intermittent Loki readiness HTTP 503 is undetermined.
> The [Nov 13 code/security/recovery audit register](docs/audits/2026-11-13-codex-engineering-followup-register.md)
> was published in [PR #372](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/372);
> **3 High / 8 Medium / 1 Low** follow-ups are still to be investigated,
> **not** implemented mitigations or independently demonstrated exploits.
> The latest operator-reported **ASUS router production change represented here**
> remains the **2026-11-02** scoped DNS Guard repair (#350/#351).
> No newly published docs authorize router deployment, HCC/agent autonomy,
> privileged trust changes, failover or recovery promotion;
> `DEPLOYMENT_GATE=HOLD` and `MODEL_ACTION_AUTHORITY=NONE` remain.
> [Nov 15 review details](docs/audits/2026-11-15-documentation-consistency.md).

**2026-11-09 current Fedora monitoring-host checkpoint (operator-reported, NOT an ASUS router change):** manual Fedora 44 updates retained NVIDIA 610.57.04 and passed a bounded resume/external-monitor test. Separately, VictoriaMetrics **v1.155.0 → v1.156.0** passed SHA256 staging, same-host backup and snapshot, post-upgrade health and seven `up=1` scrapes. This does **not** prove Blackbox `probe_success`, off-host database restore or alert delivery. The `libheif` update remains deferred; Fedora 45 migration and unattended updates remain HOLD. [Worklog](docs/worklog/2026-11-09.md) · [VM evidence](evidence/2026-11-09/fedora-victoriametrics-v1.156.0-live-upgrade.md). The latest reported **ASUS router** production change remains 2026-11-02.

**Documentation status reviewed: 2026-11-09** (Nov 5 GUI/worklog Draft reconciliation plus previously checked PR publication; no new ASUS production verification; **latest operator-reported ASUS production change remains 2026-11-02**). Latest operator-reported ASUS production change is the narrowly scoped DNS Guard `dig` repair: merged [PR #350](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/350) and [PR #351](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/351), with checksum-verified backups, real Cron/Entware GLIBC root-cause reproduction, successful TCP smoke test, and no repeated warning in the short observed post-fix window. No WAN, Unbound, Pi-hole, global loader or fail-open-policy change. Prior Tailscale 1.104.4, Unbound 1.26.2 R2 and WebUI #283 maintenance remain distinct. Separate WAN, #287 and other operational HOLD gates continue. This short acceptance does not certify overnight stability or packet-level Cron probe tracing. [Dated worklog](docs/worklog/2026-11-02.md).

**Historical pull-request hygiene — 2026-11-03 (two distinct snapshots):** the initial [22-Draft review](docs/audits/2026-11-03-open-pr-backlog-reconciliation.md) recorded 9 clean, 8 behind and 5 conflicting branches. **Later on Nov 3**, separately approved documentation-only PRs [#364](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/364), [#361](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/361) and [#362](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/362) were squash-merged following 8/8 exact-head CI PASS per PR. At that **historical post-merge checkpoint**, 19 OPEN/DRAFT PRs remained (6 clean / 13 unknown); `unknown` was **not** a confirmed conflict. These totals are **not the current November 20 PR queue**. CI PASS is not deployment authorization, and HCC/agent/privileged operations retain HOLD.

**Publication/source navigation:** [Documentation map and PR state snapshot](docs/DOCUMENTATION-MAP.md). Old dated sections are historical observations, not up-to-date PR statuses.

## 2026-11-05 — workstation-only Qwen supervised GUI follow-up (operator-reported)

The separate Fedora/KDE local GUI reached **v0.12.29** with bounded question routing, fixed DNS/HTTPS checks, monitoring summaries, and distinct execution-versus-health labels. The operator's screen-based acceptance covered the reported GUI paths; the latest creator-reported offline suite was **338/338 PASS**, **not** independent GitHub CI/security attestation. A Loki readiness investigation captured repeated `/ready` HTTP 503 categorized `INGESTER_NOT_READY` while 16 internal components remained `Running`; later all-200 samples did **not** establish a fix. Grafana manifest-watcher empty-discovery warnings were separate from manually tested dashboard search. [Dated evidence boundary](docs/worklog/2026-11-05.md) · [supervised GUI scope](docs/design/local-qwen-supervised-gui-2026-11-03.md).

This is **not** the C.63/C.64 agent's `MODEL_ACTION_AUTHORITY=NONE` laboratory track, does **not** publish the workstation GUI Python source, and does **not** change the latest ASUS production checkpoint (2026-11-02), the HCC state, or any router security control. **No GUI autostart, deployment approval or security audit; `DEPLOYMENT_GATE=HOLD`.** The Nov 5 docs are published in **merged PR [#369](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/369)**, on `main` since 2026-11-05, not proof of GUI deployment.

## 2026-11-04 — non-production workstation documentation publication

Public [worklog #367](docs/worklog/2026-11-04.md) now captures the later separate Sonoma test-USB and Linux TSC/ACPI observations, plus package-only Fedora 45 / NVIDIA 620 B1–B8 preflight. `MACOS_RECOVERY=NOT_REACHED`, `FEDORA_UPGRADE_STARTED=NO`, full solver B9 **not executed**. These workstation results and docs-only merges do **not** constitute an ASUS production change or release agent/HCC deployment gates.

## 2026-11-03 — separate Fedora Qwen supervised desktop GUI (operator-reported)

The operator reported a working local Qwen3.5 4B browser UI through v0.10.1 with fixed automatic diagnostics/app launches and explicit consent for bounded file mutations. One historical Loki 503 was later checked at HTTP 200; Grafana manifest-discovery WARN remains component-scoped while ordinary dashboard search works. **GUI source and its offline self-tests are not part of this repo or independently CI-verified.** This local GUI has **limited allowlisted user-session execution authority**, unlike the distinct source-merged C.63 agent at `MODEL_ACTION_AUTHORITY=NONE`. No router/HCC autonomy, `sudo`, wide filesystem permission or Wayland input control was approved. **`DEPLOYMENT_GATE=HOLD`**. [Worklog](docs/worklog/2026-11-03.md) · [Security boundary](docs/design/local-qwen-supervised-gui-2026-11-03.md).

## 2026-11-01 — C.63 source publication and independent Fedora storage recovery

- **Source-only agent integration, not a deployment:** merged [PR #347](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/347) into `main` as `69c3050`, with 13 C.63.0–C.63.10 modules, secure JSON parsing and timestamp/gap-evidence hardening; **507/507** offline tests. Merged [PR #348](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/348) as `f8b7142` with four sanitized synthetic-only C.63.11–C.63.14 modules, one invented JSON fixture, and a 17-module offline CI check; **658/658** offline tests. Each final pre-merge head passed **9/9** GitHub checks. No private historical incident snapshot was published. **`MODEL_ACTION_AUTHORITY=NONE`; `DEPLOYMENT_GATE=HOLD`.**
- **Explicitly separate operational repair, operator-reported:** a Fedora-local RouterCloud backup filesystem mount was restored after a missing persistent mount entry was found; the subsequent manual backup and maintenance/check each passed with return code **0**, and their VictoriaMetrics exported metrics reported success. The performed Restic check covered **29 snapshots / 14 packs** with no reported errors, and Grafana alerts normalized. [Bounded day-scoped note](docs/operations/routercloud-backup-mount-recovery-2026-11-01.md). A real restore, future scheduled runs and extended soak are **not** certified.
- **Unrelated workstation observations, operator-reported:** OpenCore 1.0.8/Sequoia USB validation passed, but the machine **did not reach Recovery**, so there was no successful macOS installation. A separate KDE Wallet/Secret Service application integration was restored; neither observation is a new router release.
- **Open Draft review chain:** #343 → #344 → #345 and independent C.62 docs #346 remain unmerged, with a separate ancestry/review plan. Independent human security/privacy sign-off and removal of unreachable historical read code remain required before considering any agent deployment or widening its authority. A successful source merge does **not** change router DNS, firewall, Tailscale, HCC services or agent privileges.
- [Sanitized complete worklog for 2026-11-01](docs/worklog/2026-11-01.md). This dated note is additive and does not silently publish still-draft October 30–31 worklogs.

## 2026-10-28 — operator-reported Tailscale maintenance and scoped Android acceptance

- **ASUS GNUton ARMv7:** stable **1.104.2 → 1.104.4** built from a pinned upstream tag using isolated cross-toolchain checks, ARMv7 QEMU and read-only staged/rollback preflight, followed by a separately approved paired-binary publication and project-managed Tailscale restart. The operator reported matched live binary/daemon provenance, active `tailscale0`, connected exit-node/IPv4 forwarding prerequisites and healthcheck **0 failures / 0 warnings**. This is **bounded live runtime acceptance**, not an untested cold reboot, full failover soak or rollback exercise.
- **Fedora and Android:** Fedora Tailscale stable **1.104.4** passed a scoped client service/peer/DNS smoke with `--accept-dns=false` retained. A distinctly signed Android Lab package **1.105.135** retained the experimental PR #883 DNS fix; actual phone-client Pi-hole/Gravity queries and LTE/5G IPv4 egress through the ASUS exit node passed operator checks. The Android Core uses **development** source and is not certified equivalent to stable; Windows was excluded.
- **Publication / boundaries:** these are sanitized **operator-supplied** observations published in [October 28 worklog](docs/worklog/2026-10-28.md) through [merged docs PR #326](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/326), not a new deployment made by this documentation PR. No verification of cold boot, long soak, independent rollback, IPv6 or every encrypted-DNS route; no automatic upgrade or unrelated router DNS/firewall changes authorized. At this **2026-10-28** checkpoint HCC V0.4/V0.5 sources were Draft; by the separately verified **2026-11-03** source-state review, #318/#320/#322/#323 had merged while #321 remained OPEN/DRAFT. HCC persistent deployment and unrelated privileged storage changes remain **HOLD**.

## 2026-10-27 — Fedora VictoriaMetrics 1.155.0 and manually accepted HCC V0.5 archive (Draft only)

- **Separate Fedora production maintenance, not an HCC deployment:** the operator reports a controlled upgrade of Fedora-host VictoriaMetrics **1.154.1 → 1.155.0**, preceded by local backup of the binary/config and stopped-service database copy. Version, local health, **7/7** scraped targets and Grafana API health passed bounded postflight. The same-host backup is not a tested independent restoration. The operator also reported selective 12-package Fedora RPM maintenance and Flatpak updates; kernel **7.2.9-200** and NVIDIA **610.57.04** remained unchanged. A temporary HCC HTTPS 502 was traced to the **manual HCC backend not listening** on port 8788, rather than a demonstrated VictoriaMetrics regression; manual restart restored its HTTPS API access.
- **Historical October 27 HCC V0.4 lab checkpoint (then Draft; #318 merged by 2026-11-03):** [Draft PR #318](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/318) adds a third local Blackbox probe tile reporting only one router-DNS UDP A lookup, separately from scrape targets and reported DNS Guard mode. **106/106 scoped CI tests**, a local browser/HTTPS smoke, and negative cross-site HTTP 403 were reported. A transient DNS Guard **BOOTSTRAP** observation with successful DNS Blackbox probe is not contradictory; the existing sustained-bootstrap alert requires 10 minutes and does not report every short mode transition.
- **Issue #319 historical telemetry: limited REAL observations, no persistent event recorder.** Offline event model [Draft #320](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/320), raw one-series [Draft #321](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/321), and stacked seven-series [Draft #322](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/322) yielded **113 raw samples per metric** and **two source-corroborated sampled mode changes** on Oct 27, with no model gaps/unknowns at the sampled cadence. LOCAL→BOOTSTRAP lies between **17:01:35.572–17:02:39.162 CET** (reported mode timestamp 17:02:11); BOOTSTRAP→LOCAL between **17:04:48.836–17:05:55.563 CET** (reported timestamp 17:05:01). These are observation bounds, not proven exact event times or full LAN-client DNS behavior.
- **HCC V0.5 manual archive positive-path accepted, NOT installed:** [Draft PR #323](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/323) preserves three source-backed V0.4 LIVE panels, DEMO hidden by default, and a distinctly labelled **fixed 27 Oct ARCHIVE** read initiated only by a manual click. Exact-head GitHub tests: **113/113 Python, 44/44 Node, 2/2 workflows SUCCESS**. Operator browser screenshots showed the archive render **113 samples per series / two events**, with a separate HTTPS cross-site request returning **403**. Later DNS Guard and Blackbox point-in-time tiles marked **STALE** correctly; this was not a confirmed DNS failure. No rolling lookback, autostart/service unit, notification, remote access, restart persistence or broad application security audit was validated.
- **Next work remains gated:** design bounded rolling history and duplicate-safe event identity (proposed V0.6) separately; evaluate live Grafana Email+Telegram notification policy and receiver parity under [#236](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/236) before any enabled alerts. **At the time of these 27 October tests these PRs were Draft. As verified 2026-11-03, #318/#320/#322/#323 are merged; #321 remains OPEN/DRAFT.** No router/ASUS, Caddy or Grafana alerting change during these HCC tests. **`DEPLOYMENT_GATE=HOLD`.** [Dated worklog](docs/worklog/2026-10-27.md).

## 2026-10-26 — HCC V0.3 source merged; Fedora-only manual telemetry

- **Source accepted, permanent service NOT deployed:** [PR #312](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/312) merged the non-root, manual V0.3 loopback server with fixed read-only VictoriaMetrics-backed `/api/summary` and `/api/dns-guard` responses; [PR #313](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/313) merged explicit opt-in and neutral labelling for synthetic DEMO cards. Historic references to *Draft PR* in the V0.3 preflight records refer to intermediate review states, not the present merge status. No HCC systemd unit, autostart, remote exposure or authentication deployment was approved.
- **Bounded operator observation:** at the reported browser/HTTPS smoke checkpoint, VictoriaMetrics returned **7/7 UP scrape targets** and DNS Guard source telemetry returned `LOCAL` with watchdog enabled and break-glass inactive. One crafted cross-site API request returned **HTTP 403**; source-level Fedora regressions were reported **70/70 PASS** with successful HCC and repository validation workflows. Scrape reachability is not end-to-end service health; exporter-reported DNS mode is **not** a DNS lookup test; one rejected cross-site request is not comprehensive web security acceptance. The other V0.3 widgets are **DEMO**, hidden until opt-in. [API/scope evidence](experiments/fedora/homelab-control-center-v0.1/V0.3-DNS-GUARD-PREFLIGHT.md); [DEMO isolation](experiments/fedora/homelab-control-center-v0.1/V0.3-DEMO-OPT-IN-PREFLIGHT.md).
- **Remaining HOLD:** persistent HCC deployment, automatic start, LAN/Tailscale/WAN access, long soak and full multi-user/security assessment; [Black Box #304](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/304) is not implemented. The existing HTTPS alias is **Fedora-local Caddy only**, not a router/Pi-hole DNS change. Latest approved ASUS production update remains **2026-10-25 WebUI #283 only**, and router DNS service update remains **2026-10-24 Unbound R2**. The proposed October 26 public worklog is in **Draft PR #315** (https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/315), not on `main` as of this checkpoint.

## 2026-10-25 — live ASUS WebUI #283 and separate Fedora-local HCC boundary

- **ASUS WebUI #283:** [merged PR #310](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/310), five synthetic generated-snapshot fixtures and green CI; a **separate operator-approved live publication** replaced only three WebUI files. Before/after bytes, backup verification, stage and publish gates were PASS; a subsequent **read-only** check reported generated `status.js` age **19 s**, valid admin-source count and source/active ASP parity. `/www/user` is a firmware link to `/tmp/var/wwwext`; V1 initially HOLD, V2 constrained verification accepted its expected target while documenting the writable `/tmp` parent caveat. No service restart, Cron edit, menu remount, firewall or DNS/Tailscale/RouterCloud change. **Later on October 25 the operator confirmed that the WebUI displayed correctly in the browser and remained present after an ASUS reset/restart.** This is an operator-reported **visual/restart persistence PASS** for the limited WebUI scope, without a captured reset procedure, post-restart independent status/byte measurement, multi-day soak or factory-reset restoration; those broader assurances are not claimed. [Dated evidence and rollback limits](docs/worklog/2026-10-25.md).
- **Client probe test #289:** [merged PR #309](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/309) made missing `nc` and skipped ports visible; 10+7 mock assertions and CI PASS, **not** a live router/client reachability result.
- **HCC #303 (separate Fedora scope):** [PRs #305–#307](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/303) merged V0.1 offline demo and a V0.2 **non-root manually run loopback** VictoriaMetrics aggregate tile; a 7/7 scrape-target observation is not all-service availability. [PR #308 design and operator report](docs/design/homelab-control-center-local-https-alias-2026-10-25.md) records an actual, explicitly approved **Fedora-local** `/etc/hosts` + loopback Caddy site activation and Caddy reload: HTTPS route response 200 and browser address reported working. No persistent HCC unit/autostart, remote access, LAN/Tailscale exposure or router DNS changes. **HCC permanent deployment HOLD; Black Box #304 remains unimplemented.**
- **Independent risk/acceptance boundaries:** Fedora Recovery root Btrfs received in isolation but **booted-OS/SELinux full restore not accepted**; Fedora Tailscale 1.104.2 needed a host-local nftables-mode correction and has **not** been proven across a subsequent Fedora reboot. Keep all accepted results tied to their individual dates, runtime targets and evidence types.

## Historical DNS Guard / monitoring checkpoint — 2026-10-24

**Unbound R2 production: accepted in bounded version/DNSSEC/client scope** (5/5 `1.26.2-1`, TCP/UDP and one observed router reboot); no need to repeat the upgrade for unrelated hardening. **DNS Guard v3.2 was unchanged during the October 24 incident.** The separately scoped [November 2 #351 fix](docs/worklog/2026-11-02.md#3-fix-pr-351-and-controlled-deployment) later repaired the optional TCP probe. During the earlier, unplanned resolver incident, the router **actually** selected independent WAN bootstrap at **10:25:02** and local Pi-hole at **11:08:01**, without establishing client DNS failover or full controlled fault-injection acceptance. Observed direct dnsmasq DNS Blackbox failures and delayed Grafana notification delivery remain separate monitoring/redundancy findings. [Incident and alert-delivery analysis](docs/case-studies/dns-guard-grafana-alert-delivery-dns-failure-2026-10-24.md) · [DNS Guard operational limits](docs/dns-guard-v3.2-recovery-audit.md).

**Open DNS Guard gaps:** the active TCP probe logged **565** optional-query-skip warnings (`bounded_exec dig -v` failed), while a later direct `dig -v` worked; cause not established. Fedora-only #287 reproduced a surviving timer-child BusyBox `sleep`, **not** an unrelated PID-kill exploit; no new supervisor was installed. Root-Cron script ownership remains separately held in #235. **Unbound RFC5011 mode 0666** and potential `umask 077` PID compatibility remain separate **#298/#299 HOLD**; production patch not deployed. [Updated operations](docs/operations.md) · [#287](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/287).

**Scope:** this is a source/evidence-based documentation reconciliation only; no autonomous router DNS recovery feature, independent Fedora monitoring DNS, new service, restart, firewall policy, production script repair or customer DNS continuity guarantee was added.

## Post-R2 router reboot audited on October 24 — functional PASS, RFC5011 DAC exception

A later actual ASUS reboot was followed by read-only checks: five Unbound `1.26.2-1` packages, live Unbound/Pi-hole processes and loopback sockets, DNSSEC valid AD / bogus SERVFAIL directly over **UDP and TCP**, router dnsmasq and Pi-hole client DNS, and DNS Guard selected local resolver with watchdog present and break-glass inactive: all **PASS**. This establishes bounded **functional persistence after the observed reboot**; it does not prove a power-loss cold boot, uninterrupted DNS during startup or long soak.

The RFC 5011 auto-trust-anchor path and owner/protected parent directory were correct, but the post-reboot **root.key mode was 0666 instead of the expected 0600**. The file was modified about **52 seconds after boot**. Upstream 1.26.2 `autr_write_file()` replaces the file using `fopen("w")` + `rename()` without preserving its previous mode; actual service umask remains unmeasured. The `0700` parent directory limits access by other ordinary users. **Do not mark DAC hardening PASS**. No production correction was made. See the [reboot acceptance addendum](docs/operations/unbound-1.26.2-production-deployment-2026-10-24.md#5-later-actual-asus-reboot-functional-persistence-with-an-rfc-5011-file-mode-exception).

## 2026-10-24 — Unbound 1.26.2-1 production R2 accepted in bounded DNSSEC/client scope

The first October 24 upgrade failed at runtime due to an automatic DNSSEC trust-anchor temporary-file permission error inside the chroot; package-only rollback did not immediately restore the validating resolver. A dedicated unprivileged-owned `dnssec-auto` anchor directory repaired the 1.26.1 service. Its historical incident journal and backups were preserved. Fedora-only ARMv7/QEMU V6–V9 then passed genuine 1.26.2 chroot runtime, direct cryptographic DNSSEC, synthetic iterative ROOT/TLD/CHILD and RFC 5011 ADDPEND/process-restart tests. **The later R2 operator-attended upgrade succeeded**: 5/5 Unbound IPKs report `1.26.2-1`, custom `S61unbound` restored, D1 `OPKG_UPGRADE_RC=0`, direct real-router DNSSEC valid AD and bogus SERVFAIL through **TCP and UDP** PASS, router dnsmasq and Pi-hole client queries PASS. No rollback was needed after R2. **R2 D1/D2 excluded fault injection.** Later read-only incident logs OBSERVED DNS Guard WAN fail-open at 10:25:02 and local promotion at 11:08:01. NOT TESTED: controlled fault injection, client continuity, cold reboot persistence, long soak or RFC 5011 actual 30-day promotion. [Monitoring case study](docs/case-studies/dns-guard-grafana-alert-delivery-dns-failure-2026-10-24.md). [R2 production record](docs/operations/unbound-1.26.2-production-deployment-2026-10-24.md) · [October 24 worklog](docs/worklog/2026-10-24.md) · [incident case study](docs/case-studies/unbound-dnssec-autotrust-opkg-incident-2026-10-24.md).

## 2026-10-23 — Unbound 1.26.2 Fedora-only readiness; production unchanged

**Operator-reported lab milestone, not a live upgrade:** The five intended Unbound `1.26.2-1` ARMv7 Entware IPKs and five original `1.26.1-1` rollback IPKs passed hash/package audits and isolated real-`opkg` install → upgrade → downgrade file/database transactions. The latter used synthetic dependency status entries instead of real dependency libraries. QEMU passed local UDP/TCP DNS and forwarded DNSSEC via the existing 1.26.1 upstream; **direct iterative recursion and independent cryptographic validation were not proven**. On the ASUS, read-only checks confirmed all five installed packages remain `1.26.1-1`, valid active Manager config, KSK 38696, and unmodified Manager startup baseline. DNS Guard registration and current DNS endpoints were observed, but **watchdog last execution and DNS continuity during an Unbound stop are not proven**. A hash-verified install/rollback set is staged on Fedora **only**; nothing has been transferred to or installed on the router. `DEPLOYMENT_GATE=HOLD`. See [release-readiness checkpoint](docs/operations/unbound-1.26.2-armv7-release-readiness-2026-10-23.md) and [2026-10-23 worklog](docs/worklog/2026-10-23.md). Draft [PR #202](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/202) remains an unmerged 1.26.1 rebuild recipe, not a production upgrade.

**Issue #287 late-day laboratory checkpoint (2026-10-23):** Fedora-only pinned DNS Guard simulation and experimental worker supervision progressed through full-script mock failover/failback tests (**10/10 scenarios; 12/12 steps**), FD9 lock validation, a review-only source diff, non-root FD/environment canary checks, and sealed-`memfd` post-exec tests. V0.7s operator evidence: **22/22 selftests; 14/14 kernel cases**. The later, parallel V0.7v checkpoint reported **25/25 selftests; 18/18 cases**. `CapBnd` removal, trusted executable/Entware loader chain, actual root PrivDrop and full descendant cleanup remain **unproven**. These are **not** changes to the previously deployed DNS supervisor (PR #197), production `dns-guard`, ASUS configuration or Issue #235/PR #245. [Issue #287](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/287) stays **OPEN / `ISSUE287_DEPLOYMENT_GATE=HOLD`**. See the [Oct 23 dated research addendum](docs/worklog/2026-10-23.md).

**Latest live RouterCloud checkpoint:** 2026-10-14 bounded user-reported browser/File/Favorites and backup validation after DAC Stage 1 (the earlier broad RouterCloud checkpoint remains 2026-10-03). On 2026-10-15 read-only sampling still found Dufs running as root; no runtime privilege reduction is accepted.

**Latest broad router checkpoint:** 2026-10-09 — controlled reboot of the existing router with the Pi-hole-aware DNS stack and project healthcheck 0/0; the 2026-10-08 DNS Guard v3.2 live break-glass/power-cycle gate remains a separate earlier acceptance

**Reference platform:** ASUS TUF-AX5400 / Asuswrt-Merlin

**New planning checkpoint (2026-10-13; documentation-only):** Client DNS failover [#212](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/212) is now **OPEN BUT PAUSED** until independent suitable hardware is available; no next lab/pilot date or purchase is approved. Merged [PR #227](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/227) published the RC13J research on `main`, **not** a resolved direct-sidecar bypass or successful production deployment. The detailed 2026-10-10 lab passage below remains a dated checkpoint. The benchmark [methodology](docs/benchmarks/asus-opnsense-comparison-methodology.md) is retained for a hypothetical future OPNsense platform, with results still not collected.

**Current platform decision (2026-10-12):** no RT-BE88U migration or purchase is planned. Keep TUF-AX5400 production and complete CORE v1.0; consider OPNsense/x86 **only in an unspecified future**, starting with an isolated Windows 11 VM lab (not yet installed). See [platform direction](docs/architecture/platform-direction-2026-10-12.md). Historical RT-BE88U references remain dated context, not today's target.

**Additional conditional design (2026-10-15; no purchase or deployment):** A later architectural study considers GL.iNet Flint 4 as the only WAN/Wi-Fi/VLAN/DHCP gateway and the existing ASUS as a Wi-Fi-disabled Pi-hole/Unbound/RouterCloud/SSD service node. An initial standalone switch is **not required**; Flint LAN ports and supported VLAN access/trunk assignments are proposed, and a managed switch is only optional expansion. This is **not** the current production state, a superseding purchase decision, or a verified independent client DNS failover. See the [separate future-design document](docs/architecture/Flint4-ASUS-Future-Architecture-2026-10-15.md) versus the [2026-10-15 production v1.2 architecture](docs/architecture/ASUS-Edge-Gateway-Architecture-2026-10-15-v1.2.md). Keep #212 paused unless separately reauthorized.

**Current phase:** Core hardening/recovery closeout plus network-design documentation maturity. RouterCloud #136/#137/#138, repository protection #130, Tailscale version-drift hardening #177, Android Pi-hole/Tailscale policy #152, the 2026-10-07 multi-vantage port-exposure audit, and the RouterCloud Grafana alert-routing increment from PR #190 are completed. The reference router now runs Tailscale 1.104.2 (operator-built ARMv7; controlled service restart/healthcheck validated 2026-10-21; full reboot still pending), while earlier 1.103.375 unstable/dev is historical. DNS Guard v3.2 is merged and production-validated within its earlier bounded live acceptance scope; v3.1 is a historical milestone. Current bounded follow-up is #129 Pi-hole-aware disaster recovery, #196 DNS Guard candidate hardening, #142/#214 client-visible detection/watchdog independence, #176 exit-node source scoping, #108 DNS visibility, #68 encrypted-DNS assessment and platform-neutral #143 trust-zone design. Issue #178 is **closed**, but known grouping/anti-flap, Email+Telegram provisioning parity and persistence-after-reload evidence gaps must not be portrayed as completed.

## 2026-10-21 — Tailscale 1.104.2 ARMv7 controlled production deployment

**Operator-reported live upgrade:** locally compiled Linux ARMv7 `tailscale` and `tailscaled` from upstream tag `v1.104.2` and Go 1.27.3 replaced the previous live `1.103.375` unstable/dev binaries on the reference ASUS. Controlled service restart succeeded; post-upgrade project healthcheck recorded **0 failures / 0 warnings**. Tailscale remained connected with `tailscale0`, the existing exit-node forwarding/NAT and source-scoped DNS policies, `netfilter-mode=off`, DNS Guard, Unbound, Pi-hole, syslog-ng and required swap all reported healthy. Entware package metadata and the persistent Tailscale identity/state were not intentionally replaced.

Rollback binaries were retained in a router-private, dated recovery snapshot (exact deployment-local path intentionally omitted from the public document). **Not evidenced:** full reboot with 1.104.2, external-client dataplane throughput, long-running native soak or production rollback rehearsal. This Tailscale-specific `DEPLOYMENT_GATE=LIVE_VALIDATED` does **not** authorize Issue #235/PR #245, RouterCloud/Dufs or SSD permission changes. See [sanitized live evidence](evidence/2026-10-21/tailscale-1.104.2-armv7-live-validation.md).

## 2026-10-18 — Issue #235 DNS Guard root-Cron owner trust (read-only evidence; no deployment)

[Detailed public dated worklog](docs/worklog/2026-10-18.md). In an explicitly approved live **read-only** V2.8 audit, the two exact project Cron commands each matched once. The DNS Guard script target had **nonroot UID and GID with owner-write permission**; the WebUI Status target was root:root. A second approved live read-only check found DNS Guard bytes match reviewed PR #197 merge-source SHA-256 `ecd44c59532073d33290b8eb500144e12ecfb4537542bc58a4c75be8753ab0db`. This identifies a **privileged-execution ownership/trust concern**, not a demonstrated tampering or exploit.

- A one-time corrected V2.7.1 /proc snapshot read UID fields for 153 processes and had zero matches; it does **not** prove the owner ID cannot run or write later. Fixed Entware account-file candidates remained `UNAVAILABLE`, not `MISSING`. The original V2.7 zero-scan result was an audit glob-expansion bug and must not be cited as negative evidence.
- Public `scripts/install.sh` uses root-run `cp` followed by `chmod` for script destinations without explicit UID/GID normalization. Existing-owner persistence is experimentally plausible but live owner provenance is **not attested**.
- Operator Fedora-only DNS Guard owner-repair lab checkpoints: **V0.1 22/22**, **V0.2 26/26**, **V0.3 9/9 PASS**. Separate assistant-only disposable Linux DAC fixture 4/4 PASS. These do not establish safe production `root:root` mutation, JFFS2 abrupt-power-loss resilience or root-Cron/writer-race exclusion.
- No live service, Cron, JFFS, SSD or DNS Guard script modification, no `--apply`, no rollback rehearsal on router, no merger or installation. The live code remains unmodified at the observed hash; the nonroot owner class remains unresolved.

**Decision:** prepare an independently verified off-router recovery copy and a documented, separately approved root-owned replacement/rollback design only after trust and race preflight. Do not run the generic installer, apply ad hoc `chown`, or bundle this with **Draft PR #245** or other #235/Dufs worktrees. `PRIVILEGED_EXECUTION_TRUST_GATE=HOLD`, `STAGE_B_C_E_AUTHORIZATION=NOT_GRANTED`, `DEPLOYMENT_GATE=HOLD`.

## 2026-10-18 — Fedora Homelab Update (off-router only)

**Operator-reported Fedora production change:** `homelab-update-check.timer` runs **check-only** daily; manual Grafana Pilot v2.3 upgraded Grafana `13.2.3-1 → 13.2.4-1` after a quiesced, verified backup. Postflight: five monitored services active, Grafana API HTTP 200, 15 stored rules / 0 paused, 0 priority-error entries in the checked hour, and operator-confirmed Email+Telegram receipt. These checks do **not** prove each rule fired, full provisioned-contact parity or a validated SQLite restore/downgrade.

**Isolated engineering:** Update Engine v0.1–v0.3 discovery/lock tests and v0.4–v0.9 cross-UID, cooperative-exec, descendant and static RouterCloud backup-wrapper audits passed their individually scoped reported gates, including v0.6 `DESCENDANT_LAB_TOTAL=12/12`. Both existing backup wrappers have `flock` hints and shared lexical lock expression, but their **actual lock inode/lifetime and any root/user production cooperation remain unverified**. First v0.6 entrypoint audit held on unsupported systemd `%h`; v0.7 resolved both units. All unattended installer tests remain laboratory only: **`APPLY_IMPLEMENTED=NO`, `AUTO_INSTALL_ENABLED=NO`**.

**Pending:** Caddy HTTP HTTPS E2E, source-identified ASUS→Loki flow, Restic repository/restore, lock integration on isolated wrapper copies and approval before any unattended timer. **No ASUS change and no live RouterCloud backup modification** occurred in these tests. See [Fedora operations](docs/operations/fedora-homelab-automatic-updates.md), [worklog](docs/worklog/2026-10-18.md) and [sanitized evidence](evidence/2026-10-18/fedora-update-operator-validation.md).

## 2026-10-16 — Issue #235 native SSD trust v1 (published research, not installed)

**Evidence:** [16 October public worklog](docs/worklog/2026-10-16.md), [documentation audit](docs/audits/2026-10-16-repository-documentation-review.md), [Issue #235](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/235), and [read-only helper branch](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/tree/security/issue235-native-ssd-trust-v1-lab-20261016). This checkpoint is **off-router**.

- Published the experimental native SSD Trust Helper v1 in C plus 15 isolated x86-64 tests and a design note on branch `security/issue235-native-ssd-trust-v1-lab-20261016`; head `866385d3c20924e31b64cfcbbaf6bf88850cf98a`. [GitHub Actions Validation suite](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/actions/runs/38943417079) passed. The branch is not merged into `main` and the helper is not installed on ASUS.
- Operator-reported Fedora Zig 0.16.0 ARMv7 Cortex-A7 static soft-float ELF32 build **PASS**, absent dynamic loader/dependencies, QEMU 10.2.2 CLI rejection `RC=3`, synthetic positive snapshot `RC=2/HOLD`, synthetic wrong filesystem `RC=3/REJECT`, and **12/12 ARMv7 negative cases PASS**. Synthetic mountinfo is **not** real ext4, and user-mode QEMU does not certify the ASUS Linux 4.1.52 kernel or native router execution.
- Operator-reported separate JFFS-13 pinned-dirfd apply/rollback and replacement checks passed (**7 checks**); that lab specifically marked active concurrent attack, power loss and production migrator **NOT TESTED / NOT CREATED**. Separate laboratory quiescence work must not be treated as uninterrupted trusted-namespace ownership.
- The v1 diagnostic **never returns RC=0** and implements no `chmod/fchmod`, UUID binding, mount-lifetime lock, installer, post-mount integration, or remediation. Valid snapshot means `RC=2/HOLD`, invalid evidence `RC=3/REJECT`. Existing [Draft PR #245](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/245) was a **separate** experimental post-mount mode-repair candidate, draft and uninstalled on October 16. The [December closeout](docs/operations/issue235-closeout-2026-12-08.md) records its later source merge.
- [Issue #254](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/254) records **planned** RouterCloud resumable/hash-verified large-file transfers following a Windows↔Fedora incident. This is a backlog design item, not an implemented feature.

**Decision:** `DEPLOYMENT_GATE=HOLD` for #235; leave ASUS, SSD mount modes, JFFS hooks, RouterCloud binaries, DNS and Tailscale untouched. Next gates: reviewed private UUID/media binding, continuous mount/ancestor protection, controlled migrator and rollback, early boot/source compatibility and explicitly authorized router read-only/live acceptance. Stable-only DUFS update policy remains in force.

## 2026-10-15 — Issue #235 SSD persistence and PrivDrop laboratory checkpoint

**Source/evidence:** [2026-10-15 worklog](docs/worklog/2026-10-15.md), [Issue #235](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/235) and [Draft PR #245](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/245). **At this October 15 checkpoint:** Issue #235 open, PR #245 draft and uninstalled, production gate HOLD. Local Fedora results have their own scope.

- The Oct 14 explicitly authorized SSD DAC Stage 1 passed within its measured scope, **but did not survive remount**: on Oct 15 both ext4 SSD mount roots were again root:root `0777`, consistent with the matching GNUton firmware's mount-time mode reset. Protected RouterCloud/Entware descendants and both active swaps remained verified in read-only checks. No Oct 15 remedial production chmod is reported.
- Draft PR #245 adds a narrowly allowlisted, UUID-verified `post-mount` repair candidate using early-boot firmware-native utilities. Private Fedora UUID mapping, exact pinned V3 insertion, isolated atomic rollback and candidate CI passed; **nothing was installed under live JFFS**. A separate trusted-`services-start` ownership discrepancy prevents use of the generic installer for this narrow change. Two SSD-referencing init scripts still require consumer review, and real early-boot/rollback compatibility is unproven.
- The live RouterCloud process was sampled as **root**, with broad capabilities. Operator reported a separate **local-only** ARMv7 PrivDrop branch `security/issue235-privdrop-armv7` (latest local commit `e2ad8dc`, JFFS-8), with QEMU fixture PASS for SHA-256 vectors, sealed memfd and invalid-input rejection. **Not pushed/merged/deployed**, and neither memfd execution on the target router nor a real RouterCloud nonroot start has been validated. Do not infer source CI from local PASS.
- User-file origin/security work (including custom 404 active-content handling) and broader authentication/preview regressions are **not yet production accepted**. Stable upstream Dufs remains the update policy; do not install an RC solely for #235.
- The operator confirmed independent wired local administrative access and possession of an integrity-checked encrypted recovery copy, but no full live-JFFS restore has been demonstrated. Separate authorization is needed for JFFS payload staging, later hook activation and a future reboot.

**Progress estimates are informal engineering planning, not release gates.** The remediation is not complete until least-privilege/origin tests and scoped router recovery/regression gates have passed.

## 2026-10-12 — Grafana/Loki monitoring audit (bounded)

Operator-reported Fedora live checks confirmed Alloy, Loki and Grafana active,
fresh Loki entries, all 15 Grafana rules enabled/evaluating with `health=ok`,
15/15 direct receivers resolved, and manually received Gmail + Telegram
**test** messages. The previous default Grafana policy pointed to `empty`;
the operator changed it to `ASUS Edge Gateway Email`, and a subsequent API
audit passed (`DEFAULT_RECEIVER_VALID=PASS`,
`FINAL_ROUTING_AUDIT=PASS`). No router, DNS, Tailscale, or service restart was
part of this session. The fallback-policy edit **was** a live Grafana
configuration change.

**New bounded acceptance:** a temporary `E2E-TEST-2026-10-12` Grafana rule
fired on a synthetic `vector(1)` signal, generating **real automatic Firing
notifications to both Gmail and Telegram** (screenshots). Reverting to
`vector(0)` returned it to `Normal`; the operator confirmed **Resolved
notifications on both channels**. Synthetic-rule E2E evaluation and delivery
are **PASS**. **Cleanup PASS (operator-reported):** the temporary rule was
deleted and the Grafana UI again showed exactly 15 rules; no independent final
API snapshot was recorded. Still pending: grouping/anti-flap, persistence
after reloading provisioning and reconciliation of live Email+Telegram contact
integrations with the source-controlled Email-only provisioning file. The short metric sampling and
missing Loki discard counter do not establish zero log loss. See
[2026-10-12 sanitized evidence](evidence/2026-10-12/grafana-alerting-routing-audit.md)
and [worklog](docs/worklog/2026-10-12.md). These monitoring results do not
expand previously accepted router/DNS Guard or #212 client-failover scopes.

## 2026-10-10 — client DNS continuity lab #212 and optional BusyBox persistence

**No new production client DNS failover:** the live DHCP main-LAN client path still advertises the on-router Pi-hole `192.168.50.253` and Unbound loopback remains its upstream. Existing DNS Guard v3.2 is an accepted **router-system resolver** recovery mechanism, **not** a proven failover mechanism for every LAN or Tailscale client. The last broad production reboot/healthcheck checkpoint remains **2026-10-09**; today's router #212 inspection was **read-only**.

[Issue #212](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/212) remains **OPEN / OFF-ROUTER LAB / NOT DEPLOYED**. Operator-reported Fedora source-copy/private-kernel RC1–RC12 gates passed within their scoped tests; RC13 inspection established the actual managed firewall wrapper/target source parity and identified the GNUton firmware's dnsmasq **name-scoped stop** hazard. RC13 private renamed-process lifecycle tests and RC13b portable **x86_64** SmartDNS/dnsmasq synthetic UDP/TCP and private-name tests passed in Fedora. The RC13c cryptographic signature **fixture** accepted a signed Ed25519 record and rejected a forged one, but **full dnsmasq + SmartDNS DNSSEC resolver validation remains PENDING** and ARMv7 firmware runtime/privilege/restart behavior is NOT TESTED. No production standby listener, DNS-service restart, firewall/NAT/DHCP/conntrack mutation, #212 code merge or authorized single-client pilot occurred. A failed download-only x86_64 archive attempt on the router did not leave an archive or running SmartDNS process in read-only follow-up. See [dated lab evidence](evidence/2026-10-10/issue-212-client-dns-failover-lab.md), [worklog](docs/worklog/2026-10-10.md) and [issue technical record](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/212#issuecomment-6101709148).

**Separate #129 read-only update:** the previously installed optional JFFS BusyBox 1.36.1 passed explicit execution/SHA-256 checks plus the `stat -c %Z` versus `/proc/stat btime` gate: **BUSYBOX_REBOOT_PERSISTENCE=PASS** on the existing router. The stock firmware BusyBox 1.25.1 remains unchanged. Optional `tools/` is still absent from CORE backup, clean-device reinstall and removal/rollback are untested, and full Pi-hole-aware replacement-router recovery **#129 remains OPEN**. [2026-10-10 evidence](evidence/2026-10-10/issue-129-custom-busybox-reboot-persistence.md) supersedes only the older *persistence untested* finding, not the dated 9 October worklog or wider DR scope.

**Planning:** #217 is an ARMv7 Tailscale **research/build candidate**, not an upgrade; #216 is optional independent-host DNS research, not deployed HA. The revised DNS Guard-first priority order is in [#82](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/82) and [roadmap](docs/roadmap.md). Production Tailscale remains documented at reference `1.103.375` unstable/dev pending a fresh live provenance check.

## 2026-10-09 — Pi-hole offline package rebuild gate (#129; off-router only)

The operator verified the exact Pi-hole `2026.09.20-1` installer and **64 Entware dependencies** (37 direct, 20 + 7 transitive) from privately held SHA-256 manifests: **65/65 verified IPKs**, **340 resolved dependency groups**, no package/version gaps. Pi-hole FTL from the IPK matched the reference router's binary SHA-256.

An actual `opkg --offline-root` install, **not just a dry-run**, completed with exit code 0 in disposable **ARMv7 rootless Podman**, with network disabled and a `tmpfs` destination. The package status database contained **65 installed records** and FTL hash verification passed. Maintainer install scripts were **not forced or accepted**; the rebuilt ASUS service account, UID/GID, FTL capabilities, Pi-hole private config/Gravity restore and DNS/DHCP/collector functions remain **unvalidated after any full reconstruction**. The reference router was not modified by this exercise.

**Acceptance boundary:** #129 stays **OPEN** pending a genuinely isolated blank-firmware/storage router rebuild. The broader Entware/Tailscale/Unbound environment is outside the 65-package Pi-hole closure. See [DR navigation](docs/disaster-recovery-index.md), [operator runbook](docs/pihole-dr-rebuild-runbook.md), and [dated offline installation evidence](evidence/2026-10-09/issue-129-offline-pihole-opkg-cleanroom.md).

## 2026-10-09 — issue #200 permission-hardening closeout (bounded acceptance)

[Issue #200](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/200) is **CLOSED / completed** as of 2026-10-09. The root-operated `backup/`, `backups/`, `legacy/` and `rollback/` directory modes are each 0700. A checksum-pinned, operator-run BusyBox 1.36.1 FIND/STAT inventory covered all **698** entries (72, 544, 3 and 79): **697** root:root entries, **one retained Pi-hole UID:GID 999:999 mode 0640 metadata file** under root-only `backups/`, **zero** group/world-writable objects, **zero** symlinks and **zero** invalid records.

Active `firewall-start` and `wan-event` legacy hook guards matched the expected managed wrappers; both observed `EDGE_RUN_LEGACY_HOOKS` assignments were 0. A bounded literal search found no exact-name active-script or cron reference to the single Pi-hole exception; its exact provenance and dynamic consumers remain unknown. [PR #209](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/209) merged isolated 0700 installer, failure rollback and clean-room restore tests with **8/8 CI checks passing**. The last reported production healthcheck was 0 failures / 0 warnings. The identity of whoever previously applied the mode corrections is unknown; **no live emergency rollback or full restoration was performed** for this closure. The separate full-rebuild [#129](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/129) stays OPEN.

See [dated final permission evidence](evidence/2026-10-09/issue-200-final-permissions-acceptance.md) and the [9 October worklog](docs/worklog/2026-10-09.md).

## 2026-10-09 — optional BusyBox ARMv7 tool (operator-reported live acceptance)

A statically linked, independently cross-compiled BusyBox 1.36.1 for ARM EABI5
was installed at /jffs/addons/asus-edge/tools/busybox/1.36.1/busybox.
Operator-supplied output confirms checksum
08929e6cf52e8ed49ea46f1945ac51193613550099a2bbec24f90b0c1c58763a,
selected FIND/TIMEOUT tests and project healthcheck 0 failures/0 warnings.
The firmware BusyBox 1.25.1, firmware /bin/sh and global PATH remain unchanged.

This optional tool is **not included in the existing CORE backup**: tools/
was not archived by scripts/backup.sh. The recovery plan therefore retains
an independently verified workstation artifact for later, optional reinstall.
Post-install reboot persistence and a standalone rollback/removal exercise are
not yet proven. The corrected #200 directory scan found zero symlinks or
world-writable objects in the four audited trees but does not establish
a production emergency-rollback exercise. Later #200-specific isolated tests passed and #200 was closed within its permission-hardening scope; #129 remains open.
See [canonical BusyBox contract](docs/custom-busybox-armv7.md) and
[dated sanitized results](evidence/2026-10-09/custom-busybox-armv7-live-validation.md).

## 2026-10-09 — documentation reconciliation (no new deployment acceptance)

**Historical baseline at this earlier dated checkpoint:** installed Unbound was self-built ARMv7 `1.26.1-1` (five packages). The October 24 R2 production update to `1.26.2-1` is documented at the top of this status file. [PR #202](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/202) is open as an off-router reproducibility/recovery candidate. Source pins, regenerated artifact parity, isolated restore and DNSSEC acceptance remain gated there; no change to the production daemon is implied.

After [issue #200](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/200) identified world-writable backup/legacy/rollback directories, a **locally reported** 2026-10-08 mode/manifest comparison covered 698 expected and 698 actual entries (no missing/new paths). The earlier comparison found 76 mode/metadata differences; a later final comparison reported 59 planned directory changes plus 17 planned file changes, **zero remaining differences**, and `ISSUE200_EXPECTED_PERMISSIONS=PASS`. The following router healthcheck reported `HEALTHCHECK_RC=0`, 0 failures and 0 warnings. These are operator-provided terminal results, not a repository-published per-path mode inventory or independent end-to-end rollback test. At the **initial** documentation checkpoint, final write-path/exception review and issue acceptance were still open; later on 2026-10-09 the full 698-object inventory, bounded source review and PR #209 CI supported issue closure. Do not infer that every resulting mode is secure merely from equality with a stored manifest, or treat the closed #200 as proof of full DR.

Documentation now distinguishes the **15 current alert rules** from the earlier nine-rule 2026-10-07 checkpoint, and updates the current-state acceptance map to DNS Guard v3.2. Historical worklog/case-study milestones remain dated.

## 2026-10-08 — accepted baseline after PR #197

**GitHub/source:** [PR #197](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/197) was merged on 2026-10-08; merge commit `01d6a7e00530ee8e9212820456047e2dee71a0a9`. The branch was updated after PR #199 changed `main`, and its final GitHub Actions run `37813461906` passed **4/4 jobs**, without branch-protection bypass.

**Live production scope:** Manual sticky break-glass **ON and OFF passed** with bounded WAN restart dispatch and successful follow-up IP/DNS checks. Only the native ARMv7 supervisor and break-glass helper were deployed in that incremental production exercise, **not** the whole 24-file PR/installer. The active `/jffs/scripts/services-start`, `dns-guard` and `healthcheck.sh` matched the PR source. A separate inactive add-on `services-start` copy remains out of sync.

**Real power-cycle (Entware present):** The watchdog was scheduled at pre-NTP log time 01:00:40, before USB Entware mounted at 01:00:44. At roughly one minute uptime the router was healthy on WAN bootstrap DNS while Unbound, Pi-hole, Tailscale and syslog-ng had started. At roughly two minutes it returned automatically to Pi-hole `192.168.50.253`, with `mode_local=1`, `mode_bootstrap=0`, inactive break-glass and the final project healthcheck **0 failures / 0 warnings**.

**Monitoring:** The source-controlled alert YAML has **15 rules** (five infrastructure; one sustained DNS Guard fail-open; five new DNS Guard recovery checks; four RouterCloud). All 15 specify the e-mail receiver. VictoriaMetrics live bootstrap-health/watchdog data and the five newly loaded alert UIDs were confirmed. **Individual firing and e-mail delivery of the new five alerts were not tested.**

**Residual risks:** Absent/unmountable Entware at boot, simultaneous failure of local and bootstrap resolvers, partial NVRAM failure, and full-installation acceptance remain untested in production. WAN-restart dispatch and later connectivity do not directly instrument physical WAN link transitions. The testing waivers remain active after merge and must not be relabeled PASS.

**Current engineering priorities:** documentation sync; #176 exit-node source restriction; #129 Pi-hole-aware DR; #108 analytics gaps; #68 encrypted DNS assessment; #178 grouping/mobile escalation; #143 zone segmentation. This overview is a dated snapshot; older dated sections below retain historical versions/counts.

Sources: [v3.2 live validation and waiver matrix](docs/dns-guard-v3.2-recovery-audit-live-validation.md), [network architecture](docs/architecture/ASUS-Edge-Gateway-Architecture-2026-10-08.md), [Grafana YAML](monitoring/grafana/provisioning/alerting/asus-tuf-alerts.yml).

## 2026-10-07 port-exposure and network-design documentation checkpoint

The port-exposure audit is complete with explicit claim boundaries. The audit
combined local listener inventory, firewall/NAT inspection, full LAN TCP
scanning, targeted UDP validation, authorized and unauthorized Tailscale peers,
Fedora source-restriction checks and a final external public-IPv4 TCP probe from
a verified mobile-Internet route.

Accepted results:

- the tested router/Fedora Tailscale identity boundaries behaved as intended;
- the tested public-IPv4 TCP ports were externally filtered/time-out from the
  verified hotspot path;
- native WAN IPv6 was disabled, with no WAN IPv6 address/default route and a
  top-level IPv6 INPUT policy of DROP;
- external WAN UDP was **not** conclusively validated and remains outside the
  closure claim;
- LAN-visible optional/firmware services such as FTP, cfg_server, wanduck,
  mDNS and the UPnP configuration remain review/hardening items rather than
  being hidden by the overall PASS result.

The sanitized public case study is
[Port exposure and trust-boundary audit](docs/case-studies/port-exposure-trust-boundary-audit-2026-10-07.md).

The documentation layer was also normalized so the public case-study index now
points to 14 canonical case studies under docs/case-studies/. A separate
[network-design index](docs/network-design.md) now connects physical topology,
public IPAM/trust-zone ownership, logical datapaths, L2/AAA applicability,
availability/SPOF boundaries, monitoring and disaster recovery.

The new topology/addressing/availability documents describe the **current**
single-gateway design and mark VLAN segmentation, enterprise switching controls,
gateway HA and UPS/power continuity honestly as planned, not applicable or not
yet validated. They do not convert those gaps into implementation claims.

## 2026-10-07 RouterCloud Grafana alerting checkpoint

PR #190 extended the source-controlled Grafana baseline from five to nine rules.
The four RouterCloud rules cover backup failure, backup staleness, maintenance
failure and maintenance staleness. All nine current infrastructure rules route
to the existing `ASUS Edge Gateway Email` contact point, with recovery messages
enabled at the contact point.

A controlled live E2E test exercised `routercloud_backup_bad`: a synthetic
failure reached Grafana `Firing`, the real healthy backup metric was restored,
and the alert recovered to no active instance. Repository/live provisioning
equality and the static regression suite also passed. The session did not record
a separate RouterCloud inbox receipt; actual e-mail transport remains grounded
by the earlier WAN-speed firing/resolved delivery evidence.

This closes the RouterCloud alert-routing increment of #178, not the full issue.
Grouping/anti-flap behavior and bounded Telegram/mobile critical escalation
remain open.

Evidence:
[RouterCloud Grafana alerting live validation](evidence/2026-10-07/grafana-routercloud-alerting-live-validation.md).

## 2026-10-06 final router runtime and architecture checkpoint

The final same-day reference-router state extends the earlier issue #152
checkpoint.

Current live Tailscale runtime:

```text
1.103.375
track unstable (dev)
```

The upgrade from the earlier live 1.102.3 checkpoint used the official ARM
unstable archive with checksum verification and preserved rollback material.
A controlled daemon restart retained router identity, subnet-route and exit-node
advertisement, and later full-router cold-boot validation returned Tailscale
automatically.

DNS Guard v3.1 is now part of the merged production baseline. The router keeps
independent WAN DNS for cold-boot/fail-open bootstrap and promotes only the
runtime resolver to Pi-hole after NTP, Unbound, the Pi-hole listener and a fresh
functional query pass. Watchdog failover/recovery and a full cold reboot were
validated.

A later Android LTE test with the ASUS selected as Tailscale exit node also
validated the router-side DNS path to the local Pi-hole alias. Therefore the
earlier issue #152 statement that exit-node-enabled Android DNS was outside that
specific acceptance remains historically true for #152, but it is no longer a
current project-wide validation gap.

Current material follow-up:

- #176 — add a router-local source allowlist for exit-node forwarding;
- #129 — refresh clean-room/disaster recovery for the current Pi-hole-aware
  production state;
- #68 — assess DoH/DoQ and other encrypted-DNS bypass paths;
- #143 — design Trusted/IoT/Guest segmentation;
- #178 — **CLOSED as tracked on GitHub**, with 2026-10-12 synthetic `Firing` and `Resolved` notification delivery to Gmail+Telegram and 15-rule cleanup accepted. Residual grouping/anti-flap, Email-only provisioning vs live Email+Telegram integrations, reload persistence, and per-rule five DNS Guard alert testing are **not yet proven** and remain follow-up quality work; do not treat the closed issue as evidence these scenarios passed.

The previous plan to migrate to ASUS RT-BE88U was **superseded on 2026-10-12**. The current TUF-AX5400 remains the production gateway; OPNsense/x86 is **future, undated research only**, initially isolated in a Windows 11 VM. Nothing here authorizes a physical migration or purchase. See [platform direction](docs/architecture/platform-direction-2026-10-12.md).

Evidence:
[Tailscale 1.103.375 runtime](evidence/2026-10-06/tailscale-1.103.375-router-upgrade-validation.md),
[DNS Guard v3.1 validation](evidence/2026-10-06/dns-guard-v3.1-production-validation.md).

<a name="executive-status"></a>

## Historical executive status — 2026-10-07

This status document is reconciled through 2026-10-07. The earlier post-firmware validation set is complete: current-firmware classic DNS, the historical Diversion Large acceptance, clean startup/persistence, Android exit-node behavior, and the source-controlled canonical architecture diagrams all have their required evidence. On 2026-09-27, issue #100 completed the router disaster-recovery baseline with a sanitized rebuild inventory, private encrypted NVRAM/settings export, verified off-router project backup, restore dry-run, clean-room restore, Unbound ownership reconstruction proof, and final review-only handling for addon-managed `post-mount`. The external observability baseline was also implemented and reboot-validated with read-only SSH collection, Traffic Analyzer history import, VictoriaMetrics, Blackbox Exporter and Grafana kept off-router.

The centralized logging path is now also live-validated: router syslog-ng forwards the Asuswrt log over Tailscale and mutually authenticated TLS to the Fedora collector, with source-restricted firewall policy and successful short-outage recovery (3/3 test messages delivered after collector restoration). Grafana 13 uses its native Polish interface option; the project dashboard remains explicitly localized in JSON because application language settings do not translate project-owned panel content.

On 2026-09-28 the Fedora Grafana instance was extended with the read-only GitHub datasource plus Polystat and Business Charts plugins. On 2026-09-29 the deferred `ASUS Edge Gateway — Engineering / CI` work was completed: merged-PR and recent-commit tables, final layout cleanup and a seven-signal Polystat infrastructure-health overview were added and live-checked. The dashboard is now source-controlled as a Grafana v2 resource under `monitoring/grafana/dashboards/`. Business Charts remains installed but optional and unused by this dashboard.

On 2026-09-29 issue #127 closed the remaining normal-LAN management and automatic-exposure gap. A stale static TCP 20/21 forwarding rule to an inactive LAN host was removed after rollback capture and runtime verification; UPnP/NAT-PMP had no active daemon/listeners or dynamic mappings, Port Trigger and DMZ were inactive, and WAN WebUI access remained disabled. The Fedora administration workstation received a stable DHCP reservation and ASUS access restriction now permits router HTTPS/8443 and SSH/1122 only from that authorized LAN host. Positive administration tests passed, a controlled non-admin source was denied with firewall DROP counters, the project health check remained `0 failure(s), 0 warning(s)`, and a GeForce NOW session worked normally after the changes.

Issue #128 was also completed on 2026-09-29. Native WAN/LAN IPv6 is intentionally disabled on the reference deployment, while the project-owned Tailscale IPv6 guards remain fail-closed. The active trusted WLANs were documented with AES-only WPA2/WPA3 security, WEP/TKIP absent, PMF state recorded, WPS disabled, and client-side WPA3 confirmation on the active 5 GHz WLAN. Guest BSSs were disabled, so no live guest-isolation claim is made.

Issue #133 completed the persistent Polish ASUS/GNUton WebUI localization path on the same day. Eight version-pinned WebUI resources are reconstructed from reviewed patch deltas, verified by exact SHA-256 hashes, bind-mounted at runtime, and were confirmed to return automatically after a controlled reboot with one bind mount per resource and a clean project health check.

On 2026-10-03 RouterCloud reached the current browser/application baseline. The dedicated LAN/Tailscale-only HTTPS service now combines the completed #136 sync path, completed #137 browser access and completed #138 versioned encrypted backup history. The current UI adds AJAX sorting and 250 ms live search, recent files, persistent favorites, context-aware file views, and the refined right-hand recent/favorites panel. Password recovery was deployed and exercised end to end through the production mail/reset/login flow, including a successful login after a RouterCloud service restart. The login flow also accepts a configured email alias for the same canonical RouterCloud account; both the normal `cloudadmin` login and email-alias login were manually accepted in production with the same current password. The authoritative current-state document is the [2026-10-03 RouterCloud production checkpoint](docs/routercloud-production-checkpoint-2026-10-03.md); bounded UI observations and password recovery are recorded separately under [2026-10-03 UI validation](evidence/2026-10-03/routercloud-ui-production-validation.md) and [password-recovery production validation](evidence/2026-10-03/routercloud-password-recovery-production-validation.md).

The project-native Edge Gateway WebUI has a stricter repository-vs-live boundary. Phase 1 and Phase 2 have dedicated live validation evidence. Phase 3 operational-dashboard code is present on `main` and covered by repository static/CI checks, but no dedicated Phase 3 live-validation artifact has been published yet; it must not be described as live-validated until that evidence exists.

The reference deployment is operational. The unchanged-state observation was closed on 2026-09-22 after continuous 24/7 powered operation from 2026-09-11 through 2026-09-22. The originally planned 14-day window through 2026-09-25 was ended early, so the project does not claim a completed 14-day endurance test.

On 2026-09-23 the reference router was updated to GNUton `3004.388.11_1-gnuton1_tuf`. The project `v2.1.4-dev` scripts were deployed from source revision `de1cf10`, and a later private configuration change limited tailnet administration to the Fedora workstation and Android phone. A same-day reboot and bounded router/workstation/phone checks passed. The previously outstanding negative management-access check was then completed from a distinct unauthorized Windows tailnet client and published as sanitized live evidence; see the [dated worklog](docs/worklog/2026-09-23.md) and [negative-management validation](evidence/2026-09-23/unauthorized-tailnet-management-denial.md).

The project currently has a validated SSD-backed Entware deployment, Tailscale-based remote access and exit-node capability, Pi-hole main-LAN filtering, Unbound/DNSSEC integration, firmware dnsmasq for DHCP/local naming and existing interception paths, syslog-ng logging, project-owned least-privilege firewall chains, a read-only project-native Edge Gateway WebUI with persistent Polish localization, recovery tooling, health checks, evidence collection, external observability and automated repository validation.

On 2026-10-03 issue #130 completed the repository supply-chain protection baseline. The active `Protect main` ruleset targets the default branch, has no bypass actors, blocks deletion and non-fast-forward/force-push updates by rule, requires pull requests, and requires the aggregate `Validation suite` with strict/up-to-date behavior. A post-activation normal PR passed and merged, while a controlled direct update of `main` was rejected by GitHub with HTTP 422. See [the protection runbook](docs/github-main-protection.md) and [sanitized post-activation validation](evidence/2026-10-03/issue-130-ruleset-post-activation-validation.md).

The stability observation deliberately separated a successful point-in-time deployment from a broader stability claim. During the completed 2026-09-11 → 2026-09-22 window the router remained continuously powered and unchanged. Post-observation changes may now proceed as controlled maintenance with backup, rollback and explicit validation.


## 2026-10-06 Android Pi-hole/Tailscale policy (#152)

Issue #152 is complete. Its transport and source-scoped DNS-enforcement layer
is live-validated on the reference deployment and merged through PR #182.

Selected Tailscale IPv4 sources can be placed on an opt-in Pi-hole path before
the generic Tailscale DNS REDIRECT fallback. Matching TCP/UDP 53 traffic is
DNATed to the dedicated Pi-hole listener while non-matching tailnet clients
continue to terminate at firmware dnsmasq before Unbound. Pi-hole retains the
selected client's Tailscale source identity for analytics.

The final target mobile check used LTE/5G with Wi-Fi disabled, Tailscale enabled
and the ASUS exit node disabled. A fresh DNS marker appeared in Pi-hole, the
internal RouterCloud hostname resolved, a known advertising domain was blocked
by Gravity, RouterCloud remained reachable and ASUS WebUI administration
succeeded through the supported hostname.

The same investigation corrected two management-plane assumptions. RouterCloud
uses a router-local alias and therefore needs an admin-scoped INPUT rule rather
than a FORWARD rule. ASUS HTTPS management now separates the external Tailscale
port from the local application listener: authorized TCP/8443 traffic is
DNATed to the router LAN listener on TCP/443. The healthcheck verifies the real
listener plus the source-scoped NAT and post-DNAT INPUT contracts.

The first PR #182 CI run exposed only a stale recovery fixture that did not
model the newly required TCP/443 listener. Commit `60439d7` updated that test
fixture; the PR validation suite is green.

A separate live configuration check found that private `EDGE_PORTAL_*` URL
values had been omitted during local configuration normalization. Those private
portal values were restored from rollback material without reverting the new
Pi-hole, Tailscale or firewall policy. No deployment-specific service URLs were
added to the public repository.

The stronger Pi-hole policy was first staged through a temporary Android-only
client/group assignment and then intentionally promoted to the global Pi-hole
`Default` group after initial functional checks. The final live Pi-hole state
uses OISD Big, AdGuard DNS Filter and HaGeZi Multi PRO++ Mini globally, with the
temporary strict group and explicit Android Pi-hole client entries removed.

Follow-up testing also exposed a Fedora DNS-routing gap: Tailscale's `~.` route
caused ordinary public DNS to follow `tailscale0` and miss Pi-hole analytics
through the generic fallback. The Fedora administration workstation was added
to the selected source-scoped Pi-hole transport, after which a fresh unique
query appeared in Pi-hole under the workstation's Tailscale identity and the
project healthcheck again reported zero failures and warnings.

Representative Android application compatibility, including banking/payment
use and normal Android connectivity, passed without observed regression. The
current #152 acceptance target is complete and the implementation was merged
through PR #182. Exit-node-enabled Android DNS, encrypted-DNS interception and
long-term endurance are not claimed by the current #152 validation.

See [the Android Pi-hole/Tailscale policy](docs/android-pihole-tailscale-policy.md),
[the troubleshooting case study](docs/case-studies/android-tailscale-pihole-debugging.md)
and [the sanitized live-validation artifact](evidence/2026-10-06/issue-152-android-pihole-tailscale-validation.md).

## 2026-10-03 Personal Cloud / RouterCloud stack

Issues #136, #137 and #138 are complete.

Issue #136 established the validated one-way synchronization path from
`~/RouterCloud/` on Fedora to the dedicated `ROUTER_DATA/RouterCloud/` SSD
directory with `rsync -rtv` over SSH. The client uses a dedicated key, suppresses
ordinary SSH identity fallback, and the router key is restricted to the
project-owned `personal-cloud-rsync` forced-command wrapper. Acceptance covered
create/update transfer, local-delete preservation, bounded authentication failure
and recovery, denial of arbitrary commands through the automation identity,
SSH-service regeneration, full router reboot persistence, post-reboot sync and
automatic `systemd.path` delivery. A five-minute user timer remains the full-tree
reconciliation fallback.

Issue #137 then added the separate RouterCloud browser service without broadening
the router filesystem boundary or introducing WAN exposure. The current browser
baseline includes dedicated login/session auth, Polish Metro UI, upload/download,
create/rename/delete/edit operations with backend authorization, selected
server-side ZIP, WebDAV desktop integration, AJAX sorting, live AJAX search,
recent files and favorites.

Issue #138 added an independent off-router versioned backup layer. A read-only
RouterCloud backup identity pulls to Fedora staging, while restic maintains
encrypted history in a separate repository with documented retention, integrity
checking and isolated restore workflows. The staging mirror is not treated as
the backup itself.

On 2026-10-03 password recovery was also production-validated end to end,
including mail delivery, fragment-based reset flow, password change and login
after a RouterCloud service restart.

See:

- [Personal Cloud sync design and operations](docs/personal-cloud-sync.md)
- [#136 sanitized live validation](evidence/2026-09-30/issue-136-personal-cloud-sync-validation.md)
- [RouterCloud versioned backup](docs/routercloud-versioned-backup.md)
- [RouterCloud 2026-10-03 production checkpoint](docs/routercloud-production-checkpoint-2026-10-03.md)
- [RouterCloud UI production validation](evidence/2026-10-03/routercloud-ui-production-validation.md)
- [RouterCloud password-recovery production validation](evidence/2026-10-03/routercloud-password-recovery-production-validation.md)

## 2026-09-29 LAN management and WAN exposure hardening

Issue #127 is complete on the reference router.

The accepted state removes the obsolete static WAN TCP 20/21 -> LAN SSH/22
forward and keeps Port Trigger, DMZ-host and WAN WebUI access disabled.
UPnP/NAT-PMP was assessed separately from WPS: the active main-WAN UPnP state
was disabled, `miniupnpd` was not running, UDP 1900/5351 listeners were absent,
and the runtime UPnP NAT/filter chains were empty.

Normal-LAN router administration is now allowlisted to the Fedora
administration workstation. That host has a stable DHCP reservation and is the
only normal-LAN source permitted to reach router HTTPS/8443 and SSH/1122 by the
platform `ACCESS_RESTRICTION` chain. The pre-existing Tailscale management
policy remains separately enforced by the project-owned `EDGE_TS_INPUT` path.

Validation included a new SSH session and HTTP 200 from the authorized Fedora
host, controlled negative HTTPS/SSH attempts from a temporary non-admin LAN
source, observed DROP counters, a clean project health check and a normal
GeForce NOW session after hardening.

See
[evidence/2026-09-29/issue-127-lan-management-wan-exposure-hardening.md](evidence/2026-09-29/issue-127-lan-management-wan-exposure-hardening.md).

## 2026-09-28 Pi-hole main-LAN migration

The reference main LAN now uses Pi-hole running directly on the ASUS router through Entware as its DHCP-advertised DNS-filtering service. Unbound remains the validating upstream resolver, while firmware dnsmasq remains responsible for DHCP, local/reverse naming and the existing project classic-DNS interception endpoint.

The migration was staged from the previously accepted Diversion baseline. The controlled work validated a dedicated Pi-hole listener, single-client query history, DNSSEC behavior through Unbound, OISD blocking-list parity, corrected local A/B latency measurements, normal-use query statistics, DHCP cutover and reverse DNS. After the cutover, uiDivStats, Diversion, ASUS DNS Privacy/Stubby and inactive NextDNS hook logic were removed from the active stack.

An intermediate reboot exposed a real recovery fault: both SSD swap files existed but the current `post-mount` hook no longer executed `swapon`. Tailscale therefore failed to start and the Go runtime reported an out-of-memory heap-arena allocation failure. Manual swap activation immediately restored Tailscale. The hook was corrected to activate each mounted `myswap.swp` before the AMTM Entware startup path, and the next clean reboot returned both swap files, Tailscale, Pi-hole, Unbound and the main-LAN DHCP DNS policy automatically.

The final checkpoint observed approximately 128 MiB memory available; Pi-hole FTL was about 10 MiB RSS, Unbound about 17 MiB RSS and tailscaled about 37 MiB RSS, with 0 kB process swap for all three at that point in time.

The claim remains bounded: DHCP-managed main-LAN clients use Pi-hole, but the existing firewall interception of arbitrary external classic DNS and the historical Tailscale redirect still terminate at firmware dnsmasq before Unbound. Those paths require separate revalidation if they are moved behind Pi-hole.

### Pi-hole-visible DNS activity analytics status

Issue #108 Phase 0 passed against the deployed Pi-hole v6 API. The preflight
validated the required query schema, authenticated read-only access through a
Fedora loopback SSH forward, bounded RAM/disk read cost and the RAM-versus-disk
cursor edge case.

The bounded Fedora collector is live-validated, including restart/outage
recovery. The local Alloy/Loki path and the first Grafana DNS dashboard are also
live-validated. A bounded equality check matched 11,116 events in the private
spool to 11,116 Loki events, and a label audit confirmed that domain/client
values are not persistent Loki labels. The dashboard now exposes blocked,
cache, forwarded and unfinished status, latency, top activity and an explicit
coverage disclaimer.

The accepted dataset still represents only DHCP-managed main-LAN traffic that
actually traverses Pi-hole. Current dnsmasq interception paths, the Tailscale
classic-DNS redirect and encrypted-DNS bypasses remain explicitly outside that
dataset until separately measured.

See [the DNS activity analytics plan](docs/network-dns-visibility-client-activity-analytics.md),
[sanitized Phase 0 evidence](evidence/2026-09-28/pi-hole-api-phase0-preflight.md),
[collector validation](evidence/2026-09-28/pi-hole-dns-collector-live-validation.md)
and [Phase 2/3 analytics validation](evidence/2026-09-28/pi-hole-dns-analytics-phase2-3-validation.md).

See [the final case study](docs/pi-hole-on-router-case-study.md) and [sanitized cutover evidence](evidence/2026-09-28/pi-hole-main-lan-cutover-validation.md).

## Historical baseline and subsequent live checks

The 2026-09-11 controlled reboot and post-migration validation established the historical SSD-backed baseline. The final health check for that session reported:

```text
Summary: 0 failure(s), 0 warning(s)
HEALTHCHECK_RC=0
```

A later closing read-only checkpoint on 2026-09-22 retained a healthy router state without changing the reference configuration. The closing project health check reported `0 failure(s), 0 warning(s)` and `HEALTHCHECK_RC=0`.

Key validated areas include:

- persistent SSD-backed Entware storage and swap;
- Tailscale service availability and intended `netfilter-mode=off` architecture;
- project-owned IPv4 filter/NAT chains and fail-closed IPv6 guards;
- live validation of the exit-node runtime contract: IPv4 forwarding, project WAN-forward rule, platform WAN NAT, and established/related return path;
- Unbound availability and DNSSEC validation;
- dnsmasq integration with the intended local Unbound listener;
- syslog-ng availability;
- printer exposure hardening;
- backup/recovery and evidence tooling;
- CI/static/mock validation of configuration, firewall, WAN recovery, installer rollback, restore validation, and maintenance paths.

The current `scripts/healthcheck.sh` implementation checks the AUDIT-02 exit-node runtime prerequisites when exit-node mode is enabled. The implementation was merged through PR #51 and was subsequently deployed to the reference router on 2026-09-22. A live post-deployment run matched the repository SHA-256 (`e03d6abd7a740524ba5a2c6799a47559ef187b22bb1a3209eb94ffc4a30a7e47`) and completed with `0 failure(s), 0 warning(s)` and `HEALTHCHECK_RC=0`. See `evidence/2026-09-22/healthcheck-deployment-validation.md`.

A later 2026-09-22 maintenance check also found and removed a legacy `/jffs/scripts/nat-start` hook that duplicated the managed Tailscale DNS redirects and was group/world writable. The runtime duplicates had zero counters because the project-owned parent jump was evaluated first. The hook was backed up privately, removed from the active hook directory, and the duplicate runtime rules were deleted; the deployed health check remained `0 failure(s), 0 warning(s)`. A follow-up repository revision added explicit detection for direct `tailscale0` NAT rules outside `EDGE_TS_PREROUTING` and unsafe active JFFS hook modes. That hardened revision was subsequently deployed to the reference router and live-validated with SHA-256 `5d96555bad141c40191855e2f121de0412635cb7e5fe14d41b5ec73842db6233`, `0 failure(s), 0 warning(s)`, and `HEALTHCHECK_RC=0`. See `evidence/2026-09-22/healthcheck-drift-hardening-live-validation.md`.

## 2026-09-27 post-firmware closure and disaster-recovery baseline

The remaining post-firmware validation debt was closed on the current GNUton
reference firmware:

- #64 revalidated the classic UDP/TCP 53 Tailscale DNS datapath through
  `EDGE_TS_PREROUTING -> dnsmasq -> Unbound`;
- #65 completed Diversion `Large + snbAdSupport=no` normal-use acceptance;
- #66 completed three clean startup cycles after correcting pre-Entware swap
  ordering in the reference `post-mount`;
- #67 repeated the Android exit-node public-IP validation after reboot;
- #70 replaced the canonical raster architecture with four source-controlled
  Mermaid diagrams.

Issue #100 then established the current disaster-recovery baseline. The project
now has a sanitized rebuild manifest, a separate private native ASUS/Merlin
settings export, verified off-router project backup artifacts, dry-run restore,
an alternate-root clean-room restore, content/mode comparison, and a documented
post-restore validation sequence.

The clean-room restore was additionally hardened after final review: the
partly AMTM-managed `post-mount` hook is retained only as a review reference
and is never auto-applied. The final implementation also refuses to auto-apply
that live-path hook from older project backups.

The safe restore evidence is recorded in
[evidence/2026-09-27/issue-100-dr-cleanroom-restore-validation.md](evidence/2026-09-27/issue-100-dr-cleanroom-restore-validation.md),
and the recovery contract is documented in
[docs/router-disaster-recovery.md](docs/router-disaster-recovery.md).

That clean-room DR baseline predates the 2026-09-28 Pi-hole adoption. The
archive/restore mechanics remain validated, but current-state recovery now has
a documented follow-up gap: Pi-hole/FTL package/service reconstruction,
dedicated alias/startup ordering, Gravity/filtering policy rebuild and the
Pi-hole -> Unbound/DHCP/reverse-DNS checks have not yet been repeated as a
clean-room rebuild. The project must not imply otherwise.

That observability phase is now complete and remains the design precedent for
new analytics work: expensive storage, indexing and dashboards stay outside the
512 MiB router. The next extension reuses Pi-hole's existing query history
read-only rather than adding a new router-side analytics service.


## 2026-09-27 external observability baseline

The planned external monitoring phase is implemented on the Fedora reference
host while keeping time-series/database/dashboard workloads off the router.

Validated components include the read-only SSH exporter, the TUF-AX5400
Broadcom chanspec compatibility patch, VictoriaMetrics with 90-day retention,
Blackbox HTTPS/ICMP/router-DNS probes, scheduled Traffic Analyzer history
import, Grafana provisioning and automatic recovery after a real Fedora reboot.

All monitoring HTTP listeners bind to `127.0.0.1`. SNMP was not required.

See [the case study](docs/asus-tuf-ax5400-observability-case-study.md),
[sanitized validation](evidence/2026-09-27/observability-stack-validation.md) and
[reproducible monitoring configuration](monitoring/README.md).

Centralized logging and the initial Grafana alerting baseline are now
live-validated. On 2026-10-07 PR #190 added four RouterCloud backup/maintenance
rules, routed all nine **then-current** rules to the e-mail contact point, and added a
controlled live `routercloud_backup_bad` firing/recovery test; see
[evidence](evidence/2026-10-07/grafana-routercloud-alerting-live-validation.md).

Issue #108 has also advanced through the Fedora collector,
local Alloy/Loki ingestion, the Grafana DNS dashboard, full Fedora reboot
persistence and controlled two-client main-LAN acceptance. The tested
Tailscale classic-DNS exclusion is evidence-backed. Remaining #108 work is
bounded storage/retention observation, rollback/uninstall validation and
hard-coded external LAN interception correlation; issue #68 remains the
separate encrypted-DNS bypass assessment.

## 2026-09-26 HE160 interoperability investigation

A controlled Wi-Fi 6 performance investigation isolated a severe HE160-specific
throughput problem on the tested Windows client equipped with a MediaTek MT7922.

Key bounded observations:

- the MT7922 performed strongly at HE80, with approximately 850–880 Mb/s in the
  validated current-driver runs;
- at HE160 the same client degraded sharply and asymmetrically, including
  approximately 74.7 Mb/s receiver throughput in the most affected direction
  and approximately 401 Mb/s in the reverse direction;
- updating the Windows MT7922 driver improved the HE160 symptom but did not
  remove the large HE80/HE160 gap;
- an independent Android 2x2 HE160 client on the same ASUS 5 GHz radio achieved
  approximately 706 Mb/s in one direction and approximately 671 Mb/s in the
  other, strongly weakening the hypothesis that the ASUS radio is globally
  incapable of useful HE160 throughput;
- high negotiated PHY rate did not guarantee high application throughput;
- Broadcom `wl sta_info` retry-related counters were retained as
  station-associated telemetry and were not equated one-to-one with TCP
  retransmissions.

The router-side 160 MHz enablement experiment was deliberately temporary. The
`bw_switch_160` family was changed together without `nvram commit`, so the
evidence establishes involvement of that mechanism family but does not identify
one individual key as causal or promote the temporary test state into permanent
configuration.

The final fault-domain assessment is intentionally bounded to HE160 behavior in
the tested MT7922 ↔ ASUS/Broadcom combination. The evidence does not assign a
universal defect to MediaTek, Broadcom, ASUS firmware or Windows.

See the [HE160 interoperability case study](docs/wifi6-he160-mt7922-interoperability-case-study.md)
and the [2026-09-26 worklog](docs/worklog/2026-09-26.md).

## 2026-09-25 reference deployment checkpoint

- The router remained on GNUton `3004.388.11_1-gnuton1_tuf`. Both SSD-backed filesystems were mounted read/write, both swap files were active, and `tailscaled`, Unbound, dnsmasq and syslog-ng were running.
- Tailscale reported version `1.102.3`. The router continued to advertise exit-node capability and the project health check confirmed the intended `netfilter-mode=off` ownership model, IPv4/IPv6 managed chains, exit-node runtime prerequisites, printer hardening, DNS policy and resolver health.
- A direct Unbound query on loopback port 53535 returned `NOERROR` with the DNSSEC `AD` flag. The final project health result was `0 failure(s), 0 warning(s)` with `HEALTHCHECK_RC=0`; the bounded kernel/system error scan found no matching OOM, panic, filesystem-I/O, read-only-filesystem or EXT4 error entries.
- Controlled Fedora tests reconfirmed the production LAN classic-DNS policy on the current firmware: one external UDP/53 query increased the managed UDP redirect counter by one packet and one TCP/53 query increased the managed TCP redirect counter by one packet. A direct TCP/853 attempt failed with `Connection refused` while the production DoT reject rule increased by exactly one packet / 60 bytes.
- A UDP/53 query sent through the router's Tailscale address succeeded and increased the managed `EDGE_TS_PREROUTING` UDP redirect counter by one packet. This reconfirms current-firmware interception and resolver health, but is not presented as a full replacement for the 2026-09-22 packet-by-packet AUDIT-03 correlation.
- A new same-day exit-node packet-correlation attempt was not accepted as evidence: the first controlled flow ran while the Fedora client had no exit node selected, and a later router capture attempt could not start because the router shell lacked the expected `timeout` utility. The published 2026-09-23 fixed-flow `tailscale0`/WAN capture remains the authoritative current-firmware AUDIT-02 evidence.
- A later normal-use GeForce NOW Ethernet observation remained stable for approximately one hour with zero application-reported packet loss and stable latency. Toggling the endpoint Zen filter did not produce an observed difference in that window. An attempted Exit Node A/B/A overlay comparison was rejected as symmetric evidence after route verification showed the nominal final A segment still used the exit node.

See the [2026-09-25 worklog](docs/worklog/2026-09-25.md) and [sanitized router checkpoint](evidence/2026-09-25/router-live-checkpoint.md).

## 2026-09-23 reference deployment checkpoint

- Before the project and firmware changes, the operator verified independent, private backup copies and restore dry-runs. The project archive is scoped to selected JFFS/Entware files; separate encrypted backups cover router settings, full JFFS, NVRAM reference data and Tailscale state. These are different recovery layers, not a complete firmware image or a successful restore drill.
- After the firmware upgrade and an operator-initiated same-day reboot, both SSD partitions and swap were available. WPS remained disabled; ports 1900 and 8200 had no listeners. The USB exposure audit and project health check each reported zero failures and warnings. The project health check verified the configured exit-node runtime prerequisites, DNS, managed firewall and core services at that point in time.
- Both authorized Tailscale admin sources retained exact managed HTTPS input and DNAT rules after reboot. From Fedora, router-addressed and separately addressed external UDP/53 lookups answered; the after-reboot probe did not record a NAT redirect-counter delta. Fedora HTTPS using the router's DDNS name over the tailnet returned `HTTP=200` with certificate verification successful (`TLS_VERIFY=0`).
- The operator reported that Android could load and log in to the admin panel over both cellular data and Wi-Fi with Tailscale enabled; the page did not load with Tailscale disabled in either tested condition. The phone browser's certificate indicator and exact packet path were not captured. These observations do not establish a general WAN-side block.
- The distinct unauthorized-tailnet management test was completed later the same day. The unauthorized client remained a functioning Tailscale peer but could not establish TCP/8443; a directional `tailscale0` capture and source-specific temporary counter-only rule correlated exactly five NEW TCP/8443 SYN packets / 260 bytes before the unchanged production deny tail. The temporary instrumentation was removed and the final production health check returned zero failures and warnings.
- The exit-node datapath was then revalidated on GNUton `3004.388.11_1-gnuton1_tuf`. A Fedora client used the ASUS as its active exit node and sent five ICMP requests with fixed identifier `4244` and sequence numbers `1..5`. Simultaneous captures observed the same flow on `tailscale0` before NAT and on `ppp0` after source translation, including the matching replies; both captures recorded 10 packets and zero kernel drops. The client received 5/5 replies with 0% loss, and the final production health check again returned zero failures and warnings. A second post-reboot Android public-IP comparison, current-firmware AUDIT-03 DNS packet correlation, several cold starts and long-term normal-use observation remain outstanding.

The full chronology and claim limits are in [the 2026-09-23 worklog](docs/worklog/2026-09-23.md). Firmware compatibility is scoped in [compatibility and revalidation](docs/compatibility.md); test ownership and outstanding acceptance checks are mapped in [requirements and acceptance](docs/requirements.md).

## Stability observation — closed 2026-09-22

**Observed window:** 2026-09-11 through 2026-09-22.  
**Operating mode:** continuous 24/7 powered operation during the observed window.  
**Original plan:** continue through 2026-09-25; the observation was deliberately closed early to begin the next controlled project phase.

During the observed window the reference router remained unchanged except for read-only validation. At closure, the project health check reported zero failures and zero warnings. Entware/SSD availability, required swap, Tailscale connectivity, project firewall chains, Unbound/DNSSEC and syslog-ng were healthy; the inspected current syslog contained no matching OOM, crash, filesystem-I/O or read-only-filesystem errors.

This supports a bounded claim of successful continuous operation over the exact 2026-09-11 → 2026-09-22 interval. It must not be described as a completed 14-day endurance test or as proof of indefinite long-term stability.

## Security/code audit remediation status

A full repository audit covered code, security, install/rollback, firewall/DNS/Tailscale behaviour, logging, backup/recovery, tests/CI, documentation, evidence/privacy, and portfolio presentation.

| Finding | Status | Current state |
|---|---|---|
| AUDIT-01 — restore apply was not transactional | **CLOSED** | Restore now snapshots affected live paths and rolls back partial apply failures; regression coverage was added and CI passed. |
| AUDIT-02 — exit-node NAT dependency not explicitly validated | **CLOSED / POST-FIRMWARE LIVE REVALIDATED** | The 2026-09-22 correlation established the ownership model, and the 2026-09-23 GNUton `3004.388.11_1-gnuton1_tuf` rerun reconfirmed `ip_forward=1`, the project WAN-forward rule, platform `ppp0` `MASQUERADE`, the established/related return path, and the same fixed-ID ICMP flow on `tailscale0` before NAT and `ppp0` after NAT. See [current-firmware evidence](evidence/2026-09-23/audit-02-post-firmware-exit-node-revalidation.md). |
| AUDIT-03 — Android/Fedora exit-node DNS datapath validation gap | **CLOSED / CURRENT-FIRMWARE FEDORA REVALIDATED** | Controlled live tests on 2026-09-22 validated classic DNS over UDP/TCP 53 from Fedora and Android exit-node clients. On 2026-09-27 the Fedora path was revalidated on GNUton `3004.388.11_1-gnuton1_tuf` after the Unbound 1.26.1 update: unique UDP/TCP queries were captured on `tailscale0`, the managed REDIRECT counters increased by exactly +1/+1, matching loopback traffic was observed to `127.0.0.1:53535`, temporary instrumentation was removed, and the final health check was clean. See [current-firmware DNS evidence](evidence/2026-09-27/audit-03-current-firmware-dns-datapath-revalidation.md). Encrypted DNS remains outside this claim. |
| AUDIT-04 — unnecessary deployment identifiers in Zen evidence | **CLOSED** | Evidence was sanitized while preserving the technical result. |
| AUDIT-05 — Android DNS datapath claim exceeded available evidence | **CLOSED** | README wording was corrected so the historical observation no longer overclaimed the resolver path. The remaining classic-DNS datapath question was subsequently closed by AUDIT-03 live validation on 2026-09-22. |

AUDIT-02 and AUDIT-03 are closed from live evidence on the reference datapath. AUDIT-02 has additionally been revalidated on the 2026-09-23 GNUton firmware for the tested IPv4 ICMP exit-node flow. The Fedora portion of AUDIT-03 was revalidated on 2026-09-27 on GNUton `3004.388.11_1-gnuton1_tuf` after the Unbound 1.26.1 deployment and remains explicitly bounded to classic DNS over UDP/TCP port 53; Android-specific post-reboot behavior and encrypted resolver transports remain separate items.

<a name="current-execution-checkpoint-and-next-actions"></a>

## Historical execution checkpoint and planned actions — 2026-09-28 (superseded)

This checkpoint preserves the plan as of 2026-09-28 and does not define current tasks or authorize resumed work.

The earlier post-firmware validation debt is closed: the exit-node datapath, current-firmware classic DNS, Diversion Large acceptance, repeated clean startup behavior and Android exit-node public-IP behavior all have dated evidence. The main-LAN filtering path was then migrated from Diversion to Pi-hole on 2026-09-28, so Diversion observation is no longer a current action item.

The 2026-09-28 worklog intentionally stopped Grafana work after the first useful GitHub/CI dashboard was validated. The immediate continuation is therefore documentation/observability work rather than a router-policy change:

1. **Finish the Grafana Engineering / CI dashboard:** merged PRs over a bounded recent period, recent repository activity/commits, final layout cleanup and a separate Polystat infrastructure-health overview.
2. **#127 — LAN management / automatic exposure:** verify and, only where justified, restrict normal-LAN WebUI access and audit UPnP/NAT-PMP, Port Trigger, Port Forwarding and DMZ state.
3. **#128 — IPv6 and Wi-Fi security parity evidence:** establish the current IPv6 WAN/LAN/client state plus WPA2/WPA3, PMF/802.11w and guest/client-isolation evidence before any enforcement change.
4. **#108 — finish bounded DNS-analytics gaps:** measure retention/storage behavior, validate rollback/uninstall and correlate the hard-coded external LAN classic-DNS interception path.
6. **#68 — DoH/DoQ bypass assessment:** measure encrypted-DNS bypass paths before designing enforcement.
7. **#129 — Pi-hole-aware disaster-recovery refresh:** extend the validated recovery mechanics to Pi-hole/FTL, dedicated listener/alias, Gravity, DHCP/reverse DNS and Pi-hole -> Unbound reconstruction.

Keep new live evidence minimized and sanitized, and treat every router change as planned maintenance with a current backup, rollback path and affected live revalidation.

## Evidence and privacy boundary

Raw operational evidence remains private when it contains deployment-specific identifiers. Repository evidence must not expose credentials, tokens, private keys, real Tailscale addresses or node identifiers, WAN identifiers, device MAC addresses, private hostnames, resolver account identifiers, exact storage UUIDs/PARTUUIDs, or other unnecessary infrastructure identifiers.

Published evidence should contain only the minimum sanitized information required to reproduce or support the technical conclusion.


## Fedora Disaster Recovery validation

On 2026-09-18, the Fedora recovery set was validated in a clean-room VMware test VM.

**Result: PASS.** The restored Fedora installation booted successfully from the recovered virtual NVMe disk to the graphical desktop after the recovery ISO was detached.

Post-restore validation confirmed:

- `/`, `/home`, `/boot`, and `/boot/efi` mounted from the recovered target layout;
- the recovered user environment and project files were present;
- `systemctl --failed` contained only the known VM-specific `mcelog.service` exception;
- the initial `/boot` SELinux labeling problem was identified as `unlabeled_t`;
- `restorecon -RFv /boot` restored the expected Fedora `boot_t` labels;
- a subsequent boot-level error scan showed no new `boot`, `logind`, SELinux denial, or related errors.

The clean-room restore also established three explicit recovery requirements: adapt `/boot` UUID references in `/etc/fstab` and Fedora EFI/GRUB configuration when the target partition identity differs, and relabel `/boot` with `restorecon` after restore.

Detailed sanitized evidence: `docs/FEDORA-DR-RESTORE-VALIDATION-2026-09-18.md`.

Raw recovery evidence remains private and is not published with deployment-specific UUIDs or other infrastructure identifiers.

## 2026-09-18 repository validation update

The Fedora clean-room restore findings have been converted into a guarded recovery finalization helper (`scripts/fedora-dr-restore.sh`) with dry-run/apply modes, configuration-file rollback protection, `/boot` UUID adaptation, GRUB UUID correction, SELinux relabeling via `restorecon`, and explicit refusal of unsafe or missing target mounts. It is intentionally not described as a complete bare-metal restore engine. A focused regression test is integrated into CI. GitHub Actions run #462 completed successfully after correcting the test invocation. The router reference state was not modified by this work.

GitHub Actions run #474 completed successfully after the remediation batch. The workflow now executes the previously unwired recovery, firewall/configuration, evidence-collector, and log-retention tests directly, in addition to the existing focused validation steps.

## LAN DNS-over-TLS (DoT/853) control — LIVE VALIDATED

A controlled Fedora A/B/A test on 2026-09-22 first confirmed that direct DNS-over-TLS was a real bypass of the classic port-53 enforcement on the tested IPv4 LAN path.

Baseline: Fedora routed `8.8.8.8` through the normal LAN gateway and successfully established TLS 1.3 to `8.8.8.8:853` with a verified `dns.google` certificate.

Prototype block: a temporary `EDGE_LAN_DOT_TEST` FORWARD chain on `br0` rejected TCP/853 with `tcp-reset`. The client received `Connection refused`, the router rule recorded `1 packet / 60 bytes`, and rollback restored successful TLS/853 connectivity.

The production implementation from PR #58 was then deployed to the reference router with `EDGE_BLOCK_LAN_DOT=1`. The deployed scripts matched the repository revisions:

```text
firewall-start SHA-256: 3b51ab285605d379c28552853331921f4f2afa58562e97772866ec243ff60667
healthcheck.sh SHA-256: e1b9436a8aed5e7f16e725c0769e3f6275198ca1e6f7ed1d8d51ef504304045d
```

The live health check reported `0 failure(s), 0 warning(s)` and `HEALTHCHECK_RC=0`, including PASS results for the single LAN DoT FORWARD jump, parent ordering before platform FORWARD rules, and the exact TCP/853 blocking policy.

A subsequent Fedora production test, with `8.8.8.8` routed through `192.168.50.1` over the LAN, failed with `Connection refused`. The managed production `EDGE_LAN_DOT_FORWARD` rule simultaneously recorded `1 packet / 60 bytes`, tying the client failure to the deployed TCP/853 reject policy.

The claim is deliberately limited to direct IPv4 DoT on TCP/853. It does not control DoH/HTTPS, DoQ/QUIC, VPN-carried DNS, IPv6 resolver paths, or application-specific encrypted DNS.

Sanitized evidence: `evidence/2026-09-22/dot-853-block-production-validation.md`.

## LAN classic-DNS enforcement — LIVE VALIDATED

A controlled temporary test on 2026-09-22 first validated the LAN classic-DNS interception mechanism on the reference path. Fedora was confirmed to route `8.8.8.8` through the LAN gateway rather than through the Tailscale exit node. A temporary `br0` NAT chain intercepted controlled UDP/53 and TCP/53 queries addressed to `8.8.8.8`, while DNS already addressed to the router followed the explicit router-return rule. The temporary chain was removed after the prototype.

The production implementation was then merged through PR #57 as opt-in `EDGE_ENFORCE_LAN_DNS`, using the dedicated managed `EDGE_LAN_DNS_PREROUTING` chain plus health-check and regression coverage. The example remains disabled by default, but the reference router was explicitly enabled and deployed under controlled maintenance.

The deployed production files matched the tested repository revisions:

```text
firewall-start SHA-256: ae7f1e5794cbbcf6e1e9fc828bba1cdabe43a021ca518d6466cc44bec5997d6a
healthcheck.sh SHA-256: ba78afe34ba27b582d6bbeb399d97e89e51f6199d11220805bbe2a71d791a9a1
```

The live health check reported `0 failure(s), 0 warning(s)` and `HEALTHCHECK_RC=0`, including explicit PASS results for the LAN DNS parent jump and managed chain policy. A subsequent Fedora validation, with `8.8.8.8` routed through `192.168.50.1` over the LAN rather than Tailscale, increased the production `EDGE_LAN_DNS_PREROUTING` external redirect counters to 6 UDP packets / 480 bytes and 6 TCP packets / 360 bytes.

The scope is deliberately limited to classic IPv4 TCP/UDP port 53. DoH, DoT, DoQ, VPN-carried DNS, IPv6 resolver paths, and application-specific encrypted DNS remain separate controls/limitations.

Sanitized evidence: `evidence/2026-09-22/lan-dns-enforcement-production-validation.md`.

## DNS filtering validation — 2026-09-22

A controlled Diversion comparison was completed after the unchanged-state observation closed.

Tested states:

```text
A. Standard + snbAdSupport=yes
B. Standard + snbAdSupport=no
C. Large + snbAdSupport=no
```

Disabling SNBForums ad support removed a hard-coded exception that allowed `pagead2.googlesyndication.com` to bypass a broader `googlesyndication.com` block. The Android LTE/5G Tailscale exit-node classic-DNS path was re-checked after the change and remained healthy.

The Large profile materially broadened DNS blocking, but visible advertising still remained on representative real-world sites even while many observed advertising/RTB hostnames returned `NXDOMAIN` from the Android client. One focused denylist experiment for `sdk-videoplayer.optad360.info` also did not remove the observed advertising by itself.

Historical 2026-09-22 post-test filtering state:

```text
Diversion: enabled
profile: Large
snbAdSupport=no
focused denylist entry: sdk-videoplayer.optad360.info
```

The historical Diversion result established that DNS filtering is useful for broad network-wide domain suppression but is not equivalent to complete browser-content or in-app advertising removal. That conclusion still applies after the 2026-09-28 Pi-hole adoption: Pi-hole is now the active main-LAN filtering/visibility layer, but it is not a guarantee of perfect ad removal or complete client visibility.

Sanitized evidence: `evidence/2026-09-22/diversion-ad-blocking-validation.md`.

<a name="current-decision"></a>

## Historical decision — 2026-09-28

As of 2026-09-28, the reference router runs GNUton `3004.388.11_1-gnuton1_tuf` with Unbound 1.26.1 and Pi-hole adopted for the main-LAN DHCP DNS-filtering path. Diversion and uiDivStats are no longer active; ASUS DNS Privacy/Stubby is disabled; stale NextDNS hook logic is removed. The final reboot validated both swap files, Tailscale, Pi-hole, Unbound, main-LAN DHCP DNS, blocking, DNSSEC negative behavior and active-lease reverse DNS.

The source-controlled issue #108 Fedora collector, local Alloy/Loki ingestion and the Grafana DNS dashboard are live-validated. A controlled Fedora reboot also returned the complete path automatically; the post-reboot collector integrity check remained duplicate-free and a final seven-day equality check matched 12,183 source events to 12,183 Loki events. A later controlled two-client test distinguished two separate main-LAN clients in the Pi-hole-visible dataset. The same test confirmed that a Windows classic-DNS query carried over Tailscale is visible on `tailscale0` but absent from Pi-hole history, matching the documented Tailscale -> dnsmasq -> Unbound coverage boundary. The remaining classic-DNS correlation target is the hard-coded external LAN interception path; encrypted-DNS assessment continues separately under #68. Any decision to route those interception paths through Pi-hole remains a later datapath change with its own rollback and live validation. Public evidence remains sanitized and deployment-specific identifiers stay private.

## Historical Issue #235 evidence — 2026-10-19–20 (reconciled 2026-11-26)

The dated [October 19 evidence](evidence/2026-10-19/issue-235-dns-guard-root-cron-trust-and-rollback.md) records bounded read-only metadata and source-hash checks plus a disposable Fedora rollback rehearsal, not live owner repair. October 20 V2.0–V2.12 findings include expected-red interruption and FD/name races, separate approval-scope design, at-read-time local recovery-copy verification and pinned GNUton source analysis. V2.9 found both primary copies on the same filesystem; no independent off-host recovery or production firmware binary attestation was established. The operator deferred additional backup work at that checkpoint. [Full historical register](evidence/README.md#historical-issue-235-evidence--2026-10-1920-reconciled-2026-11-26). No new runtime evidence; privileged execution and deployment remain HOLD. See the [8 December closeout](docs/operations/issue235-closeout-2026-12-08.md) for the current Issue #235 status.
