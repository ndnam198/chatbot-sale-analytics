# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, etc.) working in this repository. It is the single source of truth — `CLAUDE.md` just imports it.

## What this repo is

A **system-design practice repo**, not a software project. There is no code, build, lint, or test tooling. The deliverables are Markdown documents (and diagrams) that design the problem in `requirement.md`: a chatbot that lets employees ask English questions about sales data (~100M transactions, warehouse refreshed hourly), get a dashboard directly when the answer calls for a chart, and get text for data questions. Users can save dashboards and share them within the organization. The system is deployed on Microsoft Azure.

- `requirement.md` — the problem statement (Vietnamese). Source of truth for functional requirements (F1–F6) and the measurable NFRs (N1–N10) the design must satisfy.
- `docs/system-design.md` — the current worked design (Vietnamese): decisions D1–D8, estimation, Mermaid architecture diagrams (current `architecture-overview-v2`, plus v1 kept for comparison), service choices with alternatives considered (§2.3) and an Azure-vs-OSS cost review (§2.6 — Azure is the backbone; OSS running on Azure is the main choice where it is cheaper without adding self-operated stateful/security-critical components), deep dives, trade-offs, a requirement→design traceability matrix (§7), and a self-score against the system-design skill's Quick Diagnostic (§8).
- `.agents/skills/system-design/` (symlinked from `.claude/skills/system-design`) — the installed `system-design` skill (wondelai/skills), pinned in `skills-lock.json`. Its `references/` hold the four-step process, building blocks, estimation numbers, DB scaling, reliability. Don't edit it; reinstall via `npx skills`.
- `.agents/skills/humanizer/` (symlinked from `.claude/skills/humanizer`) — the installed `humanizer` skill (blader/humanizer), pinned in `skills-lock.json`. Rewrites prose to remove AI-writing tells without changing what it says. Same rules: don't edit it; reinstall via `npx skills`.

## Who you're working with (affects how to respond)

The user is a software engineer, mostly frontend (Flutter), with ~1 year of Python backend (LangGraph, Langfuse, GCP/GKE with HPA, Redis, Coralogix, Grafana). Backend/distributed-systems depth is limited and **Azure is new to them**. The goal is *learning to design systems*, so:

- Teach, don't just produce: for each component, explain what it is, **why it was chosen over the alternatives**, and what trade-off it introduces. Map Azure concepts to GCP/K8s equivalents they already know (e.g. Container Apps ≈ Cloud Run/GKE+HPA via KEDA, Azure Managed Redis ≈ Memorystore, Log Analytics/KQL ≈ Coralogix/Grafana queries, Managed Identity ≈ Workload Identity).
- Reply in Vietnamese by default (the requirement and design docs are in Vietnamese); keep Azure/technical terms in English.
- **Apply the `humanizer` skill to all prose you write**: chat replies to the user *and* every document you create or edit (`docs/`, diagram notes, `AGENTS.md` itself). Load the skill before writing, draft, then run its check pass before sending or saving. Its patterns apply to Vietnamese too: treat the Vietnamese equivalents of the tells it lists (e.g. "không chỉ… mà còn…", one-line closers, forced triads, em-dash chains, inflated words) the same way.
- Humanizing must never change content: keep every number, NFR ID (N1–N10, F1–F6, D1–D8), Azure/technical term, table, Mermaid block, and code or JSON snippet exactly as is. Only the surrounding prose is rewritten.
- Follow the skill's four-step process: requirements → estimates → high-level design → deep dives → trade-offs. Start from requirements, not solutions; justify with numbers.
- When the user's own design differs from `docs/system-design.md`, review it against the NFRs rather than steering them to the reference answer.

## Constraints that drive the whole design

Keep these in mind when editing or extending any design doc — they are the non-obvious, load-bearing requirements:

- **Sensitive data must never reach the LLM** — not in the question, history, data samples, query results, or tool payloads; even aggregates need classification checks; unclassified = blocked (deny-by-default). The current design enforces this architecturally (LLM only emits a Query Intent JSON from semantic-layer *metadata*; the app compiles SQL and renders results) plus a single LLM Gateway + Sensitivity Guard chokepoint.
- **Permissions are the *viewer's* permissions at view time**, including shared dashboards and cached results; revocation must take effect within **5 minutes**. Region-scoped access (exec = all regions, region manager = own regions).
- **Fields/metrics will change** → semantic layer must be config/versioned, not hard-coded.
- **Read-only access** to the warehouse over private networking; encryption in transit/at rest; no training on customer data; 90-day audit log without raw business data.
- **Numbers:** 40 users submit questions at the same time (20 dashboard-generation requests + 20 text answers). Each group has an end-to-end p95 ≤ 15 s. Reopening a saved dashboard with 6 charts has a p95 ≤ 8 s; data freshness ≤ 15 min after warehouse refresh; 99.5 % monthly availability; RTO 2 h, RPO 24 h for saved dashboards.

## Editing conventions

- When changing a design decision, update every place it appears: the §0 decision table, the Mermaid diagrams (kept as separate files in `docs/diagrams/` and linked from §2.2, §3.2, §3.5 — edit them there, not inline; each has a `.md` Mermaid source and a hand-drawn `.html`, keep both in sync; architecture changes go into `architecture-overview-v2.*`, v1 is a frozen snapshot), the service table (§2.3), the Azure-vs-OSS review (§2.6), and the traceability matrix (§7) / self-score (§8) — they must stay consistent with each other and with `requirement.md`.
- Assumptions (§1.3) and latency numbers (§1.4/§3.2) are estimates to be validated; label them as such rather than presenting them as facts.
- Git: branch is `master` with no commits yet; main branch is `main`.
