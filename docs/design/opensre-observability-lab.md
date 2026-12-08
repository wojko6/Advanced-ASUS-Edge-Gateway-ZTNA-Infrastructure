# OpenSRE observability lab — deferred experiment

- Recorded: 2026-12-01
- Status: PLANNED / NOT_TESTED
- Implementation and production deployment: HOLD
- Scope: isolated Fedora-side diagnostics, not router-side deployment

## Motivation

Evaluate whether OpenSRE can add an AI-assisted diagnostic layer to the existing
Grafana, Loki, VictoriaMetrics and Alloy observability stack without replacing
collectors, alerting or established recovery procedures. This is a future lab,
not a new production dependency.

## Upstream review (2026-12-01)

OpenSRE is an Apache-2.0 Python agent for CI/CD reliability and incident
investigation. Upstream describes the project as public alpha. The reviewed
release is v0.1.2026.12.1. Its documented features include Grafana queries
(logs, Prometheus-style metrics, alerts), Telegram, GitHub, multiple model
providers including Ollama and OpenAI Codex, and external MCP servers.

References:

- [Upstream repository](https://github.com/Tracer-Cloud/opensre)
- [Reviewed release](https://github.com/Tracer-Cloud/opensre/releases/tag/v0.1.2026.12.1)
- [Grafana integration](https://github.com/Tracer-Cloud/opensre/blob/main/docs/integrations/monitoring/grafana.mdx)
- [MCP integration](https://github.com/Tracer-Cloud/opensre/blob/main/docs/integrations/mcp-servers.mdx)
- [Headless CLI and tool approvals](https://github.com/Tracer-Cloud/opensre/blob/main/docs/guides/headless-cli.mdx)

These are upstream documentation claims, not local acceptance results. The
Victoria Logs integration is not a native VictoriaMetrics integration.
PromQL-compatible queries via Grafana are a candidate path for VictoriaMetrics,
subject to actual datasource discovery and query validation. Loki service-name
labels also require verification; an empty result is not proof of no incidents.

## Proposed lab stages

1. Review the pinned release, installer, dependencies, permissions, credential
   storage, network egress and telemetry before execution. Use an isolated
   unprivileged Fedora environment; do not pipe an unreviewed installer to a shell.
2. Connect only a dedicated least-privilege Grafana read account. Verify a known
   Loki event and a known VictoriaMetrics metric against the existing dashboard.
   Prefer existing data; do not reconfigure production collectors for this test.
3. Evaluate local Ollama tool calling and diagnostic accuracy on sanitized,
   bounded synthetic or replayed incidents (DNS failures, service unavailability,
   latency changes). Compare findings with independently known ground truth.
4. Evaluate optional read-only MCP tools only if native integration is insufficient.
   Enforce read-only access at the underlying service, not solely tool annotations.
5. Consider a sanitized report and optional Telegram delivery after explicit
   approval. Do not send raw logs or enable recurring jobs in the initial lab.

## Security and acceptance boundaries

- No router administrator access, SSH credentials, production write tokens,
  automatic remediation, shell mutation, deployment or CI patching.
- No changes to the DNS, firewall, VPN, existing alerting or recovery contract.
- Disable optional telemetry with `OPENSRE_NO_TELEMETRY=1`; independently verify
  outbound traffic and local transcript/credential handling.
- Prefer local inference. Self-hosting does not itself prevent external LLM
  disclosure; verify the provider and account requirements, and explicitly approve
  any external model or messaging destination before sending sanitized data.
- Use bounded time ranges, resource limits and a documented stop/uninstall plan.
- Treat log content and tool output as untrusted data; do not execute instructions
  embedded in them.

Candidate acceptance: reproducible read-only metrics/log queries, useful
evidence-linked diagnoses, no unauthorized writes or disclosure, acceptable
resource consumption, and a clean rollback. All results remain NOT_TESTED
until observed and recorded. Production adoption needs a separate decision.

This note authorizes no installation, configuration change or live test.
