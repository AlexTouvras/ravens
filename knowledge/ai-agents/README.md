---
schema: ravens.domain-hub/v1
domain: ai-agents
updated: 2026-11-30
status: active
---

# AI / agents

Frameworks, protocols (MCP / A2A), and Cursor agent patterns that change delivery choices on the field card and in ProjectBrain / JARVIS.

## Current guidance

- Prefer MCP `2026-07-28` stateless request/response + CIMD over session handshake / DCR — [mcp-2026-07-28-stateless](./mcp-2026-07-28-stateless.md)
- Prefer Cursor Agent Skills as the portable, version-controlled extension layer over duplicated rules/commands — [cursor-skills-portable-extension](./cursor-skills-portable-extension.md)

## Active signals

- [SIG-20260908-001](../../signals/SIG-20260908-001.md) — Microsoft Agent Framework Python 1.26.0 requires Copilot CLI 1.0.85 and a 30-second Hyperlight budget
- [SIG-20261116-001](../../signals/SIG-20261116-001.md) — Pydantic AI 2.69.0 folds RequestInput into HandleDeferredToolCalls
- [SIG-20261130-001](../../signals/SIG-20261130-001.md) — Pydantic AI 2.77.0 skips a missing skill library and rejects some GPT tool calls before send

## Note index

| Slug | Title | Updated | Status |
|------|-------|---------|--------|
| mcp-2026-07-28-stateless | MCP 2026-07-28 is a stateless request/response core | 2026-08-11 | active |
| cursor-skills-portable-extension | Prefer Cursor Agent Skills as the portable extension layer | 2026-08-12 | active |

## Changelog

