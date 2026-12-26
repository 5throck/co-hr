---
sync_version: 1
content_hash: 05729511676bb912d482fb416ace0611b61aba1a03038ed10605085cb647b41e
---

# co-hr

> **Language**: **English** · [한국어](README_ko.md)
> **Status**: ⚠️ Beta — v0.1.0
> HR & Labor Relations Multi AI Team - labor-law compliance for the target jurisdiction (country profiles under docs/countries/) + HRM/HRD + org design + change management consulting

## Overview

HR & Labor Relations Multi AI Team - labor-law compliance for the target jurisdiction (country profiles under docs/countries/) + HRM/HRD + org design + change management consulting. See docs/context.md for full architecture and standards.

## What's New (2026-11)

- **Template sync v0.31.0** (2026-11-27) — 34 files delivered from the workspace template line.
- **Template sync v0.30.0** (2026-11-18) — 285 files delivered (largest delivery wave this month).
- **Template sync v0.27.0** (2026-11-01) — 27 files delivered.
- **README refreshed to current capabilities** (2026-11-29) — 12-skill HR domain inventory filled in (descriptions were empty), 4-phase engagement methodology and Korea public-data skills documented.

## Quick Start

This is a beta variant of the workspace template. It inherits from `templates/common` and includes variant-specific customizations.

### For Claude Code users:

See `CLAUDE.md` for detailed instructions.

### For Gemini CLI users:

See `GEMINI.md` for detailed instructions.

## Team Mission

**Mission:** HR & Labor Relations Multi AI Team - labor-law compliance for the target jurisdiction (country profiles under docs/countries/) + HRM/HRD + org design + change management consulting

**Engagement methodology:** Four-phase lifecycle — Phase 0 intake → Phase 1 research & diagnosis → Phase 2 design → Phase 3 validation & delivery.

## Meet the AI Team

Your partners consist of specialized agents, each with a distinct role. The **Project Manager (PM)** is your single point of entry—they orchestrate the rest of the team.

| Agent | Role | Tier | Model |
|-------|------|------|-------|
| **PM** | Project Manager — workflow orchestration, dispatch, quality gates | medium | inherit |
| **career-succession-consultant** | Career pathing, 9-box talent review, succession bench strength, leadership pipelines (HRD) | medium | inherit |
| **change-management-partner** | Change management for restructuring / HR system rollouts — stakeholder alignment, resistance analysis, readiness | medium | inherit |
| **compensation-benefits-analyst** | Wage structures, incentive schemes, benefits programs, compensation benchmarking | medium | inherit |
| **data-analyst** | Workforce statistics, turnover/conversion, labor-cost analysis, HR dashboards | medium | inherit |
| **labor-compliance-analyst** | Labor-law compliance review against the active country profile's statute families | medium | inherit |
| **labor-relations-specialist** | Responses to labor-relations-authority proceedings (unfair dismissal / unfair labor practices) | medium | inherit |
| **learning-development-specialist** | Training systems, competency models, curriculum design and operations (HRD) | medium | inherit |
| **org-design-consultant** | Org structure, job architecture, workforce planning, restructuring design | medium | inherit |
| **performance-management-consultant** | Evaluation systems, KPI/OKR frameworks, feedback and calibration processes | medium | inherit |
| **safety-health-officer** | Occupational safety & health (OSH) compliance review | medium | inherit |
| **talent-acquisition-specialist** | Recruiting strategy, sourcing channels, selection processes, talent pipelines | medium | inherit |
| **i18n-specialist** | Locale documentation, translation zones, language-policy enforcement, Korean plain-language output | medium | inherit |

Additional delivered definitions in `agents/`: `automation-engineer`, `contract-gate-engineer`, `design-system-lead`, `public-data-analyst` (operates the Korea public-data gateway skills — key setup, endpoint behaviour, source citation).

## Capabilities — Skills Inventory

54 registered skills (`skills/SKILLS.md`); 12 of them are co-hr domain skills, 6 are the Korea public-data gateway skills, the rest are common workspace skills.

### HR Consulting Domain

| Skill | What it does |
|-------|--------------|
| `labor-compliance-audit` | Per-engagement compliance audit checklist from the active country profile's statute families, severity-ranked gaps |
| `career-path-succession-planning` | Career path architecture, 9-box talent review, succession bench strength, retention-risk flagging |
| `compensation-benchmarking` | Job evaluation, market benchmarking, pay structure / incentive / benefits design, pay equity checks |
| `competency-modeling` | Competency definitions with behavioral anchors, proficiency leveling, assessment design |
| `consulting-report-writing` | McKinsey/BCG-style client deliverables — the quality floor for all client-facing reports |
| `hr-metrics-analysis` | Reproducible HR metrics, causal driver hypotheses, dashboard specs, benchmarking guardrails |
| `learning-curriculum-design` | Training needs analysis, curriculum architecture, Kirkpatrick evaluation planning |
| `org-design-framework` | Design principles, job architecture, scenario workforce planning, restructuring processes |
| `org-readiness-assessment` | Change-absorption readiness scores, capability gap analysis, change cost estimates |
| `performance-system-design` | Evaluation framework selection, goal cascade, rating/calibration, compensation linkage |
| `stakeholder-alignment` | Stakeholder mapping, resistance analysis, influence-interest prioritization, communication strategy |
| `talent-acquisition-strategy` | Role/headcount intake, sourcing strategy, bias-mitigated selection design, funnel metrics |

### Korea Public-Data API Skills

