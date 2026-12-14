---
schema: ravens.domain-hub/v1
domain: security
updated: 2026-12-14
status: active
---

# Security

Secrets, auth, privacy, and local-vs-cloud handling for named consumers (JARVIS, ProjectBrain, Ledger, careerops, ravens). Not a CVE firehose.

## Current guidance

- Pin `github-mcp-server` to v1.12.1+ before any consumer adopts it for repo automation — [github-mcp-server-min-version](./github-mcp-server-min-version.md)

## Active signals

- [SIG-20261123-004](../../signals/SIG-20261123-004.md) — PyPI agent-framework latest is 1.27.0; the written hold is still 1.26.0
- [SIG-20261214-001](../../signals/SIG-20261214-001.md) — Pydantic AI Harness 0.80.0 patches a high private-address egress bypass

## Note index

| Slug | Title | Updated | Status |
|------|-------|---------|--------|
| github-mcp-server-min-version | Pin github-mcp-server to v1.12.1+ before adoption | 2026-09-09 | active |

## Changelog

| Date | Change |
|------|--------|
| 2026-12-14 | Updated SIG-20261123-004 from FIND-20261214-002 (PyPI latest is agent-framework 1.27.0, uploaded 8 Dec, not yanked; 1.26.1 and 1.26.2 still have no files; the 25 Nov post still says pin `agent-framework==1.26.0` and does not name 1.27.0). Same hold — no second SIG. Does not reopen expired SIG-20260908-001. Opened SIG-20261214-001 from FIND-20261214-003 (GHSA-7rc6-jpf2-2wcw, high: `PlaywrightBrowser` and `CDPBrowser` egress skips some requests to private addresses; affected harness 0.24.0–0.79.0; patched in 0.80.0; a network filter is still required for paths the patch does not cover). Does not replace the expired 0.70.0 stall watch. Expired SIG-20261123-005 — 7 Dec window passed; no named-consumer pin. github-mcp pin unchanged. |
| 2026-12-07 | Updated SIG-20261123-004 from FIND-20261207-004 (Microsoft’s 25 Nov post now says the repository was made public again on 11/30/2026; issues and pull requests stay disabled; pin remains `agent-framework==1.26.0`). Same hold — no second SIG. Does not reopen expired SIG-20260908-001. Dropped FIND-20261207-005 (modelcontextprotocol/servers v2.7.0 names mcp-server-git 2026.12.5 as a patched line). No named consumer runs that reference git server. Does not change the github-mcp pin or SIG-20261123-005. Left SIG-20261123-005 watching on its 2026-12-07 expiry date. |
| 2026-11-30 | Updated SIG-20261123-004 from FIND-20261130-004 (Microsoft 25 Nov: repository stays unavailable with no timeline; pin `agent-framework==1.26.0` if 1.26.1 and 1.26.2 were not installed; malicious code was in the packages, not the repo). Same incident — no second SIG. Does not raise SIG-20260908-001. Dropped FIND-20261130-005 (GHSA-wm3r-gc4c-q7qg, low, CVSS 3.7: `PlaywrightBrowser` default private-address block misses deprecated `fec0::/10`; patched in harness 0.74.0). Low-severity advisory with no named-consumer pin of `PlaywrightBrowser`. Does not replace SIG-20261123-005. Expired SIG-20261109-003 — 23 Nov window passed; no 2.66.0 floor note. github-mcp pin unchanged. |
| 2026-11-23 | Opened SIG-20261123-004 from FIND-20261123-006 (Wiz: PyPI `agent-framework` 1.26.1 and 1.26.2 were a credential stealer and are gone; 1.26.0 remains the safe pin; `.pth` runs on interpreter start). Does not raise SIG-20260908-001. Opened SIG-20261123-005 from FIND-20261123-007 (GHSA-5m5q-5qj4-gx9h and GHSA-m4cr-m4qc-9hh3: harness JWT redaction and `strip_ansi=True` can stall the event loop; patched in 0.70.0). Does not replace SIG-20261109-003. Left SIG-20261109-003 watching on its 2026-11-23 expiry date. github-mcp pin unchanged. |
| 2026-11-16 | Expired SIG-20261026-003 (Pydantic AI 2.58.0 MCP traces and UI adapters) — 9 Nov window passed; no named-consumer adoption. v2.68.0 in-run approvals are SIG-20261116-001 and do not reopen this contract. SIG-20261109-003 unchanged. github-mcp pin unchanged. |
| 2026-11-09 | Opened SIG-20261109-003 from FIND-20261109-005 (GHSA-484x-x9m4-62cj: pydantic-ai 2.46.0–2.65.0 expands client tool schemas without a bound; patched in 2.66.0; reject `$defs` until then). Upgrade — signal only. Does not change the github-mcp pin or the 2.58.0 trace watch. Left SIG-20261026-003 watching on its 2026-11-09 expiry date. |
| 2026-11-02 | Expired SIG-20261012-003 (Cursor remote control of local agents) — 26 Oct window passed; no disable decision or durable prefer/avoid rule. Inbox says the changelog still shows 20 Oct and 16 Oct as the newest entries. github-mcp pin unchanged. |
| 2026-10-26 | Opened SIG-20261026-003 from FIND-20261026-004 (pydantic-ai v2.58.0: MCP config could land tokens in OpenTelemetry traces even with `include_content=False`, fixed in v2.58.0 and v1.107.8; Vercel AI / AG-UI adapters could run a tool without a model request, fixed in v2.58.0, v1 unaffected). Upgrade and rotate — signal only. Does not change the github-mcp pin, the Python 3.11 floor, or the ApprovalReviewer watch. Left SIG-20261012-003 watching on its 2026-10-26 expiry date. |
| 2026-10-12 | Opened SIG-20261012-003 from FIND-20261012-008 (Cursor changelog 6 Oct: Remote Control of local agents is on by default except Enterprise; the agent stays on the computer; pairing needs desktop approval). Changelog default — signal until a disable decision or a durable prefer/avoid rule. Not folded into the github-mcp pin. |
| 2026-09-10 | Expired SIG-20260827-003 (Anthropic unified Claude memory) on default 14-day expiry — no ProjectBrain/JARVIS memory-design decision. |
| 2026-09-09 | Updated KNOW-security-github-mcp-server-min-version from FIND-20260909-003 — raised the adoption pin from v1.12.0+ to v1.12.1+ (OAuth protected-resource metadata advertised extra scopes on 1.12.0; 1.12.1 advertises only default scopes). Write-safety / ruleset-tool contract from 1.12.0 is unchanged. |
| 2026-09-05 | Expired SIG-20260822-002 (BRIDGEHEAD npm typosquat) on default 14-day expiry with no named-consumer exposure and no durable lockfile/allowlist rule. |
| 2026-09-04 | Updated KNOW-security-github-mcp-server-min-version from FIND-20260904-004 — raised the adoption pin from v1.10.0+ to v1.12.0+ (safer writes: pin merge HEADs, recover file SHAs, least-privilege `public_repo`, dropped-label detection; plus ruleset/custom-property tools). 1.11.0 stayed a no-op pin refine; 1.12.0 is the hardening step the note said to re-check. |
| 2026-08-29 | Dropped FIND-20260829-006 (CVE-2026-75130, critical unpatched prompt-injection in Context7 MCP doc server) — security filter fails on named-consumer: no portfolio project (JARVIS/ProjectBrain/Ledger/careerops/ravens) runs Context7 or any docs-serving MCP server today, so there is no secrets/auth/data-location decision to change; the general "treat MCP free-text/custom-instruction fields as untrusted" principle is already this automation's own default posture — revisit if a consumer adopts a docs-serving MCP server |
| 2026-08-28 | Dropped FIND-20260828-004 (GitHub MCP Server 1.11.0 per-call OAuth scope checks) — refines but does not change the existing v1.10.0+ pin; GitHub/OSS filter fails on named-consumer (no portfolio project adopts `github-mcp-server` today, per the existing note's own Limits) — revisit when a consumer actually adopts the server |
| 2026-08-27 | Opened SIG-20260827-003 from FIND-20260827-004 (Anthropic unified Claude memory, chat + Cowork, default-exclude sensitive topics — reference pattern for JARVIS/ProjectBrain, no consumer decision yet) |
| 2026-08-22 | Opened SIG-20260822-002 from FIND-20260822-005 (BRIDGEHEAD npm typosquat WSL→Windows crypto-wallet stealer) |
| 2026-08-21 | Promoted KNOW-security-github-mcp-server-min-version from FIND-20260821-006 |
| 2026-08-17 | Domain hub created |