| Date | Change |
|------|--------|
| 2026-11-30 | Opened SIG-20261130-001 from FIND-20261130-001 (pydantic-ai v2.77.0: `Skills(...)` skips a missing library path unless `missing_directories='error'`; GPT-5.4 and GPT-5.6 tool calls with reasoning on raise `ModelRequestRejectedError` before send). New skill-path and fallback contract — does not change SIG-20261116-001. Logged FIND-20261130-004 on SIG-20260908-001: Microsoft says the repository stays offline and the evaluate pin stays 1.26.0. Expiry date is today. Left watching. The supply-chain hold is SIG-20261123-004. |
| 2026-11-23 | Updated SIG-20261116-001 from FIND-20261123-001 — pydantic-ai v2.69.0 folds `RequestInput` into `HandleDeferredToolCalls`; the handler can take a resume token. 2.68.0 max_tokens fallback unchanged. Same approval path — no second SIG. Harness 0.70.0 event-loop fixes are SIG-20261123-005. Logged on SIG-20260908-001 that PyPI 1.26.1 and 1.26.2 were a credential stealer (SIG-20261123-004); the evaluate pin stays 1.26.0. |
| 2026-11-16 | Updated SIG-20260908-001 from FIND-20261116-001 — raised the evaluate pin from microsoft/agent-framework python-1.25.0 to python-1.26.0 (Copilot CLI 1.0.85 or later, or startup fails; Hyperlight guests stop at 30 seconds unless the timeout is raised; experimental memory classes deprecated for removal after 31 Dec 2026; `FileMemoryProvider` does not migrate existing files). 1.25.0 Python 3.11 and MCP discovery contract unchanged. Same pin — no second SIG. Opened SIG-20261116-001 from FIND-20261116-002 (pydantic-ai v2.68.0: `RequestInput` asks for approvals inside the run; `ModelFallback` moves on when `max_tokens` cuts the response). Does not reopen expired SIG-20261019-001. |
| 2026-11-09 | Updated SIG-20260908-001 from FIND-20261109-001 — raised the evaluate pin from microsoft/agent-framework python-1.24.0 to python-1.25.0 (Python 3.10 can no longer install; Python 3.11 or later required; MCP discovery capped at 100 pages and 1,000 items; framework-owned request timeout 30 seconds; live workflow sessions bound to one authorization scope; declarative handlers open a fresh MCP session per call). 1.24.0 approval-mode and Redis-index contract unchanged. Same pin — no second SIG. Expired SIG-20261019-001 (Pydantic AI ApprovalReviewer) — 2 Nov window passed; no named-consumer adoption; v2.66.0 schema advisory is SIG-20261109-003 and does not reopen this approval path. |
| 2026-11-02 | Updated SIG-20260908-001 from FIND-20261102-001 — raised the evaluate pin from microsoft/agent-framework python-1.23.0 to python-1.24.0 (Python 3.11 is the supported baseline; Python 3.10 install remains permitted but is not guaranteed; explicit default approval mode for local MCP tools outside the per-tool lists; beta Redis context index must be rebuilt, not overwritten). 1.23.0 MCP 2.x / AG-UI auth contract unchanged. Same pin — no second SIG. Expired SIG-20261012-001 (Pydantic AI 2.55.0 Python 3.11 floor) — 26 Oct window passed; no named-consumer pin; unfiled v2.62.0–v2.64.0 notes do not raise that floor. Left SIG-20261019-001 watching on its 2026-11-02 expiry date. |
| 2026-10-26 | Updated SIG-20260908-001 from FIND-20261026-001 — raised the evaluate pin from microsoft/agent-framework python-1.22.0 to python-1.23.0 (MCP 2.x transports, errors, schemas, and lifecycle; AG-UI endpoint registration needs an explicit authorization scope or single-user declaration; Docker shell `extra_run_args` renamed `unsafe_extra_run_args`). 1.22.0 persisted-state contract unchanged. Same pin — no second SIG. Expired SIG-20261005-001 (Google ADK 2.11.0) — 19 Oct window passed; no named-consumer pin; unfiled v2.13.0 telemetry default does not reopen the HITL contract. Left SIG-20261012-001 watching on its 2026-10-26 expiry date; v2.58.0 is SIG-20261026-003 and does not raise the Python 3.11 floor. |
| 2026-10-19 | Opened SIG-20261019-001 from FIND-20261019-001 (pydantic-ai v2.57.0: harness `ApprovalReviewer` lets a model approve low-risk tool calls before a person sees them; attach explicitly; a `no` answer approves; other outcomes stay with the person). New approval-path contract — does not raise the Python 3.11 floor on SIG-20261012-001. Updated SIG-20260908-001 from FIND-20261019-002 — raised the evaluate pin from microsoft/agent-framework python-1.21.0 to python-1.22.0 (persisted `Content` / response-update records: pre-1.22 runtimes cannot read new `hosted` or `merge_mode` records; do not mix workers on the same affected store). 1.21.0 session-isolation / full-buffer Purview contract unchanged. Expired SIG-20260928-001 (Cursor Rollouts / Security Review) — 12 Oct window passed; no named-consumer enablement. |
| 2026-10-12 | Opened SIG-20261012-001 from FIND-20261012-001 (pydantic-ai v2.55.0: Python 3.11 floor; Python 3.10 resolves to ≤2.54.0; default durable `run_id` and `conversation_id` stay stable on re-execution). New install/identity contract — does not reopen expired SIG-20260831-002. Updated SIG-20260908-001 from FIND-20261012-002 — raised the evaluate pin from microsoft/agent-framework python-1.20.0 to python-1.21.0 (tool-agent provider session isolation; full-buffer Purview on streams). 1.20.0 fail-closed approval / session-scoped file-access contract unchanged. |
| 2026-10-05 | Opened SIG-20261005-001 from FIND-20261005-001 (google/adk-python v2.11.0: workflow tool nodes pause via RequestInput; abort_signal cancels the run; MCP SDK 2.x still opt-in). New HITL/cancel contract — does not reopen expired SIG-20260912-001 (2.9.0 resume/GCS; 2.10.0 still does not). Updated SIG-20260908-001 from FIND-20261005-002 — raised the evaluate pin from microsoft/agent-framework python-1.19.0 to python-1.20.0 (fail-closed unresolved approvals; session-scoped file access; Foundry hosting breaking). 1.19.0 cookie / ZIP / per-invocation session contract unchanged. |
| 2026-09-28 | Opened SIG-20260928-001 from FIND-20260928-001 (Cursor 23 Sep changelog: Rollouts deploy-health monitor + Security Review exploitable-bug PR comments; Teams/Enterprise; Rollouts will not merge or roll back alone). Signal until HITL / enablement settles. Expired SIG-20260909-001 (OpenAI Agents 0.22.2), SIG-20260911-001 (Cursor Projects), and SIG-20260912-001 (Google ADK 2.9.0) on default 14-day expiry — no named-consumer pin; 0.22.3 and ADK 2.10.0 do not reopen those contracts; Rollouts is a separate last-mile surface, not a Projects re-open. |
| 2026-09-21 | Updated SIG-20260908-001 from FIND-20260921-001 — raised the evaluate pin from microsoft/agent-framework python-1.18.0 to python-1.19.0 (explicit HTTP cookie persistence; ZIP-only MCP skill archives; per-invocation provider MCP sessions). 1.18.0 SecretString / Lab / Foundry-checkpoint contract unchanged. Expired SIG-20260903-002 (Cursor Self-Hosted Machines) and SIG-20260904-001 (LangChain 1.4.0 MCPAdapter) on default 14-day expiry — no named-consumer adoption; langchain==1.4.2 is an adapter patch, not a new contract. |
| 2026-09-12 | Opened SIG-20260912-001 from FIND-20260912-001 (google/adk-python v2.9.0: FallbackModel failover, YAML graphs, MCP SDK 2.x opt-in; breaking failed-node resume re-run, GCS `local_file_root`, InMemory `SessionNotFoundError`; Apache-2.0; evaluate this month). Expired SIG-20260829-003 (Cursor Origin) on default 14-day expiry — no named-consumer adoption. |
| 2026-09-11 | Opened SIG-20260911-001 from FIND-20260911-001 (Cursor Projects 10 Sep changelog: coordinator plans/delegates/returns work, shared context, Slack/schedule/PR subscriptions; beta; signal until HITL rules settle). Updated SIG-20260908-001 from FIND-20260911-002 — raised the evaluate pin from microsoft/agent-framework python-1.17.0 to python-1.18.0 (`SecretString` masked wrapper; Lab removed from `core[all]`; Foundry checkpoint allowlist). 1.17.0 middleware / `agent-hooks` contract unchanged. |
| 2026-09-10 | Updated SIG-20260909-001 from FIND-20260910-001 — raised the evaluate pin from openai/openai-agents-python v0.22.1 to v0.22.2 (`fix(sandbox): prevent UnixLocal file API symlink races`). MCP-guardrail contract unchanged; still signal-only until a consumer adopts. |
| 2026-09-09 | Opened SIG-20260909-001 from FIND-20260909-001 (openai/openai-agents-python v0.22.1: server-wide MCP tool guardrails + Unix-local sandbox isolation; MIT; evaluate this month, not a prefer/avoid pin). |
| 2026-09-08 | Opened SIG-20260908-001 from FIND-20260908-001 (microsoft/agent-framework python-1.17.0: breaking sequence-only middleware + `agent-hooks` extra removed; MIT; evaluate this month, not a prefer/avoid pin). |
| 2026-09-06 | Expired SIG-20260823-001 (Agent Plugins 1.0.0) on default 14-day expiry — no v1.1, no named-consumer packaging decision; Cursor Skills prefer-rule unchanged. |
| 2026-09-05 | Expired SIG-20260822-001 (SEP-2640 skills-over-MCP draft) on default 14-day expiry with no further draft churn or SDK convergence; standing Cursor Skills prefer-rule unchanged. |
| 2026-09-04 | Opened SIG-20260904-001 from FIND-20260904-003 (LangChain 1.4.0 first-party `langchain.mcp` / `MCPAdapter`; GitHub/OSS signal until a consumer pins it). Revisited SIG-20260831-002 — Huginn noted Pydantic AI 2.39.0 as a model-catalog increment, not a new clone-vs-build SIG. |
| 2026-09-03 | Opened SIG-20260903-002 from FIND-20260903-002 (Cursor Self-Hosted Machines, 2 Sep changelog — tool execution on a worker you manage; signal until a named consumer adopts or requires it) |
| 2026-09-01 | Revisited SIG-20260831-002 — Huginn noted Pydantic AI 2.37.0 as a durable-execution bugfix follow-on; no new clone-vs-build SIG |
| 2026-08-31 | Opened SIG-20260831-002 from FIND-20260831-002 (Pydantic AI 2.36.0 public durable-execution backend API + required `@durable_operation` name; GitHub/OSS signal until a consumer adopts a pin) |
| 2026-08-29 | Opened SIG-20260829-003 from FIND-20260829-003 (Cursor Origin removes the GitHub prerequisite for starting a cloud agent — new bootstrap capability, no adoption decision yet) |
| 2026-08-26 | Expired SIG-20260812-001 (Cursor Automations `/automate`/triggers) — hit default expiry with no field-card HITL rule or ravens Subscriptions/`/goal` migration decision |
| 2026-08-25 | Expired SIG-20260811-001 (no fresh Workspace-write mutation reports or HITL rule in the intervening two weeks) |
| 2026-08-23 | Opened SIG-20260823-001 from FIND-20260823-002 (Agent Plugins 1.0.0 cross-vendor packaging spec); linked FIND-20260823-001 into SIG-20260812-001 — same 19 Aug Cursor changelog, no new SIG |
| 2026-08-22 | Opened SIG-20260822-001 from FIND-20260822-001 (SEP-2640 skills-over-MCP draft churn; corroborates existing cursor-skills-portable-extension guidance) |
| 2026-08-21 | Linked FIND-20260821-001 (Cursor Subscriptions + `/goal`) into SIG-20260812-001 — same watch item, no new SIG |
| 2026-08-12 | Promoted KNOW-ai-agents-cursor-skills-portable-extension; opened SIG-20260812-001 |
| 2026-08-11 | Promoted KNOW-ai-agents-mcp-2026-07-28-stateless; opened SIG-20260811-001 |
| 2026-08-10 | Domain hub created (foundation) |
