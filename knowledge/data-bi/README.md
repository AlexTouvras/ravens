---
schema: ravens.domain-hub/v1
domain: data-bi
updated: 2026-12-14
status: active
---

# Data / BI

Microsoft Fabric, Power BI / PBIR, semantic models, and analytics patterns used in the Nordic Boardroom portfolio.

## Current guidance

- Prefer Direct Lake on OneLake for new semantic models; design to avoid DirectQuery fallback — Direct Lake now also supports calculated columns and schema/data/table-level refresh control (Aug 2026) — [direct-lake-onelake-preferred](./direct-lake-onelake-preferred.md)
- Use DAX user-defined functions (`FUNCTION`) at compat 1702+ to centralize shared measure logic, and use the Power BI Modeling MCP server + an AI assistant to auto-generate PASS/FAIL regression tests for those measures — [dax-udfs-ga-compat-1702](./dax-udfs-ga-compat-1702.md)
- Fabric App consumers need only Read on the underlying semantic model (Build stays author-only) — re-review app-audience grants that were over-provisioned to Build — [fabric-apps-read-permission](./fabric-apps-read-permission.md)
- Edit PBIP projects (PBIR/TMDL) directly in VS Code via Desktop's built-in entry point, and rely on Desktop's instant-reload detection for external changes — both GA as of the August 2026 update — [pbip-vscode-instant-reload-ga](./pbip-vscode-instant-reload-ga.md)
- New reports start on the Fluent 2 base theme by default; use the Theme pane (GA) for base theme, palette, text, and visual/page property changes, and audit existing templates against the new default before the next board — [theme-pane-fluent2-default-ga](./theme-pane-fluent2-default-ga.md)
- Author semantic models with one Power BI Authoring MCP deployment: hosted preview for Fabric workspace models, local for Desktop, PBIP, service principals, transactions, and traces — do not register both — [powerbi-authoring-mcp-hosted-vs-local](./powerbi-authoring-mcp-hosted-vs-local.md)
- DirectQuery models can be authored in the service, except SAP HANA (relational), cubes, and Blank Query; an Import save in the web editor does not switch back — [directquery-service-authoring-one-way](./directquery-service-authoring-one-way.md)
- Power BI Desktop from March 2026 or earlier cannot save or share to OneDrive or SharePoint from October 2026; update Desktop, and do not use a personal OneDrive account — [desktop-onedrive-save-post-march-2026](./desktop-onedrive-save-post-march-2026.md)
- Read-only Copilot and Microsoft MCP access to a semantic model stays on until a write owner turns the model setting off — [copilot-readonly-mcp-default-on](./copilot-readonly-mcp-default-on.md)
- Save a DAX calculation contract before an assistant writes the measure; validate the DAX before production — [dax-contract-before-ai-measure](./dax-contract-before-ai-measure.md)

## Active signals

- [SIG-20261109-001](../../signals/SIG-20261109-001.md) — skills-for-fabric 0.3.25 authors Data Agent templates on the agent, not the model
- [SIG-20261123-001](../../signals/SIG-20261123-001.md) — Copilot tenant defaults flip on 8 Dec 2026; standalone and App Copilot retire 15 Jan 2027

## Note index

| Slug | Title | Updated | Status |
|------|-------|---------|--------|
| direct-lake-onelake-preferred | Prefer Direct Lake on OneLake over SQL-endpoint Direct Lake | 2026-08-22 | active |
| dax-udfs-ga-compat-1702 | Use DAX user-defined functions at compat 1702+ | 2026-08-27 | active |
| fabric-apps-read-permission | Fabric App consumers only need Read on the underlying semantic model | 2026-08-26 | active |
| pbip-vscode-instant-reload-ga | PBIP instant-reload and built-in VS Code entry point are GA | 2026-08-28 | active |
| theme-pane-fluent2-default-ga | Theme pane and the Fluent 2 default theme are GA | 2026-08-29 | active |
| powerbi-authoring-mcp-hosted-vs-local | Power BI Authoring MCP — hosted for Fabric models, local for Desktop and PBIP | 2026-10-05 | active |
| directquery-service-authoring-one-way | DirectQuery models can be authored in the service; an Import save does not switch back | 2026-10-05 | active |
| desktop-onedrive-save-post-march-2026 | Power BI Desktop from March 2026 or earlier cannot save to OneDrive or SharePoint | 2026-10-12 | active |
| copilot-readonly-mcp-default-on | Read-only Copilot and Microsoft MCP access stays on until a write owner turns it off | 2026-10-12 | active |
| dax-contract-before-ai-measure | Write the DAX calculation contract before an assistant writes the measure | 2026-10-12 | active |

## Changelog

