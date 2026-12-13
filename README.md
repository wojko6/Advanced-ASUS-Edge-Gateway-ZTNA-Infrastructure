# Advanced ASUS Edge Gateway & Zero-Trust Lab

[![Validation suite](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/actions/workflows/shellcheck.yml/badge.svg?branch=main)](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/actions/workflows/shellcheck.yml)

> **Documentation navigation:** [Canonical entry-point map and current PR status snapshot](docs/DOCUMENTATION-MAP.md) (navigation refreshed for the December 8 source checkpoint; no new live validation). Historical sections below preserve their originally reported test scopes.
>
> **First time here?** Begin with the **[15–20-minute guided tour](docs/START-HERE.md)** or **[Zacznij tutaj — po polsku](docs/pl/START-HERE.md)**. These reading routes explain what to open first, what to skip, and how to distinguish tested production state from plans or lab-only work. **No installation required.**

## Current state at a glance — documentation review 2026-12-08

**2026-12-08 source/documentation checkpoint (not deployment):** [DUFS #4](https://github.com/wojko6/dufs/pull/4) and [SSD #245](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/245) were merged; [documentation #270](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/270) records the operator decision and residual risk. Issue #235 remains open and DEPLOYMENT_GATE=HOLD. No new router runtime acceptance is claimed. See [PROJECT-STATUS](PROJECT-STATUS.md) and [December closeout](docs/operations/issue235-closeout-2026-12-08.md). The November runtime checkpoints below retain their original dates.

| Area | Latest dated evidence / boundary |
| --- | --- |
| Gateway | ASUS TUF-AX5400 / Asuswrt-Merlin; [Nov 26 read-only checkpoint](docs/worklog/2026-11-26.md), no new runtime test in this review |
| DNS | Pi-hole and Unbound; loopback A/AAAA reported PASS Nov 26, forwarding and failover not revalidated |
| Remote access | Tailscale 1.104.7; bounded Nov 17 post-reboot evidence, see [PROJECT-STATUS](PROJECT-STATUS.md) |
| Logging | syslog-ng 4.13.0-1 upgrade Nov 20; one Loki/Grafana smoke test, rollback/replay/reboot/soak/full mTLS unverified |
| Recovery | [Recovery index](docs/disaster-recovery-index.md); outstanding [#129](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/129), no DR gate promotion |
| Security / development | [#235](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/235) privilege audit, [#285](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/285) isolated NAT cleanup, HCC/agent gates HOLD |

**Reading route:** [15–20 minute tour](docs/START-HERE.md) → [current status](PROJECT-STATUS.md) → [documentation map](docs/DOCUMENTATION-MAP.md). Historical updates below are dated evidence, not the current configuration inventory. This table is a finding aid based on existing records, not a fresh host audit.

## Dated engineering highlights

**2026-11-20 ASUS syslog-ng production update (operator-reported):** Fedora 45 cross-built Entware **syslog-ng 4.13.0-1** for ARMv7, followed by an attended **4.12.0-3 → 4.13.0-1** ASUS TUF-AX5400 upgrade. Installed/executable versions and supervisor/worker processes passed; the custom configuration was preserved and one router-generated log appeared in Fedora/Loki/Grafana. Prior IPK, backups and stopped-state reliable queue snapshot retained. **Rollback, queue replay, reboot, full mTLS regression and long soak were not tested.** Later documentation supersedes *latest router change* dating in the historical paragraphs below, not their original evidence. [Nov 20 worklog](docs/worklog/2026-11-20.md) · [operations](docs/operations/syslog-ng-4.13.0-production-upgrade-2026-11-20.md). Other HOLD gates remain unchanged.

**2026-11-15 source reconciliation (documentation only, not a new runtime test):** the Nov 9 Fedora 44 monitoring snapshot below is **historical**. A separate [Nov 10 Fedora workstation worklog](https://github.com/wojko6/fedora-workstation-setup/blob/main/docs/WORKLOG-2026-11-10.md) reports physical **Fedora 45 / KDE Plasma 6.8.2 / NVIDIA 620.70.06** acceptance with clean-room restore still HOLD. The [Nov 6 supervised Qwen/Loki worklog](docs/worklog/2026-11-06.md) was published in merged [#370](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/370), and the [Nov 13 security/recovery follow-up register](docs/audits/2026-11-13-codex-engineering-followup-register.md) in merged [#372](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/372). These are **source/doc changes only**; latest documented operator-reported **ASUS production repair remains Nov 2** and unresolved HCC/agent/security/restore gates stay HOLD. [Reconciliation](docs/audits/2026-11-15-documentation-consistency.md).

**2026-11-09 Fedora monitoring checkpoint (operator-reported, no ASUS change):** manual Fedora 44 maintenance kept NVIDIA 610.57.04 and passed the external-monitor resume test; VictoriaMetrics separately advanced **v1.155.0 → v1.156.0**, with SHA256-verified release archive, local snapshot/stopped-service backup and **7/7 successful scrapes**. This is not `probe_success` or off-host DR proof. Fedora 45, unattended installation and the `libheif` dependency mismatch remain on HOLD. [Worklog](docs/worklog/2026-11-09.md) · [evidence](evidence/2026-11-09/fedora-victoriametrics-v1.156.0-live-upgrade.md).

**2026-11-04 separate workstation checkpoints (not an ASUS deployment):** [sanitized dated worklog](docs/worklog/2026-11-04.md) records OpenCore/Sonoma trials with Recovery not reached, a separately approved change only on a test USB, and read-only Fedora 45/NVIDIA 620 package preflight. **B9 was not run; Fedora upgrade and macOS installer gates remain HOLD.** Documentation publication [#366/#367](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/367) does not change the router or workstation.

**2026-11-05 local Qwen GUI follow-up (operator-reported, docs published in merged [#369](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/369)):** the separate Fedora/KDE supervised prototype reached **v0.12.29**. Bounded KWin/WindowsRunner aggregates, multi-turn diagnostic prompts, fixed DNS and two-target HTTPS checks, monitoring cards and uniform execution-versus-health labels were tested in limited scopes. The operator confirmed browser workflows, and the developer-reported latest suite was **338/338 offline PASS**, not CI/security certification. Intermittent Loki ingester readiness 503 remains unexplained; Grafana manifest-watcher warnings do not establish dashboard-search failure. **No GUI source is committed here, no ASUS production change and no agent deployment approval; `DEPLOYMENT_GATE=HOLD`.** [Nov 5 worklog](docs/worklog/2026-11-05.md) · [GUI safety boundary](docs/design/local-qwen-supervised-gui-2026-11-03.md).

**2026-11-03 local Qwen workstation GUI (operator-reported, NOT an ASUS deployment):** a separate Fedora KDE prototype through v0.10.1 performed bounded auto-reads/app launches and consent-gated file changes. The GUI code is **not** published or CI-audited here; the separate C.63 agent/HCC production deployment remains **HOLD**. [Dated worklog](docs/worklog/2026-11-03.md) · [Safety boundary](docs/design/local-qwen-supervised-gui-2026-11-03.md).

A reproducible Home/SMB security-edge lab for the ASUS TUF-AX5400. The current reference deployment combines Asuswrt-Merlin, Entware, Tailscale, Pi-hole, Unbound, syslog-ng, off-router observability, and a least-privilege firewall policy.

This is an **enterprise-style lab**, not an enterprise-grade appliance. It has no high availability, redundant WAN, native VLAN microsegmentation, or vendor support.

**HCC monitoring update (2026-10-27; operator-validated lab, NOT deployed):** [Draft PR #318](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/318) added a third *source-scoped* router-DNS Blackbox tile to the V0.3 lab. The operator's historical raw VictoriaMetrics read and seven-metric consistency check under [#319](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/319) found **113 samples per metric and two bounded DNS Guard LOCAL→BOOTSTRAP→LOCAL observations**. [V0.5 Draft PR #323](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/323) displayed this **fixed 27 October ARCHIVE (not live/rolling)** by manual click, alongside three existing LIVE source tiles and opt-in DEMO; browser smoke and one cross-site **HTTP 403** passed. GitHub HCC source tests **113/113 Python + 44/44 Node** and both workflows passed. **Current source-state correction (verified 2026-11-03):** #318, #320, #322 and #323 are **merged**; #321 is still **OPEN / DRAFT**. This paragraph describes the bounded October 27 laboratory checkpoint; source merges do **not** imply an HCC persistent deployment; no HCC autostart, Grafana/Email/Telegram notification or ASUS deployment was performed. **`DEPLOYMENT_GATE=HOLD`.** [October 27 dated worklog](docs/worklog/2026-10-27.md).

**Fedora Homelab Control Center (2026-10-26; manual lab, not a production service):** merged [#312](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/312) and [#313](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/313) introduce a V0.3 loopback-only, read-only UI with two **real telemetry panels** (VictoriaMetrics scrape-target aggregate and DNS Guard reported mode); the remaining fictional service/incident/recovery widgets are hidden until explicit **DEMO opt-in**. Operator-reported bounded HTTPS checks returned 7/7 scrape targets, DNS Guard `LOCAL`/watchdog present/break-glass inactive, and one cross-site request rejected with HTTP 403. These results do **not** establish end-to-end DNS query success, all-service health, app autostart, remote access or production readiness. **`DEPLOYMENT_GATE=HOLD`.** [Lab overview](experiments/fedora/homelab-control-center-v0.1/README.md) and [V0.3 acceptance limits](experiments/fedora/homelab-control-center-v0.1/V0.3-DNS-GUARD-PREFLIGHT.md).

**Current reference Tailscale runtime (operator-reported, 2026-10-28):** the reference ASUS was explicitly upgraded to locally built stable ARMv7 **1.104.4**, with paired-binary provenance, controlled restart, active daemon identity and a project healthcheck reporting **0 failures / 0 warnings**. Fedora reached stable **1.104.4**; a **separately signed Android Lab 1.105.135** retained the experimental DNS patch and passed the tested Pi-hole/Gravity and LTE/5G IPv4 ASUS exit-node paths. These are bounded operator observations, **not** a router cold-boot, long-soak, IPv6, rollback drill or Android development-Core security certification. Earlier ASUS 1.104.2 (2026-10-21), 1.103.375 and 1.102.3 remain historical baselines. [Published October 28 worklog](docs/worklog/2026-10-28.md) · [merged documentation PR #326](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/326).

**Platform direction (decision 2026-10-12):** the ASUS TUF-AX5400 **remains the production gateway**; the previously planned RT-BE88U purchase/migration is **cancelled**, not deferred as an active target. We are bringing the existing ASUS CORE toward an evidence-backed v1.0. **OPNsense/x86 is a possible replacement only in an unspecified future**, with an optional isolated Windows 11 virtual lab and **no current production migration or hardware purchase**. See the [2026-10-12 platform decision](docs/architecture/platform-direction-2026-10-12.md). Historical RT-BE88U benchmark plans and dated records are not current purchase plans.

**Later Flint 4 architecture study (2026-10-15; conditional, not purchased):** [Flint 4 + ASUS services-node design v2.0](docs/architecture/Flint4-ASUS-Future-Architecture-2026-10-15.md) proposes **GL.iNet Flint 4 (GL-BE14000)** as a single WAN/firewall/Wi-Fi 7/VLAN/DHCP gateway, retaining the existing **TUF-AX5400** as a Wi-Fi-off/DHCP-off Pi-hole, Unbound, RouterCloud, Entware and SSD services node. A managed switch is **optional** for the initial topology. Independent Flint-side DNS fallback and VLAN enforcement are **not implemented or accepted**; [#212](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/212) remains **PAUSED**. No purchase, cutover or production change is approved, and this design is **not a prerequisite for CORE v1.0**. See the [future-architecture PDF v2.0](docs/architecture/ASUS-Edge-Gateway-Future-Flint4-ASUS-2026-10-15-v2.0.pdf) and [current status](PROJECT-STATUS.md).

**Unbound production resolution (2026-10-24):** The first authorized five-package upgrade to Unbound `1.26.2-1` failed at runtime: automatic DNSSEC trust-anchor sibling-file creation was denied inside the chroot. Package rollback to `1.26.1-1` alone did not restore DNS; a dedicated service-owned `dnssec-auto` directory and narrowed active-anchor path recovered the resolver. Independent Fedora lab reproductions showed package-driven directory-metadata normalization with both old and new IPKs, while full-dependency ARMv7/QEMU V6–V9 tests subsequently passed runtime, DNSSEC, synthetic iterative DS/DNSKEY chain and RFC 5011 ADDPEND persistence checks. **A separate, controlled R2 deployment later that day succeeded:** all five production packages report **`1.26.2-1`**, D1/D2 PASS, valid DNSSEC AD and bogus SERVFAIL directly over **UDP and TCP**, router dnsmasq/Pi-hole client DNS PASS. **R2 D1/D2 did not test failover.** A subsequent read-only incident-log review confirmed **unplanned** DNS Guard router-system WAN fail-open/failback (10:25/11:08) during the earlier failed attempt. Controlled fault injection, uninterrupted LAN/Tailscale client DNS continuity, power-loss cold boot, long soak and RFC 5011 real 30-day KSK promotion remain untested. **A later actual ASUS reboot** passed bounded 1.26.2 package, DNSSEC (UDP/TCP), service and client-path checks; it also exposed a separate RFC 5011 `root.key` file mode of `0666` within a restricted `0700` parent. Proposed hardening under [#298](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/298) and Manager/PID compatibility under [#299](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/299) remain **HOLD**, with no production fix deployed. [Read the monitoring and alert-delivery case study](docs/case-studies/dns-guard-grafana-alert-delivery-dns-failure-2026-10-24.md). See the [October 24 worklog](docs/worklog/2026-10-24.md), [incident case study](docs/case-studies/unbound-dnssec-autotrust-opkg-incident-2026-10-24.md) and [R2 production acceptance](docs/operations/unbound-1.26.2-production-deployment-2026-10-24.md).

**Unbound release checkpoint (2026-10-23; historical, Fedora-only):** Five ARMv7 `1.26.2-1` build artifacts had passed then-bounded QEMU/IPK trials, while production was still `1.26.1-1`; direct cryptographic iterative recursion and production deployment were **not yet proven on October 23**. These were valid historical limits and were superseded by the separately documented October 24 laboratory and R2 production outcomes. [Read the dated historical readiness note](docs/operations/unbound-1.26.2-armv7-release-readiness-2026-10-23.md).

**Production maintenance boundaries (last broad live gate 2026-10-09):** DNS Guard v3.2 was production-validated within the separate [2026-10-08 break-glass/power-cycle gate](docs/dns-guard-v3.2-recovery-audit-live-validation.md); the existing reference router then passed a [controlled 2026-10-09 Pi-hole-aware reboot](evidence/2026-10-09/issue-129-pihole-dr-reboot-persistence.md), **not** a clean-device restoration. At that earlier 2026-10-09 checkpoint self-built Unbound `1.26.1-1` was current (superseded by 2026-10-24 R2 `1.26.2-1`); [PR #202](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/202) is an **open draft, workstation-only reproducibility/recovery candidate**, not an upgrade. [Issue #200](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/200) is **closed** after an operator-provided 698-entry permission audit, retained Pi-hole owner exception, zero group/world-writable entries, and merged [isolated regression PR #209](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/209) (8/8 CI). No live emergency rollback is claimed. The Pi-hole-aware **full Disaster Recovery [#129](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/129) remains OPEN**. See [current status](PROJECT-STATUS.md), [9 October worklog](docs/worklog/2026-10-09.md) and [#200 final evidence](evidence/2026-10-09/issue-200-final-permissions-acceptance.md).

**2026-10-13 DNS client continuity decision — PAUSED pending independent hardware:** [Issue #212](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/212) is open for tracking only, with no active development, hardware purchase or client pilot authorized. **PR #227 is merged** (2026-10-13; research evidence only, not production acceptance). Fedora RC13J v0.41 achieved synthetic UDP/TCP private-sidecar transport acceptance **with an open direct-gateway bypass**; read-only ASUS v0.42 Linux 4.1.52 did not establish `NET_NS`/`VETH`/TPROXY support. Neither result authorizes production DNS client failover, new kernel nor a live pilot. Source notes: [merged PR #227](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/227) and [Issue #212](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/212).

**Benchmark plan (2026-10-13):** retain the existing TUF-AX5400 as a measurable baseline and use the [platform-neutral ASUS/OPNsense methodology](docs/benchmarks/asus-opnsense-comparison-methodology.md) only if independently provisioned x86 OPNsense hardware becomes available. No hardware, OPNsense deployment or benchmark results are asserted.

**2026-10-10 documentation checkpoint — off-router DNS design, NOT a rollout:** [Client DNS continuity #212](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/212) recorded Fedora RC1–RC12 lab gates, read-only firmware/lifecycle review, RC13 process-name controls, RC13b synthetic SmartDNS/dnsmasq parity and RC13c DNSSEC **cryptographic fixture PASS**. The full DNSSEC resolver test, actual ASUS ARMv7 implementation and client failover remain **PENDING / NOT DEPLOYED**. Current DNS Guard v3.2 protects the router-system resolver; it does not automatically make Pi-hole DHCP clients resilient to FTL outage. A separate read-only verification confirmed **latest-reboot persistence** of the optional JFFS BusyBox 1.36.1, but a blank-router DR test and utility removal rollback are still open. See the [10 October worklog](docs/worklog/2026-10-10.md), [DNS lab evidence](evidence/2026-10-10/issue-212-client-dns-failover-lab.md) and [BusyBox follow-up](evidence/2026-10-10/issue-129-custom-busybox-reboot-persistence.md). No changes to running ASUS DNS/firewall/services were made by the documented #212 tests or this docs update.

**Issue #235 (2026-12-08):** DUFS #4 and SSD #245 were merged as source changes and remain undeployed. The operator accepted the residual ownership risk for `services-start` and DNS Guard v3.2 (#351). Both ownership issues remain unfixed. Issue #235 remains open and `DEPLOYMENT_GATE=HOLD`. [Closeout and remaining deployment gates](docs/operations/issue235-closeout-2026-12-08.md).

**Historical Issue #235 security update (2026-10-16; off-router research):** experimental [Native SSD Trust Helper v1](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/tree/security/issue235-native-ssd-trust-v1-lab-20261016) was published on a separate branch with successful CI. Operator-reported ARMv7 Cortex-A7/QEMU tests include a static ELF32 build, synthetic snapshot `RC=2/HOLD`, invalid-input rejection `RC=3`, and a **12/12 negative matrix**; **no live ASUS execution, UUID authentication, fchmod, hook installation, or boot persistence** is implied. Both SSD mount roots were observed `0777` after mount/reboot on 2026-10-15; the firmware source shows a mount-time mode reset. At that checkpoint, Issue #235 was open, [PR #245](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/245) was draft and uninstalled, and the production gate was HOLD. See [current status](PROJECT-STATUS.md) and [16 October public worklog](docs/worklog/2026-10-16.md). Separate [#254 large-file transfer work](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/254) is BACKLOG only.

## Recovery documentation

Start with the [Disaster Recovery navigation index](docs/disaster-recovery-index.md) for the **current** backup coverage, canonical English/Polish runbooks, dated test evidence and unresolved acceptance gates. On 2026-10-09 the project verified **65 exact-version Pi-hole/Entware IPKs** and performed a genuine **offline `opkg` installation in a disposable ARMv7 container** ([sanitized evidence](evidence/2026-10-09/issue-129-offline-pihole-opkg-cleanroom.md)). That result is **not** a blank-router restore or a production deployment; #129 remains open.

## Portfolio highlights

- Built a consumer-router security edge with Tailscale identity, project-owned default-deny firewall chains, and explicit router/LAN allowlists.
- Integrated dnsmasq with local Unbound on loopback:53535 and validated DNSSEC with the AD flag after controlled reboots.
- Migrated main-LAN DNS filtering from Diversion to an on-router Pi-hole/FTL listener while preserving Unbound, firmware DHCP/local naming, rollback evidence and reboot recovery.
- Built a privacy-bounded Pi-hole DNS analytics pipeline on Fedora using a crash-safe collector, Alloy, Loki and Grafana; live tests covered reboot recovery, two-client attribution and an evidence-backed Tailscale visibility gap.
- Added a project-native read-only Edge Gateway WebUI and an eight-resource, version-pinned Polish ASUS/GNUton localization overlay with exact-hash validation and reboot persistence.
- Added install, backup, restore, uninstall, health-check, evidence-collection, WAN-event recovery, and rollback workflows.
- Migrated the persistent Entware environment from USB flash storage to SSD, restored swap-backed service startup, and directly validated SSD mounts, swap activation, Tailscale, Unbound, and resolver configuration after the controlled reboot.
- Extended validation into latency-sensitive cloud workloads: compared GeForce NOW over Gigabit Ethernet and Wi-Fi 6, and analyzed an Xbox Cloud Gaming session with browser-native WebRTC RTP, jitter, ICE RTT, frame-delivery, bitrate, and decoder telemetry.
- Isolated a Wi-Fi 6 HE160 interoperability problem by comparing HE80/HE160 on a MediaTek MT7922, repeating the matrix across two Windows drivers, and using an independent Android 2x2 HE160 client to separate AP-wide capability from client/pair-specific behavior.
- Shipped RouterCloud on the dedicated LAN/Tailscale-only HTTPS service with custom login/session auth, production-tested password recovery, branded Polish Metro UI, AJAX sorting and live search, recent files and persistent favorites, safe rename/delete/edit workflows, WebDAV desktop integration, server-side ZIP downloads for checkbox-selected files/folders, and independent versioned encrypted backups while keeping generic `allow-delete: false`.
- Expanded the off-router Grafana catalog to **15 source-controlled rules** (five infrastructure; one sustained DNS Guard fail-open; five new PR #197 recovery checks; four RouterCloud). All configure the existing e-mail receiver. The five new DNS Guard UIDs were verified loaded, not individually firing/e-mail-tested. A separate 2026-10-12 **synthetic temporary Grafana rule** proved `Firing` and `Resolved` notifications to both Gmail and Telegram; the rule was removed and 15 remained (operator-confirmed). This does **not** prove each individual DNS Guard rule or provisioning reload, grouping or anti-flap.
- Performed a multi-vantage port-exposure audit across LAN, Tailscale, Fedora and a verified LTE/5G WAN path, including positive/negative identity tests and explicit invalidation of misleading results when routing did not match the intended trust boundary.
- Captured sanitized live evidence instead of presenting expected behavior as observed results.

## Architecture

The current reference architecture is documented as a source-controlled network-design set instead of one canonical raster image. Start with the [Network Design Documentation Index](docs/network-design.md).

Core architecture documents now include:

- [Architecture PDF — 2026-10-15, v1.2](docs/architecture/ASUS-Edge-Gateway-Architecture-2026-10-15-v1.2.pdf) — latest published production-reference architecture PDF (published 2026-10-16); per-topic Markdown and dated evidence remain authoritative.
- [Architecture PDF — 2026-10-13, v1.1](docs/architecture/ASUS-Edge-Gateway-Architecture-2026-10-13-v1.1.pdf) — historical dated architecture publication.
- [Architecture PDF — 2026-10-08 (historical)](docs/architecture/ASUS-Edge-Gateway-Architecture-2026-10-08.pdf) — preserved as the original point-in-time portfolio snapshot.

- [Historical technical architecture overview — 2026-10-08](docs/architecture/ASUS-Edge-Gateway-Architecture-2026-10-08.md) — dated snapshot; detailed architecture documents remain canonical.
- [Physical Topology](docs/architecture/physical-topology.md)
- [High-Level Architecture / Trust Boundaries](docs/architecture/high-level-trust-boundaries.md)
- [Addressing and Trust-Zone Plan](docs/architecture/addressing-and-zones.md)
- [DNS Enforcement Flow](docs/architecture/dns-enforcement-flow.md)
- [Tailscale Management + Exit-Node Flow](docs/architecture/tailscale-management-exit-node-flow.md)
- [Boot & Service Dependency Flow](docs/architecture/boot-service-dependency-flow.md)
- [Availability / Redundancy / SPOF](docs/architecture/availability-and-redundancy.md)
- [L2 and Network-Access Security Applicability](docs/architecture/l2-security-applicability.md)

**Separate future architecture — design only, NOT the deployed reference:** [Flint 4 + ASUS services-node v2.0](docs/architecture/Flint4-ASUS-Future-Architecture-2026-10-15.md) ([companion PDF](docs/architecture/ASUS-Edge-Gateway-Future-Flint4-ASUS-2026-10-15-v2.0.pdf)). The production-reference diagram and dated validation above remain authoritative for the current router.

The previous `docs/images/Architecture.png` is retained only as a historical/illustrative artifact and is no longer the source of truth.

Remote access is enforced through Tailscale policy plus project-owned local firewall controls:

1. Tailscale Grants authorize identities and groups.
2. Managed iptables chains restrict router services and selected LAN destinations/ports.
3. Exit-node forwarding is currently constrained by the managed Tailscale ingress chain and detected WAN egress, but the router-local exit-node rule is not yet source-scoped; issue #176 tracks the additional local source allowlist.

Current-firmware validation is tied to dated evidence rather than inferred from the diagrams. AUDIT-02 exit-node forwarding/NAT ownership was revalidated on GNUton 388.11 on 2026-09-23, and AUDIT-03 classic IPv4 UDP/TCP port-53 packet correlation was revalidated on the same reference firmware on 2026-09-27. DoH/HTTPS 443, DoQ/QUIC, VPN-carried DNS, application-specific encrypted DNS and IPv6 resolver paths remain outside any universal DNS-enforcement claim.

See the [network design index](docs/network-design.md), [architecture](docs/architecture.md), [swap and memory reliability](docs/swap-and-memory-reliability.md), [firewall policy](docs/firewall-policy.md), [security limitations](docs/security.md), and the [requirements and acceptance map](docs/requirements.md) for the detailed design, test methods and current validation limits.

The current RouterCloud browser/service state is recorded in the [2026-10-03 production checkpoint](docs/routercloud-production-checkpoint-2026-10-03.md), with bounded UI observations in the [same-day production validation](evidence/2026-10-03/routercloud-ui-production-validation.md) and the separate [password-recovery E2E validation](evidence/2026-10-03/routercloud-password-recovery-production-validation.md). The [2026-10-02 Metro checkpoint](docs/routercloud-metro-production-checkpoint-2026-10-02.md) remains as the historical baseline for the first Metro/WebDAV phase.

The 2026-10-07 RouterCloud increment introduced four Grafana rules for backup failure/staleness and maintenance failure/staleness. The live `routercloud_backup_bad` path was fault-tested through `Firing` and recovery while the real backup state was restored afterward. See [monitoring](monitoring/README.md), [RouterCloud versioned backup](docs/routercloud-versioned-backup.md), and the [sanitized alerting validation](evidence/2026-10-07/grafana-routercloud-alerting-live-validation.md).

**DNS Guard v3.2:** [PR #197](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/197) merged on 2026-10-08 after fresh CI 4/4 PASS. Bounded manual break-glass ON/OFF and a real power-cycle with Entware available passed; the watchdog was scheduled before Entware mounted and the router automatically returned from bootstrap WAN DNS to Pi-hole. Final healthcheck: 0 failures / 0 warnings. Cold boot **without** mountable Entware and deliberate simultaneous local/bootstrap DNS faults were not tested. See [v3.2 production validation](docs/dns-guard-v3.2-recovery-audit-live-validation.md).

## Key controls

- Project-owned Tailscale ingress chains are evaluated before competing parent rules and terminate in unconditional `DROP` for traffic arriving on `tailscale0` unless an explicit allow rule matches.
- Idempotent project-owned chains with duplicate jump removal.
- Device allowlist for router management and host/port allowlists for LAN access.
- Fail-closed IPv6 guards until an equivalent granular IPv6 policy is implemented.
- Classic DNS interception on TCP/UDP 53 through dnsmasq and Unbound.
- Pre-Entware swap activation in the validated live reference boot path, plus bounded `/opt` readiness and startup locking; no package upgrades during boot.
- Backup, dry-run restore, health checks, mock firewall tests, live tests, and CI.
- Sanitized evidence collection with explicit separation of automated and live results.
- Optional mutually authenticated TLS log forwarding with syslog-ng and reliable disk buffering.
- Automated collector retention that compresses completed logs after 24 hours and expires them after 30 days.
- Pi-hole DNS activity analytics Phase 0-3 are live-validated: bounded Fedora collection, local Alloy/Loki ingestion, Grafana dashboarding, controlled reboot persistence and two-client main-LAN distinguishability all passed within the documented Pi-hole-visible scope.
- Availability and classic enterprise L2/AAA controls are documented explicitly as implemented, planned, not applicable or not yet validated; recoverability is not presented as high availability.

## Repository layout

```text
config/             Example runtime configuration and Tailscale policy
router/scripts/     Asuswrt-Merlin firewall-start and services-start hooks
scripts/            Install, update, health-check, backup, restore, uninstall
monitoring/         Fedora observability and Pi-hole DNS analytics reference stack
tests/              Static, mock-firewall, and live-client tests
docs/               Architecture, security, operations, testing, and roadmap
evidence/           Sanitized dated validation artifacts, evidence policy and templates
```

## Requirements

- ASUS router supported by Asuswrt-Merlin; reference device: TUF-AX5400.
- JFFS custom scripts enabled.
- Entware mounted at `/opt`.
- Tailscale and Unbound installed; syslog-ng is optional unless remote logging is enabled.
- The current reference main-LAN design also uses Pi-hole/FTL through Entware on a dedicated LAN alias. Pi-hole is not installed by the repository's generic `install.sh`; use the validated migration/case-study procedure and treat its package/listener/startup state as a separate deployment dependency.
- A SHA-256 utility for verified backups; install Entware package `coreutils-sha256sum` when the firmware does not provide one.
- A working `flock` utility on the router PATH; `firewall-start` requires it to serialize concurrent policy rebuilds and fails closed if it is unavailable.
- A current router/JFFS backup and local recovery access for first deployment.
- Optional but recommended for modern workstation file transfers: Entware `openssh-sftp-server`. The reference GNUton/Dropbear build delegates the `sftp` subsystem to `/opt/libexec/sftp-server`; installing this package lets current OpenSSH `scp` clients use their default SFTP transport without forcing legacy SCP with `scp -O`.

Entware package names can differ by target. Confirm them before installation:

```sh
opkg update
opkg list | grep -E '^(tailscale|unbound|syslog-ng|coreutils-sha256sum|openssh-sftp-server) '
```

Never commit auth keys, node state, private keys, collector credentials, router exports, or real private infrastructure data.

### Reference compatibility

The original 2026-09-11 SSD/reboot baseline used an ASUS TUF-AX5400 running ASUSWRT-Merlin 3004.388.9_2-gnuton1. The reference router was upgraded on 2026-09-23 to GNUton 3004.388.11_1-gnuton1_tuf; the then-current Tailscale runtime was upgraded on 2026-10-06 from 1.102.3 to the checksum-verified official ARM unstable build 1.103.375, with daemon restart and later cold-boot return validated; the [same-day worklog](docs/worklog/2026-09-23.md) records a subsequent reboot, clean project health and USB exposure audits, persisted admin firewall rules, Fedora DNS/verified HTTPS smoke tests, a role-specific negative management test from a distinct unauthorized tailnet client, and a post-firmware fixed-flow Exit Node packet correlation. The [management evidence](evidence/2026-09-23/unauthorized-tailnet-management-denial.md) confirms that tailnet membership alone did not grant TCP/8443 router-management access, while the [Exit Node revalidation](evidence/2026-09-23/audit-02-post-firmware-exit-node-revalidation.md) reconfirmed project-owned forwarding plus platform-owned WAN NAT on the current firmware. These results do not establish universal firmware compatibility or long-term stability. Component compatibility is defined by tested behaviour: Tailscale must preserve the configured socket/routing and intentional `netfilter-mode=off` ownership model; Unbound must validate the deployed configuration and expose the configured loopback listener; syslog-ng remains optional unless remote logging is configured. Record actual material package versions in dated evidence after upgrades. See [compatibility and revalidation](docs/compatibility.md). See also the [Tailscale 1.103.375 router runtime upgrade](evidence/2026-10-06/tailscale-1.103.375-router-upgrade-validation.md) for the historical 1.103.375 checkpoint; the [21 October 1.104.2 live update is documented in PR #273](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/273).


## Quick start

> **Reference-router stability observation:** the planned unchanged-state window was closed on **2026-09-22** after continuous 24/7 powered operation from **2026-09-11 through 2026-09-22**. This was not the originally planned full 14-day window through 2026-09-25, so the repository does not claim a completed 14-day endurance test. Subsequent router changes should still be performed as deliberate maintenance with backup, rollback and post-change validation. See [Stability observation](#stability-observation) and [Operations and recovery](docs/operations.md).

Prepare and validate the configuration on a Linux workstation working copy
with Python 3 available for the regression tests (not required on the router):

```sh
cp config/edge.conf.example config/edge.conf
vi config/edge.conf
chmod +x scripts/*.sh router/scripts/* tests/*.sh tests/mocks/*
sh tests/test-static.sh
```

Copy the repository to the router. Keep a LAN session open, then stage the integration without applying the firewall:

```sh
./scripts/install.sh
```

Authenticate the installed Tailscale instance once, using the socket configured in `config/edge.conf`:

```sh
tailscale --socket=/var/run/tailscale/tailscaled.sock up \
  --netfilter-mode=off \
  --accept-dns=false \
  --advertise-routes=192.168.50.0/24 \
  --advertise-exit-node
```

If exit-node mode is disabled in `config/edge.conf`, omit `--advertise-exit-node`. Approve only the required route or exit node in the Tailscale admin console and adapt `config/tailscale/policy.example.hujson` before publishing it.

ASUS Edge intentionally runs Tailscale with `netfilter-mode=off`. The project-owned
`EDGE_TS_*` chains enforce the router firewall policy instead of Tailscale-managed
`ts-input`, `ts-forward`, and `ts-postrouting` chains. Do not change this mode
without redesigning and revalidating the firewall policy.

Apply and validate from the LAN during a planned deployment or maintenance window:

```sh
./scripts/install.sh --apply
/jffs/addons/asus-edge/bin/healthcheck.sh
```

The installer backs up existing Merlin hooks but does not execute unreviewed legacy hooks by default. Set `EDGE_RUN_LEGACY_HOOKS="1"` only after confirming that the preserved scripts do not broaden access, upgrade packages during boot, or duplicate service startup. The installer does not install packages or update Tailscale.

## DNS integration

The current reference deployment uses split local DNS ownership. Pi-hole FTL owns TCP/UDP 53 on a dedicated LAN alias advertised to main-LAN DHCP clients. Firmware dnsmasq continues to own the router LAN/Tailscale port-53 sockets for DHCP/local-name duties and the generic project classic-DNS interception fallback. Both Pi-hole and dnsmasq forward ordinary external resolution to Unbound on `127.0.0.1:53535`. When Tailscale DNS interception is enabled, the active dnsmasq configuration must still include `interface=tailscale0`.

Issue #152 adds an opt-in exception for selected Tailscale IPv4 sources: their TCP/UDP 53 traffic can be DNATed to the dedicated Pi-hole listener before the generic Tailscale REDIRECT. The 2026-10-06 reference-client validation confirmed that selected path over LTE/5G with Tailscale enabled and the exit node disabled. Non-matching Tailscale clients continue through `dnsmasq -> Unbound`. The 2026-09-28 main-LAN DHCP Pi-hole result remains valid, while arbitrary hard-coded external classic-DNS on LAN still follows its separately documented interception path.

For a **standalone** Entware deployment (not the reference manager-owned Unbound):

> **Example scope (2026-10-24):** `config/unbound.conf.example` retains a standalone `root.key` path; it is **not** the active ASUS R2 Manager RFC 5011 anchor. Never transplant it or old chroot ownership into manager-generated production configuration. [Current DR gate](docs/router-disaster-recovery.md#unbound-runtime-ownership-reconstruction) · [R2 report](docs/operations/unbound-1.26.2-production-deployment-2026-10-24.md).


```sh
cp config/unbound.conf.example /opt/etc/unbound/unbound.conf
unbound-checkconf /opt/etc/unbound/unbound.conf
```

For amtm Unbound Manager, do not overwrite its generated runtime file. Validate the manager-owned configuration instead. The restart command below is a maintenance action and should be used only during a planned maintenance window:

```sh
grep -E '^(port: 53535|interface: 127\.0\.0\.1@53535)' /opt/var/lib/unbound/unbound.conf
unbound-checkconf /opt/var/lib/unbound/unbound.conf
/opt/etc/init.d/S61unbound restart
```

Merge `config/dnsmasq.conf.add.example` with any existing `/jffs/configs/dnsmasq.conf.add`; do not overwrite private DDNS or local records. Review `/jffs/scripts/dnsmasq.postconf` for NextDNS or other hooks that may take precedence. Do not run a second resolver on `192.168.50.1:53` while dnsmasq owns that socket.

## DNS filtering validation

A controlled 2026-09-22 Diversion comparison tested `Standard + snbAdSupport=yes`, `Standard + snbAdSupport=no`, and `Large + snbAdSupport=no`. Disabling the SNBForums support exception measurably improved blocking, and the Large profile broadened DNS coverage, but representative sites still rendered advertising even while many observed ad-tech hostnames returned `NXDOMAIN` from the Android Tailscale exit-node client.

Diversion `Large + snbAdSupport=no` was the accepted historical filtering baseline after issue #65 closed on 2026-09-27. On 2026-09-28 the reference main LAN was then migrated to Pi-hole running directly on the router through Entware. The staged pilot, OISD parity comparison, main-LAN DHCP cutover, reverse-DNS check, duplicate-service cleanup and final reboot validation all completed on the same controlled maintenance day.

Pi-hole now provides the reference main-LAN DNS-filtering path while Unbound remains the validating upstream and firmware dnsmasq remains responsible for DHCP/local naming plus the existing classic-DNS interception endpoint. The final case study explicitly records a swap-startup regression discovered during cleanup: Tailscale failed with a Go-runtime OOM until pre-Entware swap activation was restored and revalidated by another clean reboot.

DNS filtering remains useful but is not equivalent to request-level/browser content blocking, and neither stack is claimed to block all visual or in-application advertising.

See:
- [the sanitized Diversion validation](evidence/2026-09-22/diversion-ad-blocking-validation.md);
- [the Pi-hole case-study plan](docs/pi-hole-on-router-case-study-plan.md);
- [the final Pi-hole migration case study](docs/case-studies/pi-hole-on-router-case-study.md);
- [the 2026-09-28 sanitized Pi-hole pilot evidence](evidence/2026-09-28/pi-hole-single-client-pilot-validation.md);
- [the 2026-09-28 sanitized main-LAN cutover evidence](evidence/2026-09-28/pi-hole-main-lan-cutover-validation.md).

## Centralized logging

The optional logging design tails the firmware-owned `/tmp/syslog.log`, forwards it through Tailscale using mutually authenticated TLS, and can buffer messages on disk during collector outages. The checked-in examples require trusted peer certificates. Live mTLS delivery, buffer recovery, and post-reboot collector delivery should be described as observed only when the corresponding dated evidence exists; the presence of the example configuration alone is not operational proof.

See [centralized logging with mTLS](docs/centralized-logging.md) for the trust model, safe rollout order, negative certificate test, buffer recovery test, reboot validation, and evidence boundaries.

## DNS activity analytics

Issue #108 follows the adopted Pi-hole architecture rather than using broad
dnsmasq query logging as the primary source. The 2026-09-28 implementation is
live-validated through the Pi-hole-visible main-LAN path:

- authenticated Pi-hole v6 API access over a Fedora loopback SSH forward;
- bounded disk/memory collection with source-local cursors, deduplication and a
  crash-safe Fedora checkpoint/journal;
- local Alloy -> Loki ingestion with loopback-only listeners and no
  high-cardinality domain/client labels;
- the provisioned `Pi-hole — Aktywność DNS v2` Grafana dashboard;
- automatic recovery after a controlled Fedora reboot;
- two controlled main-LAN clients distinguished in the collected dataset.

A controlled Windows test confirmed the generic Tailscale fallback boundary:
classic DNS carried over Tailscale was visible on `tailscale0` but absent from
Pi-hole history when it followed `Tailscale -> dnsmasq -> Unbound`. Issue #152
now adds a separately validated selected-client path: source-scoped Tailscale
DNS DNAT reaches Pi-hole and preserves the client source identity for analytics.
Coverage therefore depends on the active policy path; the generic fallback is
not automatically Pi-hole-visible. The remaining #108 work is bounded
retention/storage observation, rollback/uninstall validation and correlation of
the hard-coded external classic-DNS LAN interception path. Encrypted-DNS
coverage remains a separate measurement track under issue #68. Raw household
query history remains private.

See [Network DNS Visibility / Client Activity Analytics](docs/network-dns-visibility-client-activity-analytics.md),
the [sanitized collector validation](evidence/2026-09-28/pi-hole-dns-collector-live-validation.md)
and the [Phase 2/3 + reboot/client validation](evidence/2026-09-28/pi-hole-dns-analytics-phase2-3-validation.md).

## Live validation status

The reference environment has multiple dated evidence sets. The **2026-09-11 SSD-migration/reboot artifact** directly validates the storage and core-service subset listed below; other firewall, printer, logging, health-check, and remote-client observations belong to their own dated evidence and must not be inferred from that single artifact.

Directly supported by `evidence/2026-09-11/entware-ssd-migration-validation.txt`:

- both SSD partitions mounted automatically after the controlled reboot;
- active 512 MiB and 2 GiB swap files;
- `tailscaled` running, with the Tailscale status command successful and the router offering exit-node capability;
- `unbound` running;
- direct Unbound resolution on `127.0.0.1:53535` returning `NOERROR` with the DNSSEC `AD` flag;
- dnsmasq configured with `no-resolv` and `server=127.0.0.1#53535`.

The artifact does **not** by itself prove syslog-ng recovery, end-to-end mTLS delivery, firewall/printer results, every exit-node traffic path, or long-term stability. See the sanitized [validated router-state snapshot](evidence/ROUTER-STATE-2026-09-11.md) for the exact claim boundary.

Other dated repository evidence documents additional validation performed in the reference environment, including remote-client DNS behavior and earlier router/firewall checks. Keep those observations attached to their original dates and artifacts rather than folding them into the 2026-09-11 SSD evidence.


On **2026-10-06**, issue #152's selected Android classic-DNS path was
live-validated with Wi-Fi disabled, LTE/5G active, Tailscale active and the ASUS
exit node disabled. A fresh query appeared in Pi-hole under the selected client
identity, internal RouterCloud naming resolved, a known advertising domain was
blocked by Pi-hole Gravity, RouterCloud remained reachable, and authorized ASUS
management reached the actual TCP/443 httpds listener through external
TCP/8443. The production healthcheck completed with zero failures and warnings.

The stricter Pi-hole filter was subsequently promoted from a temporary
Android-only group to the global `Default` policy alongside OISD Big and
AdGuard DNS Filter. The temporary strict group and explicit Android Pi-hole
client entries were removed. A global smoke test confirmed normal public DNS,
internal `home.arpa`, Gravity blocking and normal HTTPS connectivity.

Follow-up Fedora testing also found that Tailscale's `~.` DNS route caused
ordinary public DNS to follow `tailscale0` and miss Pi-hole analytics through
the generic fallback. Adding the administration workstation to the selected
source-scoped Pi-hole transport restored Pi-hole visibility while preserving
Tailscale DNS/MagicDNS; a fresh marker appeared under the workstation's
Tailscale identity and the healthcheck remained clean.

A representative Android compatibility check subsequently passed without
observed regression across banking/payment use, Google Play, routine
applications, notifications and internal-service access. A later 2026-10-06
cold-boot resilience test added DNS Guard v3.1 and live-validated Android LTE
with the ASUS selected as a Tailscale exit node: the router-side DNS query was
captured on loopback from the ASUS system resolver to the local Pi-hole alias,
and the answer returned successfully through the tested exit-node path.
Encrypted-DNS interception and long-term endurance remain outside this claim.
See the
[issue #152 policy](docs/android-pihole-tailscale-policy.md),
[sanitized issue #152 validation](evidence/2026-10-06/issue-152-android-pihole-tailscale-validation.md),
[DNS Guard validation](evidence/2026-10-06/dns-guard-v3.1-production-validation.md),
and the
[DNS bootstrap deadlock incident case study](docs/case-studies/dns-bootstrap-deadlock-dns-guard-v3.1.md).

On **2026-09-25**, a fresh read-only router checkpoint reconfirmed the reference deployment on GNUton `3004.388.11_1-gnuton1_tuf`: both SSD filesystems and swap were active, core services were running, direct Unbound resolution returned the DNSSEC `AD` flag, and the project health check completed with `0 failure(s), 0 warning(s)` and `HEALTHCHECK_RC=0`. Controlled Fedora tests also produced exact production counter deltas for LAN UDP/TCP 53 interception, direct TCP/853 rejection and Tailscale UDP/53 interception. A same-day Exit Node retest was deliberately not promoted into new datapath evidence because the first flow ran without an exit node selected and a later router capture attempt did not start; the 2026-09-23 fixed-flow capture remains authoritative for the current-firmware Exit Node claim. See the [sanitized checkpoint](evidence/2026-09-25/router-live-checkpoint.md) and [dated worklog](docs/worklog/2026-09-25.md).

On **2026-09-23**, after the firmware and admin-source changes, a distinct Windows tailnet client outside `EDGE_ADMIN_TS_SOURCES` retained Tailscale peer reachability but could not establish TCP/8443 to router management. A directional `tailscale0` capture and a temporary source-specific counter-only firewall rule correlated exactly five NEW TCP/8443 SYN packets / 260 bytes before the unchanged production deny tail. The temporary instrumentation was removed and the final production health check returned zero failures and warnings. See the [sanitized unauthorized-management validation](evidence/2026-09-23/unauthorized-tailnet-management-denial.md).

On 2026-09-22, a live exit-node validation established the reference deployment's NAT ownership model as **project-owned filtering + platform-owned WAN NAT**. On **2026-09-23**, after the upgrade to GNUton `3004.388.11_1-gnuton1_tuf`, the same boundary was revalidated with a controlled five-packet ICMP flow: fixed identifier `4244`, sequence numbers `1..5`, matching requests/replies on `tailscale0` before NAT and `ppp0` after source translation, 5/5 client replies, and zero kernel capture drops. The preflight and final health checks confirmed `ip_forward=1`, the project WAN-forward rule, platform `ppp0` `MASQUERADE`, and the established/related return path; the final health check reported zero failures and warnings. See the [2026-09-22 validation](evidence/2026-09-22/audit-02-exit-node-nat-validation.md) and [2026-09-23 post-firmware revalidation](evidence/2026-09-23/audit-02-post-firmware-exit-node-revalidation.md).

The 2026-09-08 LTE/5G validation observed behavior consistent with the intended remote DNS path:

`Android remote client -> Tailscale tunnel -> router dnsmasq -> Unbound on loopback:53535 -> recursive DNS` **(historical/current Tailscale interception path; Diversion was removed from the active stack on 2026-09-28)**

That historical result remains bounded to what was measured on that date. On **2026-09-22**, the previously unresolved Fedora/Android exit-node DNS datapath was re-tested with unique classic-DNS queries sent intentionally to an external resolver address. Read-only packet captures and `EDGE_TS_PREROUTING` counters validated UDP/53 and TCP/53 interception from Fedora, forwarding from dnsmasq to Unbound on `127.0.0.1:53535`, and equivalent controlled classic-DNS behavior from an Android client on LTE/5G with the ASUS selected as exit node.

The validated claim is intentionally limited to **classic DNS over UDP/TCP port 53**. It does not claim interception of DoH, DoT, QUIC-based encrypted DNS, or every application-specific resolver path.

See the [2026-09-22 AUDIT-03 DNS datapath validation](evidence/2026-09-22/audit-03-dns-datapath-validation.md), the [2026-09-08 live validation report](evidence/2026-09-08/live-validation.md), the [SSD migration procedure](docs/ENTWARE-SSD-MIGRATION.md), and the sanitized [2026-09-11 reboot validation evidence](evidence/2026-09-11/entware-ssd-migration-validation.txt).

## Stability observation

The unchanged-state observation was closed on **2026-09-22**. The reference router remained powered and in normal 24/7 operation from **2026-09-11 through 2026-09-22** without an intentional configuration-change cycle during that observation period. The originally planned end date was 2026-09-25, so this result must be described as the completed 2026-09-11 → 2026-09-22 continuous observation, **not** as a completed 14-day endurance test.

At the closing read-only check, the project health check reported `0 failure(s), 0 warning(s)` with `HEALTHCHECK_RC=0`; Entware/SSD storage, required swap, Tailscale, project firewall chains, Unbound/DNSSEC and syslog-ng were healthy, and the inspected syslog contained no matching OOM, crash, filesystem-I/O or read-only-filesystem errors.

Endpoint-filtering validation includes dated Zen evidence on Windows and a Fedora/GNOME proxy-integration case study. AdGuard for Windows remains an optional future comparison. These endpoint results remain separate from router-side capability claims.

## Validation and recovery

The commands below are operational examples. The unchanged-state observation is complete; install/uninstall/restore/firewall-apply actions and deliberate live-client policy tests should still be treated as planned maintenance with a current backup and rollback path.

Read-only router inspection during planned validation can include:

```sh
/jffs/addons/asus-edge/bin/healthcheck.sh
iptables -nvL EDGE_TS_INPUT
iptables -nvL EDGE_TS_FORWARD
iptables -t nat -nvL EDGE_TS_PREROUTING
```

The repository regression suite remains safe to run on a workstation working copy:

```sh
sh tests/test-static.sh
```

The live-client script actively probes management and LAN policy from an authorized remote client. Run it during a planned validation/maintenance window:

```sh
sh tests/test-live-client.sh 192.168.50.1 192.168.50.20
```

The second address is an optional LAN host on which SMB should be denied. See [testing](docs/testing.md) for the full security matrix and packet-capture procedure.

Collecting a new evidence snapshot executes the project's collector and should be treated as an explicit validation action:

```sh
/jffs/addons/asus-edge/bin/collect-evidence.sh
```

The collector excludes identity/configuration data and redacts firewall addresses, but its output still requires manual review before publication. This repository does not present expected behavior as observed live results. See [evidence collection](docs/evidence-collection.md) and the [validation evidence directory](evidence/README.md).

Backup and rollback commands for planned maintenance or recovery:

```sh
./scripts/backup.sh /opt/backups/asus-edge
./scripts/restore.sh /opt/backups/asus-edge/BACKUP.tar.gz --dry-run
./scripts/uninstall.sh
```

Tailscale updates are a separate planned-maintenance action. The updater
compares Entware package metadata with the actual live CLI/daemon version,
refuses implicit downgrades, preserves verified rollback binaries before a
package mutation, and runs managed service recovery plus the project health
check afterward. Tailscale automatic update application is deliberately
disabled so package changes cannot bypass this path:

```sh
./scripts/update-tailscale.sh
```

See [Tailscale maintenance and rollback](docs/tailscale-maintenance.md).

## Case studies

- [Case study index](docs/CASE-STUDIES.md) — curated portfolio index with explicit evidence, remediation, validation, and limitations.
- [Canonical case-study directory](docs/case-studies/) — all public case-study documents in one location.
- [Port exposure and trust-boundary audit](docs/case-studies/port-exposure-trust-boundary-audit-2026-10-07.md) — sanitized multi-vantage LAN/Tailscale/WAN exposure validation with explicit route verification and claim boundaries.

## Documentation

**Fedora off-router update checkpoint (2026-10-18):** the check-only systemd timer is live and the operator-approved Grafana 13.2.4 upgrade passed bounded postflight checks. **Unattended installation remains disabled**; Restic/Caddy/syslog-ng E2E gates and shared backup locks remain open. See [controlled Fedora service updates](docs/operations/fedora-homelab-automatic-updates.md), [dated worklog](docs/worklog/2026-10-18.md) and [sanitized operator evidence](evidence/2026-10-18/fedora-update-operator-validation.md). This does not change the ASUS reference gateway or Issue #235.

**Documentation languages:** canonical architecture, security, testing and evidence documentation is maintained in English. Polish-language operator guides are available through the [Polski indeks dokumentacji](docs/pl/README.md); see the [documentation language policy](docs/language-policy.md).

- [Polski przewodnik wdrożenia](docs/deployment-pl.md)
- [Architecture](docs/architecture.md)
- [Requirements and acceptance](docs/requirements.md)
- [Firewall policy](docs/firewall-policy.md)
- [Security model and limitations](docs/security.md)
- [Threat model](docs/threat-model.md)
- [Testing strategy](docs/testing.md)
- [Evidence collection](docs/evidence-collection.md)
- [Endpoint filtering validation](docs/endpoint-filtering-validation.md)
- [Validated router-state snapshot](evidence/ROUTER-STATE-2026-09-11.md)
- [Centralized logging with mTLS](docs/centralized-logging.md)
- [Entware SSD migration](docs/ENTWARE-SSD-MIGRATION.md)
- [Printer hardening](docs/PRINTER-HARDENING.md)
- [uiDivStats high-load case study](docs/case-studies/uidivstats-high-load-case-study.md)
- [Wi-Fi 6 HE160 interoperability case study](docs/case-studies/wifi6-he160-mt7922-interoperability-case-study.md)
- [Printer setup from LAN](docs/printer-setup-lan-pl.md)
- [Printer setup through Tailscale](docs/printer-setup-tailscale-pl.md)
- [Operations and recovery](docs/operations.md)
- [Optional ARMv7 BusyBox 1.36.1 — isolated deployment, rollback and recovery](docs/custom-busybox-armv7.md)
- [DNS bootstrap resilience](docs/case-studies/dns-bootstrap-deadlock-dns-guard-v3.1.md)
- [Roadmap](docs/roadmap.md)
- [Engineering worklog](docs/worklog/README.md)
- [Documentation model and source-of-truth rules](docs/documentation-model.md)
- [Compatibility and revalidation](docs/compatibility.md)

## Validation evidence

Sanitized evidence is stored under `evidence/YYYY-MM-DD/`. Each artifact should state what was actually observed and omit credentials, node state, real private addresses, or unrelated user data. Automated CI/mock output and live-router evidence are separate evidence classes; one must not be presented as proof of the other.

Automated shell, configuration, mock-firewall, recovery, and evidence-redaction tests run in GitHub Actions. Live network claims require separate dated evidence.

## Design principles

1. **Least privilege**: identities are filtered by Tailscale policy, then device IPs and destination ports are filtered again on the router.
2. **Fail closed**: invalid policy input aborts deployment; IPv6 is blocked until equivalent granular policy exists.
3. **Reproducible**: configuration templates, tests, rollback paths, and evidence procedures live with the code.
4. **Observable**: logs, counters, health checks, and sanitized evidence make policy behavior inspectable.
5. **Recoverable**: backups, dry-run restore, installer rollback, and LAN recovery procedures are documented and tested.
6. **Honest scope**: expected, automated, and live-validated behavior are kept separate, and platform limitations are explicit.

## License

See [LICENSE](LICENSE).

## Historical Issue #235 evidence — 2026-10-19–20 (reconciled 2026-11-26)

The [historical evidence register](evidence/README.md#historical-issue-235-evidence--2026-10-1920-reconciled-2026-11-26) preserves the bounded DNS Guard root-Cron / startup trust investigation, offline publication models, firmware source review and recovery design. These records predate the November production checkpoints. They do not establish a trusted root publisher, a durable execution-inhibition mechanism, independent off-host recovery or an approved owner repair. See the [8 December decision and current status](docs/operations/issue235-closeout-2026-12-08.md).
