# Documentation map — current entry points and evidence boundaries

> **2026-12-08 source/documentation checkpoint (not deployment):** [DUFS #4](https://github.com/wojko6/dufs/pull/4) and [SSD #245](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/245) were merged; [documentation #270](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/270) records the operator decision and residual risk. Issue #235 remains open and DEPLOYMENT_GATE=HOLD. No new router runtime acceptance is claimed. [December closeout](operations/issue235-closeout-2026-12-08.md). The November 26 PR inventory below is a historical snapshot; it does not describe the current open PR count.

**Status:** CURRENT navigation only · **Comprehensive source review:** 2026-11-15 (Fedora 45, Nov 6 GUI worklog and Nov 13 audit). **Targeted navigation refresh:** 2026-11-20 (ARMv7 syslog-ng 4.13.0 production documentation merged through #377–#379; this was not a new comprehensive audit). Older November 9 monitoring data and historical PR snapshots retain their original dates. **Not** a live deployment/security audit. This is a **finding aid, not a new authoritative source**. The [documentation model](documentation-model.md) defines evidence precedence; [PROJECT-STATUS](../PROJECT-STATUS.md) describes the accepted present state.

> **Historical 2026-11-26 source-state snapshot (no new runtime validation):** 18 open PRs, all drafts, in the reviewed repository snapshot. [#376](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/376) is merged: bounded post-reboot Tailscale/Android DNS evidence G9K–G9O; [#383](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/383) remains OPEN/DRAFT for isolated legacy NAT EXPECTED_RED, not a router fix. HCC #321/#338/#342, agent #343–#345/#353–#359, security #245/#270, RouterCloud #226 and Unbound #202 are also still OPEN/DRAFT. Historical PR tables below remain snapshots of their original dates. The latest documented operator-reported router production change in PROJECT-STATUS remains the Nov 20 syslog-ng 4.13.0-1 upgrade, with rollback/replay/reboot/soak limitations; no new production acceptance or change to HOLD.

## 2026-11-30 maintenance reading route

For a quick portfolio review, use the README current-state table, guided tour and PROJECT-STATUS first. The most recent recorded read-only router evidence in PROJECT-STATUS is Nov 26; the latest recorded router change is Nov 20 syslog-ng. Historical Nov 2/Nov 9/Nov 15 records do not supersede these. No new runtime or complete PR inventory verification is claimed here.

| Proposed maintenance priority | Existing owner | Evidence required before closure |
| --- | --- | --- |
| Recovery baseline | [#129](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/129) | Fresh backup provenance and isolated restore |
| RouterCloud privileges | [#235](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/235) | Bounded privilege and origin-isolation evidence |
| Legacy NAT cleanup | [#285](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/285) / [Draft #383](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/383) | Isolated expected-red/green tests; no broadened deletion |
| Monitoring and inventory | [#221](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/221), [#222](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/222) | Fresh read-only inventory, distinct from deployment |

This is a triage proposal, not a new backlog or approval to modify the router. No issue closure is implied.

## Choose the right document

| Question | Start with | Then verify against |
| --- | --- | --- |
| What happened in the 2026-11-20 ASUS syslog-ng update? | [ARMv7 4.13.0 production worklog](worklog/2026-11-20.md) | [Upgrade and rollback boundaries](operations/syslog-ng-4.13.0-production-upgrade-2026-11-20.md), [logging design](centralized-logging.md); one Loki smoke PASS, rollback/reboot/soak untested |
| What actually runs on the ASUS gateway? | [PROJECT-STATUS](../PROJECT-STATUS.md) | Applicable [dated evidence](../evidence/) and [operations](operations.md) |
| What was the cross-repository status **as of Nov 15** (historical review, not today's ASUS state)? | [Bounded reconciliation](audits/2026-11-15-documentation-consistency.md) and [PROJECT-STATUS](../PROJECT-STATUS.md) | Fedora 45 was reported active on Nov 10; the Nov 9 Fedora 44/VM record remains historical; latest documented ASUS production change remains Nov 2 |
| What was verified on Fedora on Nov 9? | [Nov 9 worklog](worklog/2026-11-09.md) | [VM v1.156.0 operator evidence](../evidence/2026-11-09/fedora-victoriametrics-v1.156.0-live-upgrade.md), [monitoring guide](../monitoring/README.md); not an ASUS deployment |
| How is the network designed? | [Network-design index](network-design.md) | [Architecture](architecture.md), [security](security.md) and [firewall policy](firewall-policy.md) |
| How can the system be managed or recovered? | [Operations guide](operations.md) | [Recovery index](disaster-recovery-index.md), dated live acceptance and explicit rollback gates |
| What is tested, simulated or pending? | [Testing](testing.md) and [requirements](requirements.md) | [Evidence collection](evidence-collection.md), [project roadmap](roadmap.md), exact GitHub PR state |
| Which ASUS code/security/recovery audit follow-ups are still open? | [2026-11-13 Codex follow-up register](audits/2026-11-13-codex-engineering-followup-register.md) — 3 High / 8 Medium / 1 Low, **not implemented** | Existing [security #235](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/235), [recovery #129](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/issues/129), and exact current main/PR states; no ASUS live test |
| What happened on a particular date? | [Public worklog timeline](worklog/README.md) (Oct 30–31 published by [#364](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/364); Nov 4 check published in [#366](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/366), subsequent bounded checkpoints in [#367](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/367); all merged) | Relevant dated [case study](CASE-STUDIES.md), audit and PR; do not promote historical status to current |
| Where are the Fedora monitoring/UI labs? | [Homelab Control Center experiment](../experiments/fedora/homelab-control-center-v0.1/README.md) | [HCC status](../PROJECT-STATUS.md) and the particular draft/merged PR; no assumed permanent deployment |
| How does the local supervised Qwen GUI differ from C.63? | [Fedora GUI boundary](design/local-qwen-supervised-gui-2026-11-03.md) | [C.63 lab README](../experiments/fedora/local-ai-agent-v0.21/c63/README.md) and [dated worklog](worklog/2026-11-03.md); scopes remain independent |
| What was verified in the Nov 5 Fedora supervised Qwen session? | [Nov 5 sanitized GUI worklog](worklog/2026-11-05.md) — **merged PR #369 (2026-11-05)** | [GUI boundary](design/local-qwen-supervised-gui-2026-11-03.md) and [documentation audit](audits/2026-11-05-documentation-consistency-review.md); creator-reported offline tests are not CI/security certification |
| What happened in the Nov 6 supervised Qwen/Loki follow-up? | [Nov 6 bounded worklog](worklog/2026-11-06.md), published in [merged #370](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/370) | No verified Loki RCA, GUI source publication or autonomous agent rollout |
| Which material is written in Polish? | [Polish entry point](pl/START-HERE.md) and [Polish documentation index](pl/README.md) | [Language policy](language-policy.md) and canonical technical contract |
| What is historical or superseded? | [Documentation model](documentation-model.md) | Document's original date, lifecycle label and later accepted status; do not delete evidence to simplify navigation |

## How the three repositories relate

- **[Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure)** — current actively maintained public engineering source and sanitized evidence/status. Its `main` and merged PRs must be distinguished from operator-deployed state.
- **`work-log-private` (private)** — the operator's Polish daily engineering log. It can contain details not suitable for public publication; it is **not** automatically mirrored to this repository. Public worklogs are curated excerpts, not translations.
- **`ASUS-Edge-Gateway-ZTNA` (private)** — separately curated portfolio/migration repository with its own historical baseline and gate. Its dated notes are **not** evidence that it tracks every later change from the active public engineering repo.

**Historical pre-merge PR triage:** [22-PR inventory and safe review order (2026-11-03)](audits/2026-11-03-open-pr-backlog-reconciliation.md). This dated register separates CI, merge conflicts, branch ancestry, human approval and deployment safety; it does **not** change any PR state.

## PR status reconciliation — historical snapshot checked 2026-11-03

These are **source publication states**, not deployment or feature acceptance.

| Workstream | GitHub state at review | What it does **not** prove |
| --- | --- | --- |
| HCC V0.4 [#318](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/318), event model [#320](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/320), seven-series join [#322](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/322), fixed archive [#323](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/323) | **MERGED** | No permanent HCC service, unattended diagnosis or router DNS client continuity |
| HCC raw one-series preflight [#321](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/321) | **OPEN / DRAFT** | Do not infer this specific PR was merged just because related PRs were |
| HCC V0.14 lab [#338](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/338) and Oct 29 docs [#340](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/340) | **OPEN / DRAFT** | No independent production HCC rollout |
| C.63 agent [#347](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/347), [#348](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/348) | **MERGED** | No autonomous model action authority (`MODEL_ACTION_AUTHORITY=NONE`) or deployment |
| Earlier C.57/C.60/C.61/C.62 chain [#343–#346](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/343) | **OPEN / DRAFT** (separate ancestry) | No silent integration or independent security sign-off |
| DNS Guard Cron `dig` [#350](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/350), [#351](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/351) | **MERGED**; operator-reported limited live patch separately documented | No complete WAN/failover or Issue #287 resolution |
| Issue #287 J25–J27 docs [#361](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/361), Nov 2 addendum [#362](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/362) | **MERGED 2026-11-03** (corrected as of 04.11) | No candidate deployment; no new acceptance of unknown tests |
| Nov 3 Qwen GUI docs [#364](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/364) | **MERGED 2026-11-03** (updated review 04.11; was Draft at an earlier checkpoint) | The documentation merge did not publish GUI source or authorize autonomous agent rollout |

**November 4 reconciliation:** public `docs/worklog/2026-10-30.md` and `2026-10-31.md` are now on `main` (merged #364); the `2026-11-04.md` static-check worklog was published in #366. Subsequent Nov 4 USB/ACPI/TSC and Fedora 45 evidence was **merged to `main` via [#367](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/367) on 2026-11-04**; the separate Fedora workstation preflight was also merged via [#54](https://github.com/wojko6/fedora-workstation-setup/pull/54). The table above otherwise retains its November 3 historical snapshot. A separate 2026-11-04 repository query returned **20 open PRs**; this count is not proof of review/mergeability for each PR.

**Interpretation:** a historical worklog may legitimately say “Draft” as of its own date. For the current source state, consult the actual PR and this **dated** snapshot; do not rewrite historical findings to pretend they occurred later. Source-merged ≠ on-router installed ≠ operator acceptance ≠ security audited.

## Lightweight maintenance checklist

1. Update [PROJECT-STATUS](../PROJECT-STATUS.md) with dated scope and verified independent live acceptance only.
2. Add a single dated [worklog](worklog/README.md) with evidence limits; preserve failed attempts and `HOLD` decisions.
3. For each current-facing document, verify linked PRs and label archived prose by **its historical as-of date**.
4. Validate internal links and check public redaction before a **docs-only Draft PR**; never auto-merge for documentation hygiene alone.
5. Revisit this index when navigation changes, rather than duplicating entire status narratives in READMEs.

[Documentation review (2026-11-03)](audits/2026-11-03-documentation-review.md)

[Nov 9 focused documentation reconciliation](audits/2026-11-09-documentation-reconciliation.md) (no runtime changes).


**Exhaustive Markdown inventory and bounded external-link audit (2026-11-09):** [audit findings](audits/2026-11-09-complete-markdown-review.md) · [323-file source register](audits/2026-11-09-markdown-file-register.md) · [220-URL status register](audits/2026-11-09-external-links-register.md). All Markdown sources in the stated PR snapshot were scanned; external live checks carry explicit limitations. Not a live router/host security or restoration test.

**November 15 source-state reconciliation:** [Documentation review](audits/2026-11-15-documentation-consistency.md) incorporates the [merged Nov 6 GUI worklog #370](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/370) and [merged Nov 13 audit register #372](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/372). Older November 3/4 tables remain deliberately historical; [#365](https://github.com/wojko6/Advanced-ASUS-Edge-Gateway-ZTNA-Infrastructure/pull/365) is still a separate Draft. No newly merged documentation is proof of new ASUS production activity.