| Skill | Source |
|-------|--------|
| `k-dart` | FSS DART OpenAPI — corporate disclosures, financial statements |
| `k-ecos` | Bank of Korea ECOS — base rate, FX, money supply, GDP, 100 key indicators |
| `k-kosis` | Statistics Korea KOSIS — population, price indices, macro indicators |
| `k-krx` | KRX Data Marketplace — KOSPI/KOSDAQ trading, ETF/ETN, bonds, derivatives |
| `k-law` | Ministry of Government Legislation — statutes, precedents, ordinances |
| `k-opendata` | data.go.kr gateway — dozens of agency Open APIs under one key system |

Common workspace skills (security, design, documentation, i18n, lifecycle/sync governance) are also delivered — see `skills/SKILLS.md` for the full registry.

## How to Collaborate

Working with us is structured to maximize quality and prevent collisions. Here is our standard workflow:

### A. The PM Gateway

Always start your requests by talking to the **PM**. Do not invoke specialist agents directly. The PM will analyze your request and bring in the right experts.

### B. Standard Workflow Phases

1. **Team Assembly:** The PM creates specialized agents/skills if required.
2. **Triage:** The PM classifies the request; dispatches read-only agents in parallel.
3. **Analysis:** The PM synthesizes findings into requirements + acceptance criteria.
4. **Design:** An architect produces an implementation plan + ADR.
5. **Implementation:** Specialists implement; the PM loops up to 3× on failures.
6. **Finalization:** The PM logs decisions; runs `/sync`; opens a PR.

### C. Available Commands

Our daily operations are driven by slash commands (registered as Skills by Claude Code and Gemini CLI):

- `/sync "feat: ..."` — Full pipeline: memlog → changelog → audit → commit → PR.
- `/changelog "..."` — Add an entry to `CHANGELOG.md`.
- `/memlog "summary"` — Append a summary to today's session log.
- `/meeting` — retired 2026-09-26; invoke the `meeting-facilitation` skill explicitly for a structured, inline multi-agent discussion.

## Automation & Scripts

Scripts are Bun/TypeScript, registered in `scripts/SCRIPTS.md`. Common entry points (`bun run <alias>`):

- `bun run audit` — workspace audit gate (`scripts/audit.ts`).
- `bun run dev-sync` — the single mandatory commit/push/PR pathway (`scripts/dev-sync.ts`).
- `bun run qa-gate` — quality-gate battery before landing.
- `bun run test` / `test:unit` / `test:e2e` / `test:full` — template-infrastructure suites via `scripts/test-runner.ts`.
- `bun run agent:create|agent:list|agent:delete|agent:verify` — agent roster management.
- `bun run readme-lifecycle-audit` / `translate-readme` — README lifecycle and EN↔KO parity.

## Testing & CI

- **Local suites**: `bun scripts/test-runner.ts` (unit / integration / scenarios) — the runner is the CI surface; no project-specific cases are currently registered.
- **CI** (`.github/workflows/ci.yml`): **Documentation Audit** (`bun scripts/audit.ts`), **Dependency Audit** (vulnerability scan + external-dependency manifest gate), **Secret Scan** (gitleaks), **Unit Tests** (multi-OS matrix). Manual full runs via `workflow_dispatch`.

## Documentation Map

| Path | Contents |
|------|----------|
| `docs/context.md` / `docs/co-hr.context.md` | Architecture SSOT — stack, workflow, agent system |
| `docs/engagement-orchestration.md` | Four-phase engagement orchestration |
| `docs/phase-definitions.md` | Phase definitions |
| `docs/iso-30414-metrics-mapping.md` | ISO 30414 human-capital reporting metrics mapping |
| `docs/metric-dictionary-schema.md` / `.json` | HR metric dictionary schema |
| `docs/countries/KR.md` | Korea country profile (supported: KR) |
| `docs/user-guide.md` / `docs/user-guide_ko.md` | User guide (EN/KO pair) |
| `docs/security.md` | Security policies and reporting |
| `schemas/` | JSON schemas: artifact, decision, evidence, graph-delta, process, RACI |
| `process/stages.yaml`, `governance/raci.yaml`, `decisions/gates.yaml` | Engagement stages, RACI, gate definitions (declared in `variant.json` `process_manifest`) |
| `docs/designs/`, `docs/specs/`, `docs/decisions/`, `docs/governance/` | Design docs, spec registry, decision records, governance |
| `docs/VERSION_MANIFEST.md` | Skill/script version registry |

## Variant Type

**Type**: consulting

This variant focuses on HR & labor-relations consulting: labor-law compliance (jurisdiction country profiles), HRM/HRD, org design, and change management.

> **⚠️ Beta variant** — not for production use.

- **Client Engagements**: 0/2 (see variant governance rules)
- **Beta Duration**: 0/2 months
- **Additional Checks**: Pending

Promotion criteria are defined by the workspace-level `scripts/helpers/variant-governance-rules.ts` (L0); this project's lifecycle state is tracked in `variant.json`.

---

*Last Updated: 2026-12-27*

<!-- COMMON-DISCLAIMER:START sha256=e6f3ca246d9f -->
### Responsibility and Disclaimer

The workspace template used here is a tool. Its outputs support decisions. They are not professional advice.

The individual or company that adopts the template is responsible for:

- how the template and its outputs are used
- how data is collected, stored, processed and shared
- compliance with applicable laws and regulations
- the permits and licenses that its activities need
- every decision made with or without its outputs

Warranty and liability terms are in the LICENSE file.
<!-- COMMON-DISCLAIMER:END -->