| Date | Change |
|------|--------|
| 2026-12-14 | Updated SIG-20261109-001 from FIND-20261214-001 — raised the evaluate pin from skills-for-fabric 0.3.23 to 0.3.25 (`context-authoring-cli` in `fabric-iq` authors semantic-model topics and Data Agent SQL/DAX/KQL templates; templates are saved on the Data Agent, not the model; Python 3 and Azure CLI, no PowerShell required). 0.3.23 plan-cli and 0.3.21 ontology-cli contracts unchanged. v0.3.24 is the prior tag the same day. Same repo — no second SIG. Does not reopen expired SIG-20260907-001. Expired SIG-20261123-002 (TEXTCONTAINS) — 7 Dec window passed; preview limits unchanged. Direct Lake, UDF, and calculation-contract notes unchanged. |
| 2026-12-07 | Left SIG-20261109-001 and SIG-20261123-002 watching. Both expire today. Inbox says skills-for-fabric is still v0.3.23 and sqlbi.com/articles yielded no new article. Direct Lake, UDF, and calculation-contract notes unchanged. |
| 2026-11-30 | Updated SIG-20261123-001 from FIND-20261130-002 (Microsoft Learn living page: Microsoft Copilot tenant setting turns on by default on 8 Dec 2026; standalone turns off by default the same day; standalone and App Copilot retire 15 Jan 2027; report pane is not part of that retirement). Same retirement — no second SIG. Does not change the read-only Copilot setting, the Direct Lake prefer-rule, or the semantic-view half of the signal. |
| 2026-11-23 | Updated SIG-20261109-001 from FIND-20261123-002 — raised the evaluate pin from skills-for-fabric 0.3.21 to 0.3.23 (`plan-cli` edits Fabric Plan items and does not calculate new figures; `fabric-policies-cli` runs only after approval). 0.3.21 ontology-cli contract unchanged. Same repo — no second SIG. Opened SIG-20261123-001 from FIND-20261123-003 (November 2026 Learn page: standalone and app-scoped Copilot end in January 2027; semantic views in preview publish a read-only Direct Lake model). Does not change the read-only Copilot setting or the Direct Lake prefer-rule. Opened SIG-20261123-002 from FIND-20261123-004 (SQLBI 16 Nov: `TEXTCONTAINS` needs `fullTextIndexingBehavior` at compat 1708; still in preview). Does not change the UDF or calculation-contract notes. Expired SIG-20261026-001 (DAX Lib MCP 0.2.0) — 16 Nov window passed; no newer pin. |
| 2026-11-16 | Left SIG-20261026-001 watching on its 2026-11-16 expiry date. Inbox says daxlib/daxlib-mcp is still v0.2.0. UDF, calculation-contract, and authoring-MCP notes unchanged. |
| 2026-11-09 | Opened SIG-20261109-001 from FIND-20261109-002 (skills-for-fabric v0.3.21: breaking rename `fabriciq-ontology-cli` → `ontology-cli`; V2 questions need delegated user sign-in; service principals unsupported; V1 natural-language consumption stops). Does not reopen expired SIG-20260907-001. Does not change the Direct Lake, UDF, or authoring-MCP notes. Expired SIG-20261019-002 (Power BI Gantt preview) — 2 Nov window passed; no portfolio trial. |
| 2026-11-02 | Updated SIG-20261026-001 from FIND-20261102-002 — raised the evaluate pin from daxlib/daxlib-mcp 0.1.0 to 0.2.0 (`get_function_definitions` returns a DEFINE block for a query without writing the model; `install_package` warns when a dependency package is missing). 0.1.0 write / no-save / Windows x64 / compat-1702 limits unchanged. Does not change the UDF, calculation-contract, or authoring-MCP notes. Left SIG-20261019-002 watching on its 2026-11-02 expiry date. |
| 2026-10-26 | Opened SIG-20261026-001 from FIND-20261026-002 (SQLBI 22 Oct: DAX Lib MCP 0.1.0 writes a package’s original functions into an open Windows Desktop model; same-name function replaced; file not saved; compat 1702). Evaluate this month — does not change the UDF, calculation-contract, or authoring-MCP notes. Expired SIG-20261005-003 (ApproximateDistinctCount) — 19 Oct window passed; Learn still not the source. |
| 2026-10-19 | Opened SIG-20261019-002 from FIND-20261019-003 (Microsoft Learn: Gantt visual in preview; blank End draws a milestone; up to 1,000 rows; auto-scale no finer than days). Preview cap — signal until the visual leaves preview. |
| 2026-10-12 | Promoted KNOW-data-bi-desktop-onedrive-save-post-march-2026 from FIND-20261012-003 (Microsoft Learn: from October 2026, Desktop builds from March 2026 or earlier lose OneDrive/SharePoint save and share; .PBIX only; personal OneDrive unsupported). Promoted KNOW-data-bi-copilot-readonly-mcp-default-on from FIND-20261012-004 (Microsoft Learn: read-only Copilot and Microsoft MCP access is on until a write owner disables the model setting; not the authoring-MCP deployment choice). Promoted KNOW-data-bi-dax-contract-before-ai-measure from FIND-20261012-005 (SQLBI 5 Oct 2026: save the calculation contract before the assistant writes the measure; validate before production; not the UDF regression-test note). |
| 2026-10-05 | Promoted KNOW-data-bi-powerbi-authoring-mcp-hosted-vs-local from FIND-20261005-003 (Microsoft Learn: hosted preview authoring MCP for Fabric workspace models; local required for Desktop, PBIP/TMDL, service principal, transactions, and traces; do not register both; macOS uses hosted). Promoted KNOW-data-bi-directquery-service-authoring-one-way from FIND-20261005-004 (Microsoft Learn: author DirectQuery in the service except SAP HANA relational, cubes, and Blank Query; web editor Import save does not switch back). Opened SIG-20261005-003 from FIND-20261005-005 (Chris Webb: ApproximateDistinctCount on Import and Direct Lake; one-model ~1.6% gap; exact switch stays). Expired SIG-20260907-001 (skills-for-fabric 0.3.17) on its 2026-10-05 expiry — inbox noted v0.3.18 is not a new install contract; no consumer pin. |
| 2026-09-21 | Updated SIG-20260907-001 from FIND-20260921-002 — raised the evaluate pin from microsoft/skills-for-fabric v0.3.16 to v0.3.17 (`powerbi-report-cli` merge of the four report skills; FabricIQ host/header move; `ResolveFabricItem`). 0.3.16 single-skill APM / Azure CLI reuse still in the evaluate set. |
| 2026-09-13 | Expired SIG-20260830-003 (Power BI Copilot bookmark-hidden visuals) on default 14-day expiry — no report check and no durable authoring rule. |
| 2026-09-11 | Updated SIG-20260907-001 from FIND-20260911-003 — raised the evaluate pin from microsoft/skills-for-fabric v0.3.15 to v0.3.16 (single-skill `apm install --skill`; Azure CLI reuse for remote MCP; no second OAuth app). 0.3.15 OneLake / Capacity Metrics workflows still in the evaluate set. |
| 2026-09-07 | Opened SIG-20260907-001 from FIND-20260907-002 (microsoft/skills-for-fabric v0.3.15: onelake-catalog-govern-cli + read-only Capacity Metrics workflow in sqldw-cli; MIT; evaluate this month, not a prefer/avoid pin) |
| 2026-08-30 | Opened SIG-20260830-003 from FIND-20260830-004 (Microsoft Learn August 2026 update: Copilot Summary/Narrative can read display-only bookmark-hidden visuals; capability landing, not yet a delivery rule) |
| 2026-08-29 | Promoted KNOW-data-bi-theme-pane-fluent2-default-ga from FIND-20260829-004 (Microsoft Learn August 2026 update: Fluent 2 base theme becomes the new-report default, Theme pane reaches GA, font overrides removed from base theme) |
| 2026-08-28 | Promoted KNOW-data-bi-pbip-vscode-instant-reload-ga from SIG-20260821-001 + FIND-20260828-003 (Microsoft Learn August 2026 update: PBIP instant-reload + built-in VS Code entry point ship GA, no preview flag) |
| 2026-08-27 | Updated KNOW-data-bi-dax-udfs-ga-compat-1702 with FIND-20260827-003 (SQLBI, 24 Aug 2026: AI + Power BI Modeling MCP server auto-generates DAX UDF-based regression tests for measures) |
| 2026-08-26 | Promoted KNOW-data-bi-fabric-apps-read-permission from FIND-20260826-004 (Microsoft Learn, Aug 2026 update: Fabric App consumers need only Read, not Build); expired SIG-20260812-002 (TMDL View/Model Options) — hit its 2026-08-26 default expiry with no team decision on web-vs-Desktop modeling |
| 2026-08-25 | Dropped FIND-20260825-004 (per-table Direct Lake → Import Storage-mode switch) — Gate 0 fails: `source_url` (community.fabric.microsoft.com) returns 403 to Muninn's fetch tools and the Wayback snapshot did not render verifiable article content, so the claim could not be confirmed attributable to the source (same pattern as FIND-20260812-004); expired SIG-20260811-002 (Copilot-in-Excel feature stayed niche, no consumer pull) |
| 2026-08-22 | Updated KNOW-data-bi-direct-lake-onelake-preferred with FIND-20260822-002 (Direct Lake calculated-column support GA, schema/data/table-level refresh control — same August 2026 update page as SIG-20260821-001) |
| 2026-08-21 | Opened SIG-20260821-001 from FIND-20260821-002 (Power BI PBIP + VS Code dev-loop speedups) |
| 2026-08-12 | Promoted KNOW-data-bi-dax-udfs-ga-compat-1702; opened SIG-20260812-002; dropped FIND-20260812-004 (PBIR Feature Summary URL 403 / Gate 0) |
| 2026-08-11 | Promoted KNOW-data-bi-direct-lake-onelake-preferred; opened SIG-20260811-002; dropped FIND-20260811-003 (settings-pane UI chrome) |
| 2026-08-10 | Domain hub created (foundation) |
