<div align="center">

<img src="./assets/15-omni-complete-overview.png" alt="OMNI DEV SKILL v2.1 — 208 Unique Skills, One Unified AI Engineering Core" width="100%" />

# ⚡ OMNI DEV SKILL v2.1

**10 AI engineering skill suites fused into ONE clean, progressive-disclosure core — built for [JAHYNGROUPOFTRADERS](https://github.com/JAHYNGROUPOFTRADERS).**

[![Skills](https://img.shields.io/badge/Skills-208%20Unique%20(209%20Entries)-00f0ff?style=for-the-badge&labelColor=0b0e1e)](./catalog.json)
[![Suites](https://img.shields.io/badge/Suites-10%20Merged-a855f7?style=for-the-badge&labelColor=0b0e1e)](#-included-skill-suites)
[![Modules](https://img.shields.io/badge/Modules-8%20Domain%20Refs-10b981?style=for-the-badge&labelColor=0b0e1e)](#-architecture)
[![Knowledge](https://img.shields.io/badge/Knowledge-~1.7%20MB-ff7a18?style=for-the-badge&labelColor=0b0e1e)](#-included-skill-suites)
[![Visuals](https://img.shields.io/badge/Screenshots-15%20Custom%20Visuals-ec4899?style=for-the-badge&labelColor=0b0e1e)](#-visual-showcase-gallery-15-screenshots)

[Architecture](#-architecture) • [GSD Core](#-gsd-core-v1250--spec-driven-phase-loop) • [ECC](#-ecc-skills--everything-claude-code-54-skills) • [Full List](#-complete-skill-list-209-entries--208-unique) • [Superpowers](#-superpowers-v710--workflows) • [Lifecycle](#-engineering-lifecycle) • [Cloudflare](#-cloudflare-edge--ai-agents) • [Knowledge Graph](#-codebase-intelligence--reliability) • [Specialist Tools](#-specialist-tools-rea--eval--nvidia) • [15 Screenshots](#-visual-showcase-gallery-15-screenshots) • [Install](#-installation)

</div>

---

## 🚀 Why Omni Dev Skill?

Instead of juggling **200+ separate skills** scattered across plugins, folders, and agent runtimes, **`omni-dev-skill`** fuses **every single skill** into one unified repository powered by a lightweight router (`SKILL.md`) and 8 organized domain modules (`references/`).

- **Zero context bloat** — Progressive disclosure loads only the exact module & skill section needed for the current task.
- **Nothing lost** — All **209 skill entries** (**208 unique skills**, with both `test-driven-development` editions preserved) are compiled in full with triggers, checklists, and instructions.
- **Multi-runtime ready** — Works across **Antigravity CLI**, **Gemini CLI**, **Claude Code**, **Codex**, **OpenCode**, **Cursor**, and **GitHub Copilot CLI**.
- **Machine-readable index** — [`catalog.json`](./catalog.json) stores every skill's slug, suite, group, trigger description, and size.
- **15 custom cyberpunk visuals** — Full architecture diagrams, workflow loops, dashboards, and terminal quickstart screenshots included in [`assets/`](./assets).

---

## 🧠 Architecture

<img src="./assets/02-skill-architecture.png" alt="Unified Skill Router Architecture" width="100%" />

```text
omni-dev-skill/
├── SKILL.md                           # Lightweight master router & non-negotiables
├── catalog.json                       # Machine-readable index of all 209 skill entries
├── README.md                          # Visual documentation, full index & install guide
├── assets/                            # 15 custom cyberpunk showcase visuals
│   ├── 01-hero-banner.png
│   ├── 02-skill-architecture.png
│   ├── 03-engineering-lifecycle.png
│   ├── 04-cloudflare-stack.png
│   ├── 05-knowledge-graph.png
│   ├── 06-gsd-core-loop.png
│   ├── 07-gsd-namespaces.png
│   ├── 08-superpowers-workflows.png
│   ├── 09-gravitas-reliability.png
│   ├── 10-rea-reverse-engineering.png
│   ├── 11-skill-evaluator.png
│   ├── 12-nvidia-skill-finder.png
│   ├── 13-terminal-quickstart.png
│   ├── 14-security-testing-gates.png
│   └── 15-omni-complete-overview.png
└── references/                        # Full compiled skill bodies (~1.7 MB)
    ├── gsd-core.md                    # 73 skills (gsd-core v1.25.0)       — 194.6 KB
    ├── ecc-skills.md                  # 54 skills (Everything Claude Code) — 505.4 KB
    ├── engineering-lifecycle.md       # 26 skills (agent-skills)           — 364.5 KB
    ├── cloudflare-edge.md             # 22 skills (cloudflare)             — 215.6 KB
    ├── superpowers-workflows.md       # 15 skills (superpowers v7.1.0)     — 153.2 KB
    ├── code-intelligence.md           # 11 skills (graphify + understand)  — 178.1 KB
    ├── gravitas-reliability.md        #  5 skills (gravitas)               —  22.1 KB
    └── specialist-tools.md            #  3 skills (REA + eval + NVIDIA)    —  66.2 KB
```

---

## 📦 Included Skill Suites

| Suite | Skills | Domain Module | Size |
|-------|-------:|---------------|-----:|
| `gsd-core` (v1.25.0) | 73 | [`references/gsd-core.md`](./references/gsd-core.md) | 194.6 KB |
| `ecc` (Everything Claude Code) | 54 | [`references/ecc-skills.md`](./references/ecc-skills.md) | 505.4 KB |
| `agent-skills` | 26 | [`references/engineering-lifecycle.md`](./references/engineering-lifecycle.md) | 364.5 KB |
| `cloudflare` | 22 | [`references/cloudflare-edge.md`](./references/cloudflare-edge.md) | 215.6 KB |
| `superpowers` (v7.1.0) | 15 | [`references/superpowers-workflows.md`](./references/superpowers-workflows.md) | 153.2 KB |
| `understand-anything` + `graphify` | 11 | [`references/code-intelligence.md`](./references/code-intelligence.md) | 178.1 KB |
| `gravitas` | 5 | [`references/gravitas-reliability.md`](./references/gravitas-reliability.md) | 22.1 KB |
| `specialist-tools` (REA + SkillEvaluator + NVIDIA) | 3 | [`references/specialist-tools.md`](./references/specialist-tools.md) | 66.2 KB |
| **Total** | **209 entries (208 unique)** | **8 modules** | **~1.7 MB** |

---

## 🧭 GSD Core v1.25.0 — Spec-Driven Phase Loop

<img src="./assets/06-gsd-core-loop.png" alt="GSD Core 5-Step Phase Loop" width="100%" />

**Git. Ship. Done.** — Context-engineered, spec-driven development designed to eliminate context rot by running heavy research, planning, execution, and verification in fresh-context subagents.

<img src="./assets/07-gsd-namespaces.png" alt="GSD Core 6 Namespace Routers" width="100%" />

### All 73 GSD Core Skills by Group
- **Core Loop & Project Lifecycle:** `gsd-new-project`, `gsd-onboard`, `gsd-discuss-phase`, `gsd-spec-phase`, `gsd-plan-phase`, `gsd-plan-review-convergence`, `gsd-execute-phase`, `gsd-verify-work`, `gsd-ship`, `gsd-complete-milestone`, `gsd-new-milestone`, `gsd-milestone-summary`, `gsd-mvp-phase`, `gsd-ultraplan-phase`
- **Autonomous & Fast Execution:** `gsd-autonomous`, `gsd-autopause`, `gsd-quick`, `gsd-quick-batch`, `gsd-fast`, `gsd-next`, `gsd-progress`, `gsd-phase`, `gsd-pause-work`, `gsd-resume-work`, `gsd-undo`, `gsd-pr-branch`
- **Namespace Routers (6):** `gsd-ns-workflow`, `gsd-ns-project`, `gsd-ns-review`, `gsd-ns-context`, `gsd-ns-ideate`, `gsd-ns-manage`
- **Audits, Security & Quality:** `gsd-audit-fix`, `gsd-audit-milestone`, `gsd-audit-uat`, `gsd-code-review`, `gsd-review`, `gsd-review-backlog`, `gsd-secure-phase`, `gsd-validate-phase`, `gsd-add-tests`, `gsd-eval-review`, `gsd-ai-integration-phase`
- **Debugging, Diagnostics & Health:** `gsd-debug`, `gsd-forensics`, `gsd-health`, `gsd-stats`, `gsd-cleanup`, `gsd-help`
- **Codebase Intelligence, Docs & Memory:** `gsd-map-codebase`, `gsd-graphify`, `gsd-docs-update`, `gsd-ingest-docs`, `gsd-extract-learnings`, `gsd-mempalace-capture`, `gsd-mempalace-recall`
- **Ideation & UI:** `gsd-explore`, `gsd-sketch`, `gsd-spike`, `gsd-capture`, `gsd-ui-phase`, `gsd-ui-review`
- **Workspace & Configuration:** `gsd-config`, `gsd-settings`, `gsd-surface`, `gsd-profile-user`, `gsd-manager`, `gsd-workspace`, `gsd-workstreams`, `gsd-thread`, `gsd-import`, `gsd-inbox`, `gsd-update`

---

## 🧩 ECC Skills — Everything Claude Code (54 Skills)

All **54 skills** from the **Everything Claude Code (`ecc`)** plugin compiled into [`references/ecc-skills.md`](./references/ecc-skills.md):

`agent-introspection-debugging`, `agent-self-evaluation`, `agent-sort`, `ai-regression-testing`, `architecture-decision-records`, `brownfield-retrospective`, `browser-qa`, `ck`, `click-path-audit`, `code-tour`, `codebase-onboarding`, `codehealth-mcp`, `config-gc`, `configure-ecc`, `context-budget`, `continuous-learning`, `continuous-learning-v2`, `conventional-commit-review`, `council`, `council-multi-model`, `deepseek-harness-setup`, `delivery-gate`, `dev-team`, `e2e-testing`, `ecc-guide`, `ecc-recipes`, `error-handling`, `eval-harness`, `git-workflow`, `growth-log`, `hookify-rules`, `inherit-legacy-style`, `intent-driven-development`, `iterative-retrieval`, `living-docs-governance`, `loop-design-check`, `plan-canvas`, `plankton-code-quality`, `product-lens`, `production-audit`, `repo-scan`, `rules-distill`, `santa-method`, `skill-comply`, `skill-host-compat`, `skill-scout`, `skill-stocktake`, `story-lifecycle`, `strategic-compact`, `tdd-workflow`, `ui-canvas`, `unified-memory`, `verification-loop`, `windows-desktop-e2e`

---

## ⚡ Superpowers v7.1.0 — Multi-Agent Workflows

<img src="./assets/08-superpowers-workflows.png" alt="Superpowers Workflows" width="100%" />

All **15 Superpowers skills** for disciplined, parallel, TDD-first engineering:
- **Planning & Design:** `brainstorming`, `writing-plans`, `executing-plans`
- **Parallel Execution & Isolation:** `subagent-driven-development`, `dispatching-parallel-agents`, `using-git-worktrees`, `finishing-a-development-branch`
- **Debugging, Testing & Verification:** `systematic-debugging`, `test-driven-development-superpowers`, `verification-before-completion`
- **Code Review & Meta:** `requesting-code-review`, `receiving-code-review`, `writing-skills`, `using-superpowers`, `diagnosing-superpowers`

---

## 🔄 Engineering Lifecycle (`agent-skills`)

<img src="./assets/03-engineering-lifecycle.png" alt="End-to-End Engineering Lifecycle Pipeline" width="100%" />

Every non-trivial task flows through a disciplined **5-stage pipeline** (26 skills):
1. **IDEA** — `idea-refine`, `interview-me`, `context-engineering`, `source-driven-development`
2. **SPEC** — `spec-driven-development`, `planning-and-task-breakdown`, `api-and-interface-design`, `constraint-driven-development`
3. **BUILD** — `incremental-implementation`, `frontend-ui-engineering`, `code-simplification`, `using-agent-skills`
4. **TEST** — `test-driven-development`, `debugging-and-error-recovery`, `code-review-and-quality`, `accessibility-engineering`, `security-and-hardening`, `browser-testing-with-devtools`, `doubt-driven-development`
5. **SHIP** — `ci-cd-and-automation`, `git-workflow-and-versioning`, `observability-and-instrumentation`, `performance-optimization`, `deprecation-and-migration`, `documentation-and-adrs`, `shipping-and-launch`

---

## ☁️ Cloudflare Edge & AI Agents

<img src="./assets/04-cloudflare-stack.png" alt="Cloudflare Edge & AI Agents Stack" width="100%" />

Includes **22 Cloudflare skills**:
- **Workers & CLI:** `cloudflare`, `workers-best-practices`, `workers-development`, `wrangler`, `cf-cli`, `frameworks-on-cloudflare`, `nextjs-on-cloudflare`, `cloudflare-app-bootstrap`
- **AI Agents & State:** `agents-sdk`, `durable-objects`, `sandbox-stable`, `sandbox-next`, `sandbox-migrate-to-next`
- **Data & Messaging:** `basin` (R2 Iceberg & SQL), `k2` (durable log streams), `cloudflare-email-service`
- **Security & Performance:** `cloudflare-one`, `cloudflare-one-migrations`, `gateway-workers`, `turnstile-spin`, `web-perf`, `workers-profiling`

---

## 🕸️ Codebase Intelligence & Reliability

<img src="./assets/05-knowledge-graph.png" alt="Codebase Intelligence & Knowledge Graph" width="100%" />

- **Graphify (`1`):** `graphify` — persistent knowledge graphs, god-node detection, community clustering, query/path/explain.
- **Understand-Anything (`10`):** `understand`, `understand-chat`, `understand-dashboard`, `understand-diff`, `understand-domain`, `understand-explain`, `understand-figma`, `understand-knowledge`, `understand-onboard`, `understand-publish`.

<img src="./assets/09-gravitas-reliability.png" alt="Gravitas Reliability Runtime & Language Profiles" width="100%" />

- **Gravitas (`5`):** `gravitas`, `gravitas-highstakes`, `gravitas-rust`, `gravitas-python`, `gravitas-typescript`.

---

## 🔬 Specialist Tools (REA • SkillEvaluator • NVIDIA)

<table>
  <tr>
    <td width="33%"><img src="./assets/10-rea-reverse-engineering.png" alt="Reverse Engineer Anything (REA)" width="100%" /></td>
    <td width="33%"><img src="./assets/11-skill-evaluator.png" alt="SkillEvaluator 3-Tier Benchmarking" width="100%" /></td>
    <td width="33%"><img src="./assets/12-nvidia-skill-finder.png" alt="NVIDIA Skill Finder" width="100%" /></td>
  </tr>
  <tr>
    <td><strong><code>reverse-engineer-anything</code></strong><br/>288-tool reverse engineering workflow for native binaries, APKs, Electron/JS, firmware & browser targets, plus AgentEnv creation.</td>
    <td><strong><code>skillevaluator</code></strong><br/>Tier 1 (static/security), Tier 2 (deduplication), and Tier 3 (live agent) benchmarking & CI gating for agent skills.</td>
    <td><strong><code>nvidia-skill-finder</code></strong><br/>Dynamic catalog router for NVIDIA SDKs, CUDA, TensorRT, NIM, NeMo, Jetson, Omniverse/OpenUSD, Isaac & RAPIDS.</td>
  </tr>
</table>

---

## 🛡️ Quality & Security Gates

<img src="./assets/14-security-testing-gates.png" alt="Quality & Security Gates Matrix" width="100%" />

Every non-trivial change is backed by real evidence:
- **TDD** (Red → Green → Refactor)
- **Security** (OWASP Top 10, secret-read guards, prompt-injection scanners)
- **Accessibility** (WCAG 2.2 AA auditing & remediation)
- **5-Axis Code Review** (correctness, readability, architecture, security, performance)
- **Performance** (Core Web Vitals, Workers CPU/memory profiling)
- **Rust Gate** (`cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`)

---

## 🖼️ Visual Showcase Gallery (15 Screenshots)

| # | Visual | Description |
|:-:|:------:|-------------|
| 01 | <img src="./assets/01-hero-banner.png" width="240" alt="Hero Banner" /> | **Hero Banner** — Original Omni Dev Skill v1 identity |
| 02 | <img src="./assets/02-skill-architecture.png" width="240" alt="Architecture" /> | **Skill Router Architecture** — Progressive disclosure design |
| 03 | <img src="./assets/03-engineering-lifecycle.png" width="240" alt="Lifecycle" /> | **Engineering Lifecycle** — IDEA → SPEC → BUILD → TEST → SHIP |
| 04 | <img src="./assets/04-cloudflare-stack.png" width="240" alt="Cloudflare" /> | **Cloudflare Edge Stack** — Workers, Agents, Basin, Zero Trust |
| 05 | <img src="./assets/05-knowledge-graph.png" width="240" alt="Knowledge Graph" /> | **Knowledge Graph** — Graphify & Understand-Anything |
| 06 | <img src="./assets/06-gsd-core-loop.png" width="240" alt="GSD Core Loop" /> | **GSD Core Phase Loop** — 5-step fresh-context loop |
| 07 | <img src="./assets/07-gsd-namespaces.png" width="240" alt="GSD Namespaces" /> | **GSD Namespace Routers** — 6 routers across 73 skills |
| 08 | <img src="./assets/08-superpowers-workflows.png" width="240" alt="Superpowers" /> | **Superpowers Workflows** — Worktrees, subagents & TDD |
| 09 | <img src="./assets/09-gravitas-reliability.png" width="240" alt="Gravitas" /> | **Gravitas Reliability** — High-stakes gate & language profiles |
| 10 | <img src="./assets/10-rea-reverse-engineering.png" width="240" alt="REA" /> | **Reverse Engineer Anything** — 288 MCP tools across 5 targets |
| 11 | <img src="./assets/11-skill-evaluator.png" width="240" alt="SkillEvaluator" /> | **SkillEvaluator** — Tier 1 / 2 / 3 benchmarking & CI gates |
| 12 | <img src="./assets/12-nvidia-skill-finder.png" width="240" alt="NVIDIA Skill Finder" /> | **NVIDIA Skill Finder** — GPU, AI & robotics SDK router |
| 13 | <img src="./assets/13-terminal-quickstart.png" width="240" alt="Terminal Quickstart" /> | **Terminal Quickstart** — Clone, symlink & launch GSD |
| 14 | <img src="./assets/14-security-testing-gates.png" width="240" alt="Security Gates" /> | **Quality & Security Gates** — Zero-regression checklist |
| 15 | <img src="./assets/15-omni-complete-overview.png" width="240" alt="Complete Overview" /> | **v2.0 Grand Overview** — 154 unique skills, 9 suites, 7 modules |

---

## 📋 Complete Skill List (209 Entries / 208 Unique)

> Exact count verified against [`catalog.json`](./catalog.json): **209 entries** (**208 unique skills**, with `test-driven-development` preserved in both `agent-skills` and `superpowers` editions).

| # | Skill | Suite | Module | Description |
|:-:|:------|:------|:-------|:------------|
| 1 | [`agents-sdk`](./references/cloudflare-edge.md#agents-sdk) | `cloudflare` | `cloudflare-edge.md` | Build, debug, or review Cloudflare Agents SDK applications using the agents package. |
| 2 | [`basin`](./references/cloudflare-edge.md#basin) | `cloudflare` | `cloudflare-edge.md` | Build and troubleshoot Cloudflare Basin analytics workflows with Basin Pipelines, Basin Catalog, ... |
| 3 | [`cf-cli`](./references/cloudflare-edge.md#cf-cli) | `cloudflare` | `cloudflare-edge.md` | Cloudflare's official cf CLI (beta) for the public Cloudflare API and Workers projects. Use for f... |
| 4 | [`cloudflare`](./references/cloudflare-edge.md#cloudflare) | `cloudflare` | `cloudflare-edge.md` | Discover and choose Cloudflare products for apps, APIs, AI agents, storage, networking, and secur... |
| 5 | [`cloudflare-app-bootstrap`](./references/cloudflare-edge.md#cloudflare-app-bootstrap) | `cloudflare` | `cloudflare-edge.md` | Get a Cloudflare Workers app to a working local request by connecting its bindings, secrets, and ... |
| 6 | [`cloudflare-email-service`](./references/cloudflare-edge.md#cloudflare-email-service) | `cloudflare` | `cloudflare-edge.md` | Implement or troubleshoot Cloudflare Email Sending and Email Routing integrations and their deliv... |
| 7 | [`cloudflare-one`](./references/cloudflare-edge.md#cloudflare-one) | `cloudflare` | `cloudflare-edge.md` | Design, configure, troubleshoot, or review Cloudflare One Zero Trust and SASE deployments. Use cl... |
| 8 | [`cloudflare-one-migrations`](./references/cloudflare-edge.md#cloudflare-one-migrations) | `cloudflare` | `cloudflare-edge.md` | Assess and plan migrations from existing VPN, SWG, or SASE platforms to Cloudflare One, including... |
| 9 | [`durable-objects`](./references/cloudflare-edge.md#durable-objects) | `cloudflare` | `cloudflare-edge.md` | Build, debug, or review Cloudflare Durable Objects code for persistent state and coordination. |
| 10 | [`frameworks-on-cloudflare`](./references/cloudflare-edge.md#frameworks-on-cloudflare) | `cloudflare` | `cloudflare-edge.md` | Build, migrate, and deploy web-framework applications on Cloudflare Workers. Use when a framework... |
| 11 | [`gateway-workers`](./references/cloudflare-edge.md#gateway-workers) | `cloudflare` | `cloudflare-edge.md` | Build, debug, or review Cloudflare Workers invoked by the Forward action in Gateway HTTP policies... |
| 12 | [`k2`](./references/cloudflare-edge.md#k2) | `cloudflare` | `cloudflare-edge.md` | Build and troubleshoot Cloudflare K2 or K2 Streams durable logs. Use for stream setup, producing ... |
| 13 | [`nextjs-on-cloudflare`](./references/cloudflare-edge.md#nextjs-on-cloudflare) | `cloudflare` | `cloudflare-edge.md` | Build, migrate, and deploy Next.js apps on Cloudflare Workers with vinext. Use when starting a Ne... |
| 14 | [`sandbox-migrate-to-next`](./references/cloudflare-edge.md#sandbox-migrate-to-next) | `cloudflare` | `cloudflare-edge.md` | Migrate Cloudflare Sandbox apps from stable @cloudflare/sandbox to @cloudflare/sandbox@next (SDK ... |
| 15 | [`sandbox-next`](./references/cloudflare-edge.md#sandbox-next) | `cloudflare` | `cloudflare-edge.md` | Build or maintain Cloudflare Sandbox apps on @cloudflare/sandbox@next (SDK 1.0 preview). Use sand... |
| 16 | [`sandbox-stable`](./references/cloudflare-edge.md#sandbox-stable) | `cloudflare` | `cloudflare-edge.md` | Build or maintain Cloudflare Sandbox apps on the stable @cloudflare/sandbox package. Use sandbox-... |
| 17 | [`turnstile-spin`](./references/cloudflare-edge.md#turnstile-spin) | `cloudflare` | `cloudflare-edge.md` | Set up, repair, or migrate to Cloudflare Turnstile bot verification in an existing frontend and b... |
| 18 | [`web-perf`](./references/cloudflare-edge.md#web-perf) | `cloudflare` | `cloudflare-edge.md` | Audit, diagnose, or optimize website loading and interaction performance, Core Web Vitals, and Li... |
| 19 | [`workers-best-practices`](./references/cloudflare-edge.md#workers-best-practices) | `cloudflare` | `cloudflare-edge.md` | Cloudflare Workers best practices for production applications. Use when writing, reviewing, or co... |
| 20 | [`workers-development`](./references/cloudflare-edge.md#workers-development) | `cloudflare` | `cloudflare-edge.md` | Run, inspect, and debug Cloudflare Workers during local development with cf dev, wrangler dev, or... |
| 21 | [`workers-profiling`](./references/cloudflare-edge.md#workers-profiling) | `cloudflare` | `cloudflare-edge.md` | Profile or debug CPU usage and memory allocation in deployed Cloudflare Workers and Durable Objec... |
| 22 | [`wrangler`](./references/cloudflare-edge.md#wrangler) | `cloudflare` | `cloudflare-edge.md` | Run or troubleshoot Wrangler CLI commands in projects that have a wrangler.jsonc, wrangler.json, ... |
| 23 | [`graphify`](./references/code-intelligence.md#graphify) | `graphify` | `code-intelligence.md` | Use for any question about a codebase, its architecture, file relationships, or project content —... |
| 24 | [`understand`](./references/code-intelligence.md#understand) | `understand-anything` | `code-intelligence.md` | Analyze a codebase to produce an interactive knowledge graph for understanding architecture, comp... |
| 25 | [`understand-chat`](./references/code-intelligence.md#understand-chat) | `understand-anything` | `code-intelligence.md` | Use when you need to ask questions about a codebase or understand code using a knowledge graph |
| 26 | [`understand-dashboard`](./references/code-intelligence.md#understand-dashboard) | `understand-anything` | `code-intelligence.md` | Launch the interactive web dashboard to visualize a codebase's knowledge graph |
| 27 | [`understand-diff`](./references/code-intelligence.md#understand-diff) | `understand-anything` | `code-intelligence.md` | Use when you need to analyze git diffs or pull requests to understand what changed, affected comp... |
| 28 | [`understand-domain`](./references/code-intelligence.md#understand-domain) | `understand-anything` | `code-intelligence.md` | Extract business domain knowledge from a codebase and generate an interactive domain flow graph. ... |
| 29 | [`understand-explain`](./references/code-intelligence.md#understand-explain) | `understand-anything` | `code-intelligence.md` | Use when you need a deep-dive explanation of a file, function, module, business flow, knowledge a... |
| 30 | [`understand-figma`](./references/code-intelligence.md#understand-figma) | `understand-anything` | `code-intelligence.md` | Analyze a Figma file via the Figma REST API and generate an interactive design knowledge graph (p... |
| 31 | [`understand-knowledge`](./references/code-intelligence.md#understand-knowledge) | `understand-anything` | `code-intelligence.md` | Analyze a Karpathy-pattern LLM wiki knowledge base and generate an interactive knowledge graph wi... |
| 32 | [`understand-onboard`](./references/code-intelligence.md#understand-onboard) | `understand-anything` | `code-intelligence.md` | Use when you need to generate an onboarding guide for new team members joining a project |
| 33 | [`understand-publish`](./references/code-intelligence.md#understand-publish) | `understand-anything` | `code-intelligence.md` | Publish the project's knowledge graph to Understand Anything Cloud to share it with a team or pub... |
| 34 | [`agent-introspection-debugging`](./references/ecc-skills.md#agent-introspection-debugging) | `ecc` | `ecc-skills.md` | Structured self-debugging workflow for AI agent failures using capture, diagnosis, contained reco... |
| 35 | [`agent-self-evaluation`](./references/ecc-skills.md#agent-self-evaluation) | `ecc` | `ecc-skills.md` | Use after completing any non-trivial task. The agent self-rates its output on 5 axes — accuracy, ... |
| 36 | [`agent-sort`](./references/ecc-skills.md#agent-sort) | `ecc` | `ecc-skills.md` | Build an evidence-backed ECC install plan for a specific repo by sorting skills, commands, rules,... |
| 37 | [`ai-regression-testing`](./references/ecc-skills.md#ai-regression-testing) | `ecc` | `ecc-skills.md` | Regression testing strategies for AI-assisted development. Sandbox-mode API testing without datab... |
| 38 | [`architecture-decision-records`](./references/ecc-skills.md#architecture-decision-records) | `ecc` | `ecc-skills.md` | Capture architectural decisions as numbered ADR markdown files in docs/adr/ with context, alterna... |
| 39 | [`brownfield-retrospective`](./references/ecc-skills.md#brownfield-retrospective) | `ecc` | `ecc-skills.md` | Run the ECC engineering process retroactively against an existing project slice. Audit current st... |
| 40 | [`browser-qa`](./references/ecc-skills.md#browser-qa) | `ecc` | `ecc-skills.md` | Run automated post-deploy UI verification with a browser automation MCP (claude-in-chrome, Playwr... |
| 41 | [`ck`](./references/ecc-skills.md#ck) | `ecc` | `ecc-skills.md` | Persistent per-project memory for Claude Code (Context Keeper) driven by deterministic Node.js /c... |
| 42 | [`click-path-audit`](./references/ecc-skills.md#click-path-audit) | `ecc` | `ecc-skills.md` | Trace every user-facing button/touchpoint through its full state change sequence to find bugs whe... |
| 43 | [`code-tour`](./references/ecc-skills.md#code-tour) | `ecc` | `ecc-skills.md` | Create CodeTour `.tour` files — persona-targeted, step-by-step walkthroughs with real file and li... |
| 44 | [`codebase-onboarding`](./references/ecc-skills.md#codebase-onboarding) | `ecc` | `ecc-skills.md` | Analyze an unfamiliar codebase and generate a structured onboarding guide with architecture map, ... |
| 45 | [`codehealth-mcp`](./references/ecc-skills.md#codehealth-mcp) | `ecc` | `ecc-skills.md` | Real-time structural Code Health via CodeScene MCP — review before edits, verify score deltas aft... |
| 46 | [`config-gc`](./references/ecc-skills.md#config-gc) | `ecc` | `ecc-skills.md` | Garbage collection for your Claude Code configuration. Periodically scans ~/.claude (skills, memo... |
| 47 | [`configure-ecc`](./references/ecc-skills.md#configure-ecc) | `ecc` | `ecc-skills.md` | Run the conversational ECC setup wizard inside the current harness: inventory the install, collec... |
| 48 | [`context-budget`](./references/ecc-skills.md#context-budget) | `ecc` | `ecc-skills.md` | Routes live context checks to the native Codex or Claude Code meter without scanning files, and p... |
| 49 | [`continuous-learning`](./references/ecc-skills.md#continuous-learning) | `ecc` | `ecc-skills.md` | [DEPRECATED - use continuous-learning-v2] Legacy v1 stop-hook skill extractor. v2 is a strict sup... |
| 50 | [`continuous-learning-v2`](./references/ecc-skills.md#continuous-learning-v2) | `ecc` | `ecc-skills.md` | Instinct-based learning system that observes sessions via hooks, creates atomic instincts with co... |
| 51 | [`conventional-commit-review`](./references/ecc-skills.md#conventional-commit-review) | `ecc` | `ecc-skills.md` | Reviews staged changes and drafts a Conventional Commits-compliant commit message with the right ... |
| 52 | [`council`](./references/ecc-skills.md#council) | `ecc` | `ecc-skills.md` | Convene a four-voice council for ambiguous decisions, tradeoffs, and go/no-go calls. Use when mul... |
| 53 | [`council-multi-model`](./references/ecc-skills.md#council-multi-model) | `ecc` | `ecc-skills.md` | Add one optional external Codex critique after the existing council has produced a decision draft... |
| 54 | [`deepseek-harness-setup`](./references/ecc-skills.md#deepseek-harness-setup) | `ecc` | `ecc-skills.md` | Install and operate Everything Claude Code (ECC) on the DeepSeek Harness (DSH): native skill root... |
| 55 | [`delivery-gate`](./references/ecc-skills.md#delivery-gate) | `ecc` | `ecc-skills.md` | Stop hook that blocks Claude from finishing until quality checks pass. Detects rationalization pa... |
| 56 | [`dev-team`](./references/ecc-skills.md#dev-team) | `ecc` | `ecc-skills.md` | Simulate a collaborative dev team session where multiple role-based personas (PM, Architect, Deve... |
| 57 | [`e2e-testing`](./references/ecc-skills.md#e2e-testing) | `ecc` | `ecc-skills.md` | Playwright E2E testing patterns, Page Object Model, configuration, CI/CD integration, artifact ma... |
| 58 | [`ecc-guide`](./references/ecc-skills.md#ecc-guide) | `ecc` | `ecc-skills.md` | Answer questions about ECC by reading the live repo surface — agents, skills, commands, hooks, ru... |
| 59 | [`ecc-recipes`](./references/ecc-skills.md#ecc-recipes) | `ecc` | `ecc-skills.md` | Map a described workflow to the right ECC command group with run-order and stop condition, or bro... |
| 60 | [`error-handling`](./references/ecc-skills.md#error-handling) | `ecc` | `ecc-skills.md` | Patterns for robust error handling across TypeScript, Python, and Go. Covers typed errors, error ... |
| 61 | [`eval-harness`](./references/ecc-skills.md#eval-harness) | `ecc` | `ecc-skills.md` | Eval-driven development (EDD) framework for AI coding sessions — define capability and regression... |
| 62 | [`git-workflow`](./references/ecc-skills.md#git-workflow) | `ecc` | `ecc-skills.md` | Git workflow patterns including branching strategies, commit conventions, keeping history clean a... |
| 63 | [`growth-log`](./references/ecc-skills.md#growth-log) | `ecc` | `ecc-skills.md` | Write growth log entries that extract reusable patterns from completed work — root cause, transfe... |
| 64 | [`hookify-rules`](./references/ecc-skills.md#hookify-rules) | `ecc` | `ecc-skills.md` | Create and configure hookify rules — markdown files with YAML frontmatter that match bash, file, ... |
| 65 | [`inherit-legacy-style`](./references/ecc-skills.md#inherit-legacy-style) | `ecc` | `ecc-skills.md` | Prevent AI style drift on legacy projects by scanning the codebase for implicit conventions, reso... |
| 66 | [`intent-driven-development`](./references/ecc-skills.md#intent-driven-development) | `ecc` | `ecc-skills.md` | Turn ambiguous or high-impact product and engineering changes into scoped, verifiable acceptance ... |
| 67 | [`iterative-retrieval`](./references/ecc-skills.md#iterative-retrieval) | `ecc` | `ecc-skills.md` | Pattern for progressively refining context retrieval to solve the subagent context problem. Use w... |
| 68 | [`living-docs-governance`](./references/ecc-skills.md#living-docs-governance) | `ecc` | `ecc-skills.md` | Keep a long-lived project's documentation from rotting by assigning existing project docs clear c... |
| 69 | [`loop-design-check`](./references/ecc-skills.md#loop-design-check) | `ecc` | `ecc-skills.md` | Design a goal-oriented agent loop or review one for failure modes: spinning, Goodhart-gaming the ... |
| 70 | [`plan-canvas`](./references/ecc-skills.md#plan-canvas) | `ecc` | `ecc-skills.md` | Open plans and HTML artifacts in a local browser canvas where the human annotates elements, chats... |
| 71 | [`plankton-code-quality`](./references/ecc-skills.md#plankton-code-quality) | `ecc` | `ecc-skills.md` | Write-time code quality enforcement using Plankton — auto-formatting, linting, and Claude-powered... |
| 72 | [`product-lens`](./references/ecc-skills.md#product-lens) | `ecc` | `ecc-skills.md` | Validate the why before building through four product diagnostics — a YC-style product diagnostic... |
| 73 | [`production-audit`](./references/ecc-skills.md#production-audit) | `ecc` | `ecc-skills.md` | Local-evidence production readiness audit for shipped apps, pre-launch reviews, post-merge checks... |
| 74 | [`repo-scan`](./references/ecc-skills.md#repo-scan) | `ecc` | `ecc-skills.md` | Bootstrap pointer that installs the external repo-scan skill from a pinned, reviewable commit. Us... |
| 75 | [`rules-distill`](./references/ecc-skills.md#rules-distill) | `ecc` | `ecc-skills.md` | Scan skills to extract cross-cutting principles and distill them into rules — append, revise, or ... |
| 76 | [`santa-method`](./references/ecc-skills.md#santa-method) | `ecc` | `ecc-skills.md` | Multi-agent adversarial verification: two independent reviewers with the same rubric must both pa... |
| 77 | [`skill-comply`](./references/ecc-skills.md#skill-comply) | `ecc` | `ecc-skills.md` | Visualize whether skills, rules, and agent definitions are actually followed — auto-generates sce... |
| 78 | [`skill-host-compat`](./references/ecc-skills.md#skill-host-compat) | `ecc` | `ecc-skills.md` | Lint ECC skills for Codex/Cursor-safe frontmatter and Claude-only substitutions before a skill PR. |
| 79 | [`skill-scout`](./references/ecc-skills.md#skill-scout) | `ecc` | `ecc-skills.md` | Search existing local, marketplace, GitHub, and web skill sources before creating a new skill. Us... |
| 80 | [`skill-stocktake`](./references/ecc-skills.md#skill-stocktake) | `ecc` | `ecc-skills.md` | Use when auditing Claude skills and commands for quality. Supports Quick Scan (changed skills onl... |
| 81 | [`story-lifecycle`](./references/ecc-skills.md#story-lifecycle) | `ecc` | `ecc-skills.md` | Manage a file-based epic → story → sprint development loop without requiring an external project ... |
| 82 | [`strategic-compact`](./references/ecc-skills.md#strategic-compact) | `ecc` | `ecc-skills.md` | Suggests manual context compaction at logical intervals to preserve context through task phases r... |
| 83 | [`tdd-workflow`](./references/ecc-skills.md#tdd-workflow) | `ecc` | `ecc-skills.md` | Test-driven development workflow: write a failing test first, watch it fail, implement the smalle... |
| 84 | [`ui-canvas`](./references/ecc-skills.md#ui-canvas) | `ecc` | `ecc-skills.md` | Preview a UI component mockup in a local browser canvas where the human directly edits it (move, ... |
| 85 | [`unified-memory`](./references/ecc-skills.md#unified-memory) | `ecc` | `ecc-skills.md` | Share durable, inspectable context and handoffs between Claude, Codex, Hermes, Cursor, OpenCode, ... |
| 86 | [`verification-loop`](./references/ecc-skills.md#verification-loop) | `ecc` | `ecc-skills.md` | Verify coding changes with project-pinned build, type, lint, test, security, and diff checks. Use... |
| 87 | [`windows-desktop-e2e`](./references/ecc-skills.md#windows-desktop-e2e) | `ecc` | `ecc-skills.md` | E2E testing for Windows native desktop apps (WPF, WinForms, Win32/MFC, Qt) using pywinauto and Wi... |
| 88 | [`accessibility-engineering`](./references/engineering-lifecycle.md#accessibility-engineering) | `agent-skills` | `engineering-lifecycle.md` | Audits existing interfaces for WCAG 2.2 AA conformance and remediates the violations found. Use w... |
| 89 | [`api-and-interface-design`](./references/engineering-lifecycle.md#api-and-interface-design) | `agent-skills` | `engineering-lifecycle.md` | Guides stable API and interface design. Use when designing APIs, module boundaries, or any public... |
| 90 | [`browser-testing-with-devtools`](./references/engineering-lifecycle.md#browser-testing-with-devtools) | `agent-skills` | `engineering-lifecycle.md` | Tests in real browsers via Chrome DevTools MCP. Use when building or debugging anything that runs... |
| 91 | [`ci-cd-and-automation`](./references/engineering-lifecycle.md#ci-cd-and-automation) | `agent-skills` | `engineering-lifecycle.md` | Automates CI/CD pipeline setup. Use when setting up or modifying build and deployment pipelines. ... |
| 92 | [`code-review-and-quality`](./references/engineering-lifecycle.md#code-review-and-quality) | `agent-skills` | `engineering-lifecycle.md` | Conducts multi-axis code review. Use before merging any change. Use when reviewing code written b... |
| 93 | [`code-simplification`](./references/engineering-lifecycle.md#code-simplification) | `agent-skills` | `engineering-lifecycle.md` | Simplifies code for clarity. Use when refactoring code for clarity without changing behavior. Use... |
| 94 | [`constraint-driven-development`](./references/engineering-lifecycle.md#constraint-driven-development) | `agent-skills` | `engineering-lifecycle.md` | Establishes a project's quality bar as a written contract and stops agents quietly lowering it. I... |
| 95 | [`context-engineering`](./references/engineering-lifecycle.md#context-engineering) | `agent-skills` | `engineering-lifecycle.md` | Optimizes agent context setup. Use when starting a new session, when agent output quality degrade... |
| 96 | [`debugging-and-error-recovery`](./references/engineering-lifecycle.md#debugging-and-error-recovery) | `agent-skills` | `engineering-lifecycle.md` | Guides systematic root-cause debugging. Use when tests fail, builds break, something that worked ... |
| 97 | [`deprecation-and-migration`](./references/engineering-lifecycle.md#deprecation-and-migration) | `agent-skills` | `engineering-lifecycle.md` | Manages deprecation and migration. Use when removing old systems, APIs, or features. Use when mig... |
| 98 | [`documentation-and-adrs`](./references/engineering-lifecycle.md#documentation-and-adrs) | `agent-skills` | `engineering-lifecycle.md` | Records decisions and documentation, and detects when documentation has drifted from the code it ... |
| 99 | [`doubt-driven-development`](./references/engineering-lifecycle.md#doubt-driven-development) | `agent-skills` | `engineering-lifecycle.md` | Subjects every non-trivial decision to a fresh-context adversarial review before it stands. Use w... |
| 100 | [`frontend-ui-engineering`](./references/engineering-lifecycle.md#frontend-ui-engineering) | `agent-skills` | `engineering-lifecycle.md` | Builds production-quality, accessible, responsive user-facing UIs. Use when building or modifying... |
| 101 | [`git-workflow-and-versioning`](./references/engineering-lifecycle.md#git-workflow-and-versioning) | `agent-skills` | `engineering-lifecycle.md` | Structures git workflow practices. Use when making any code change. Use when committing, branchin... |
| 102 | [`idea-refine`](./references/engineering-lifecycle.md#idea-refine) | `agent-skills` | `engineering-lifecycle.md` | Refines raw ideas into sharp, actionable concepts through structured divergent and convergent thi... |
| 103 | [`incremental-implementation`](./references/engineering-lifecycle.md#incremental-implementation) | `agent-skills` | `engineering-lifecycle.md` | Delivers changes incrementally in thin, verifiable slices. Use when implementing any feature or c... |
| 104 | [`interview-me`](./references/engineering-lifecycle.md#interview-me) | `agent-skills` | `engineering-lifecycle.md` | Extracts what the user actually wants instead of what they think they should want. Achieves this ... |
| 105 | [`observability-and-instrumentation`](./references/engineering-lifecycle.md#observability-and-instrumentation) | `agent-skills` | `engineering-lifecycle.md` | Instruments code so production behavior is visible and diagnosable. Use when adding logging, metr... |
| 106 | [`performance-optimization`](./references/engineering-lifecycle.md#performance-optimization) | `agent-skills` | `engineering-lifecycle.md` | Optimizes application performance across frontend, backend, queries, and databases. Use when perf... |
| 107 | [`planning-and-task-breakdown`](./references/engineering-lifecycle.md#planning-and-task-breakdown) | `agent-skills` | `engineering-lifecycle.md` | Breaks work into ordered tasks. Use when you have a spec or clear requirements and need to break ... |
| 108 | [`security-and-hardening`](./references/engineering-lifecycle.md#security-and-hardening) | `agent-skills` | `engineering-lifecycle.md` | Hardens code against vulnerabilities. Use when auditing an input handler for vulnerabilities, whe... |
| 109 | [`shipping-and-launch`](./references/engineering-lifecycle.md#shipping-and-launch) | `agent-skills` | `engineering-lifecycle.md` | Prepares production launches. Use when preparing to deploy to production, or when asking what nee... |
| 110 | [`source-driven-development`](./references/engineering-lifecycle.md#source-driven-development) | `agent-skills` | `engineering-lifecycle.md` | Grounds every implementation decision in official documentation. Use when you want to verify an a... |
| 111 | [`spec-driven-development`](./references/engineering-lifecycle.md#spec-driven-development) | `agent-skills` | `engineering-lifecycle.md` | Creates specs before coding. Use when starting a new project, feature, or significant change and ... |
| 112 | [`test-driven-development`](./references/engineering-lifecycle.md#test-driven-development) | `agent-skills` | `engineering-lifecycle.md` | Drives development with tests using the red-green-refactor loop. Use when implementing any logic,... |
| 113 | [`using-agent-skills`](./references/engineering-lifecycle.md#using-agent-skills) | `agent-skills` | `engineering-lifecycle.md` | Discovers and invokes agent skills. Use when starting a session, or when you need to decide which... |
| 114 | [`gravitas`](./references/gravitas-reliability.md#gravitas) | `gravitas` | `gravitas-reliability.md` | Use for software implementation, debugging, refactoring, review, migration, and other repository-... |
| 115 | [`gravitas-highstakes`](./references/gravitas-reliability.md#gravitas-highstakes) | `gravitas` | `gravitas-reliability.md` | Mandatory checkpoint skill for irreversible/high-stakes changes (schema migrations, file deletion... |
| 116 | [`gravitas-python`](./references/gravitas-reliability.md#gravitas-python) | `gravitas` | `gravitas-reliability.md` | GRAVITAS extension for Python projects. Adds Python-specific recon, type checking with mypy/pyrig... |
| 117 | [`gravitas-rust`](./references/gravitas-reliability.md#gravitas-rust) | `gravitas` | `gravitas-reliability.md` | Use when building, debugging, reviewing, or modifying Rust projects, Cargo workspaces, or Rust CL... |
| 118 | [`gravitas-typescript`](./references/gravitas-reliability.md#gravitas-typescript) | `gravitas` | `gravitas-reliability.md` | GRAVITAS extension for TypeScript projects. Adds TypeScript-specific recon, strict mode patterns,... |
| 119 | [`gsd-add-tests`](./references/gsd-core.md#gsd-add-tests) | `gsd-core` | `gsd-core.md` | Generate tests for a completed phase based on UAT criteria and implementation |
| 120 | [`gsd-ai-integration-phase`](./references/gsd-core.md#gsd-ai-integration-phase) | `gsd-core` | `gsd-core.md` | Generate an AI-SPEC.md design contract for phases that involve building AI systems. |
| 121 | [`gsd-audit-fix`](./references/gsd-core.md#gsd-audit-fix) | `gsd-core` | `gsd-core.md` | Autonomous audit-to-fix pipeline — find issues, classify, fix, test, commit |
| 122 | [`gsd-audit-milestone`](./references/gsd-core.md#gsd-audit-milestone) | `gsd-core` | `gsd-core.md` | Audit milestone completion against original intent before archiving |
| 123 | [`gsd-audit-uat`](./references/gsd-core.md#gsd-audit-uat) | `gsd-core` | `gsd-core.md` | Cross-phase audit of all outstanding UAT and verification items |
| 124 | [`gsd-autonomous`](./references/gsd-core.md#gsd-autonomous) | `gsd-core` | `gsd-core.md` | Run all remaining phases autonomously — discuss→plan→execute per phase |
| 125 | [`gsd-autopause`](./references/gsd-core.md#gsd-autopause) | `gsd-core` | `gsd-core.md` | Show or drive autopause: status, request a pause now, keep this session, recent records |
| 126 | [`gsd-capture`](./references/gsd-core.md#gsd-capture) | `gsd-core` | `gsd-core.md` | Capture ideas, tasks, notes, and seeds to their destination |
| 127 | [`gsd-cleanup`](./references/gsd-core.md#gsd-cleanup) | `gsd-core` | `gsd-core.md` | Archive accumulated phase directories from completed milestones |
| 128 | [`gsd-code-review`](./references/gsd-core.md#gsd-code-review) | `gsd-core` | `gsd-core.md` | Review source files changed during a phase for bugs, security issues, and code quality problems |
| 129 | [`gsd-complete-milestone`](./references/gsd-core.md#gsd-complete-milestone) | `gsd-core` | `gsd-core.md` | Archive completed milestone and prepare for next version |
| 130 | [`gsd-config`](./references/gsd-core.md#gsd-config) | `gsd-core` | `gsd-core.md` | Configure GSD settings — workflow toggles, advanced knobs, integrations, and model profile |
| 131 | [`gsd-debug`](./references/gsd-core.md#gsd-debug) | `gsd-core` | `gsd-core.md` | Systematic debugging with persistent state across context resets |
| 132 | [`gsd-discuss-phase`](./references/gsd-core.md#gsd-discuss-phase) | `gsd-core` | `gsd-core.md` | Gather phase context through adaptive questioning before planning. |
| 133 | [`gsd-docs-update`](./references/gsd-core.md#gsd-docs-update) | `gsd-core` | `gsd-core.md` | Generate or update project documentation verified against the codebase |
| 134 | [`gsd-eval-review`](./references/gsd-core.md#gsd-eval-review) | `gsd-core` | `gsd-core.md` | Audit an executed AI phase's evaluation coverage and produce an EVAL-REVIEW.md remediation plan. |
| 135 | [`gsd-execute-phase`](./references/gsd-core.md#gsd-execute-phase) | `gsd-core` | `gsd-core.md` | SDD phase execution — execute all plans in a phase with dependency-aware wave parallelization |
| 136 | [`gsd-explore`](./references/gsd-core.md#gsd-explore) | `gsd-core` | `gsd-core.md` | Socratic ideation and idea routing — think through ideas before committing to plans |
| 137 | [`gsd-extract-learnings`](./references/gsd-core.md#gsd-extract-learnings) | `gsd-core` | `gsd-core.md` | Extract decisions, lessons, patterns, and surprises from completed phase artifacts |
| 138 | [`gsd-fast`](./references/gsd-core.md#gsd-fast) | `gsd-core` | `gsd-core.md` | Execute a trivial task inline — no subagents, no planning overhead |
| 139 | [`gsd-forensics`](./references/gsd-core.md#gsd-forensics) | `gsd-core` | `gsd-core.md` | Post-mortem investigation for failed GSD workflows — diagnoses what went wrong. |
| 140 | [`gsd-graphify`](./references/gsd-core.md#gsd-graphify) | `gsd-core` | `gsd-core.md` | Build, query, and inspect the project knowledge graph in .planning/graphs/ |
| 141 | [`gsd-health`](./references/gsd-core.md#gsd-health) | `gsd-core` | `gsd-core.md` | Diagnose planning directory health and optionally repair issues |
| 142 | [`gsd-help`](./references/gsd-core.md#gsd-help) | `gsd-core` | `gsd-core.md` | Show available GSD commands and usage guide |
| 143 | [`gsd-import`](./references/gsd-core.md#gsd-import) | `gsd-core` | `gsd-core.md` | Ingest external plans with conflict detection against project decisions before writing anything. |
| 144 | [`gsd-inbox`](./references/gsd-core.md#gsd-inbox) | `gsd-core` | `gsd-core.md` | Triage and review open GitHub issues and PRs against project templates and contribution guidelines. |
| 145 | [`gsd-ingest-docs`](./references/gsd-core.md#gsd-ingest-docs) | `gsd-core` | `gsd-core.md` | Bootstrap or merge a .planning/ setup from existing ADRs, PRDs, SPECs, and docs in a repo. |
| 146 | [`gsd-manager`](./references/gsd-core.md#gsd-manager) | `gsd-core` | `gsd-core.md` | Interactive command center for managing multiple phases from one terminal |
| 147 | [`gsd-map-codebase`](./references/gsd-core.md#gsd-map-codebase) | `gsd-core` | `gsd-core.md` | Analyze codebase with parallel mapper agents to produce .planning/codebase/ documents |
| 148 | [`gsd-mempalace-capture`](./references/gsd-core.md#gsd-mempalace-capture) | `gsd-core` | `gsd-core.md` | File a phase artifact into MemPalace; mirror decision facts into its temporal KG |
| 149 | [`gsd-mempalace-recall`](./references/gsd-core.md#gsd-mempalace-recall) | `gsd-core` | `gsd-core.md` | Recall decisions, patterns, and surprises from MemPalace before planning |
| 150 | [`gsd-milestone-summary`](./references/gsd-core.md#gsd-milestone-summary) | `gsd-core` | `gsd-core.md` | Generate a comprehensive project summary from milestone artifacts for team onboarding and review |
| 151 | [`gsd-mvp-phase`](./references/gsd-core.md#gsd-mvp-phase) | `gsd-core` | `gsd-core.md` | Plan a phase as a vertical MVP slice — user story, SPIDR splitting, then plan-phase |
| 152 | [`gsd-new-milestone`](./references/gsd-core.md#gsd-new-milestone) | `gsd-core` | `gsd-core.md` | Start a new milestone cycle — update PROJECT.md and route to requirements |
| 153 | [`gsd-new-project`](./references/gsd-core.md#gsd-new-project) | `gsd-core` | `gsd-core.md` | Initialize a new project with deep context gathering and PROJECT.md |
| 154 | [`gsd-next`](./references/gsd-core.md#gsd-next) | `gsd-core` | `gsd-core.md` | Smart entry — detect project state and route to the right next GSD action. |
| 155 | [`gsd-ns-context`](./references/gsd-core.md#gsd-ns-context) | `gsd-core` | `gsd-core.md` | codebase intel \| map graphify docs learnings mempalace |
| 156 | [`gsd-ns-ideate`](./references/gsd-core.md#gsd-ns-ideate) | `gsd-core` | `gsd-core.md` | exploration capture \| explore sketch spike spec capture |
| 157 | [`gsd-ns-manage`](./references/gsd-core.md#gsd-ns-manage) | `gsd-core` | `gsd-core.md` | config workspace \| workstreams thread update ship inbox |
| 158 | [`gsd-ns-project`](./references/gsd-core.md#gsd-ns-project) | `gsd-core` | `gsd-core.md` | project lifecycle \| milestones audits summary |
| 159 | [`gsd-ns-review`](./references/gsd-core.md#gsd-ns-review) | `gsd-core` | `gsd-core.md` | quality gates \| code review debug audit security eval ui |
| 160 | [`gsd-ns-workflow`](./references/gsd-core.md#gsd-ns-workflow) | `gsd-core` | `gsd-core.md` | workflow \| discuss plan execute verify phase progress |
| 161 | [`gsd-onboard`](./references/gsd-core.md#gsd-onboard) | `gsd-core` | `gsd-core.md` | Guide existing codebase onboarding through mapping, doc ingest, and planning setup |
| 162 | [`gsd-pause-work`](./references/gsd-core.md#gsd-pause-work) | `gsd-core` | `gsd-core.md` | Create context handoff when pausing work mid-phase |
| 163 | [`gsd-phase`](./references/gsd-core.md#gsd-phase) | `gsd-core` | `gsd-core.md` | Multi-phase management — add, insert, remove, or edit phases in ROADMAP.md (roadmap phase CRUD) |
| 164 | [`gsd-plan-phase`](./references/gsd-core.md#gsd-plan-phase) | `gsd-core` | `gsd-core.md` | Create detailed phase plan (PLAN.md) with verification loop |
| 165 | [`gsd-plan-review-convergence`](./references/gsd-core.md#gsd-plan-review-convergence) | `gsd-core` | `gsd-core.md` | Cross-AI plan convergence - replan until review concerns are resolved. |
| 166 | [`gsd-pr-branch`](./references/gsd-core.md#gsd-pr-branch) | `gsd-core` | `gsd-core.md` | Create a clean PR branch by filtering out .planning/ commits — ready for code review |
| 167 | [`gsd-profile-user`](./references/gsd-core.md#gsd-profile-user) | `gsd-core` | `gsd-core.md` | Generate developer behavioral profile and create Claude-discoverable artifacts |
| 168 | [`gsd-progress`](./references/gsd-core.md#gsd-progress) | `gsd-core` | `gsd-core.md` | Check progress, advance workflow, or dispatch freeform intent — the unified GSD situational command |
| 169 | [`gsd-quick`](./references/gsd-core.md#gsd-quick) | `gsd-core` | `gsd-core.md` | Execute a quick task with GSD guarantees (atomic commits, state tracking) but skip optional agents |
| 170 | [`gsd-quick-batch`](./references/gsd-core.md#gsd-quick-batch) | `gsd-core` | `gsd-core.md` | Batch several `/gsd-quick`-shaped tasks together — planned, dispatched, and merged as one run |
| 171 | [`gsd-resume-work`](./references/gsd-core.md#gsd-resume-work) | `gsd-core` | `gsd-core.md` | Resume work from previous session with full context restoration |
| 172 | [`gsd-review`](./references/gsd-core.md#gsd-review) | `gsd-core` | `gsd-core.md` | Request cross-AI peer review of phase plans from external AI CLIs |
| 173 | [`gsd-review-backlog`](./references/gsd-core.md#gsd-review-backlog) | `gsd-core` | `gsd-core.md` | Review and promote backlog items to active milestone |
| 174 | [`gsd-secure-phase`](./references/gsd-core.md#gsd-secure-phase) | `gsd-core` | `gsd-core.md` | Retroactively verify threat mitigations for a completed phase |
| 175 | [`gsd-settings`](./references/gsd-core.md#gsd-settings) | `gsd-core` | `gsd-core.md` | Configure GSD workflow toggles and model profile |
| 176 | [`gsd-ship`](./references/gsd-core.md#gsd-ship) | `gsd-core` | `gsd-core.md` | Create PR, run review, and prepare for merge after verification passes |
| 177 | [`gsd-sketch`](./references/gsd-core.md#gsd-sketch) | `gsd-core` | `gsd-core.md` | Sketch UI/design ideas with throwaway HTML mockups, or propose what to sketch next (frontier mode) |
| 178 | [`gsd-spec-phase`](./references/gsd-core.md#gsd-spec-phase) | `gsd-core` | `gsd-core.md` | Clarify WHAT a phase delivers with ambiguity scoring; produces a SPEC.md before discuss-phase. |
| 179 | [`gsd-spike`](./references/gsd-core.md#gsd-spike) | `gsd-core` | `gsd-core.md` | Spike an idea through experiential exploration, or propose what to spike next (frontier mode) |
| 180 | [`gsd-stats`](./references/gsd-core.md#gsd-stats) | `gsd-core` | `gsd-core.md` | Display project statistics — phases, plans, requirements, git metrics, and timeline |
| 181 | [`gsd-surface`](./references/gsd-core.md#gsd-surface) | `gsd-core` | `gsd-core.md` | Toggle which skills are surfaced — apply a profile, list, or disable a cluster without reinstall |
| 182 | [`gsd-thread`](./references/gsd-core.md#gsd-thread) | `gsd-core` | `gsd-core.md` | Manage persistent context threads for cross-session work |
| 183 | [`gsd-ui-phase`](./references/gsd-core.md#gsd-ui-phase) | `gsd-core` | `gsd-core.md` | Generate UI design contract (UI-SPEC.md) for frontend phases |
| 184 | [`gsd-ui-review`](./references/gsd-core.md#gsd-ui-review) | `gsd-core` | `gsd-core.md` | Retroactive 6-pillar visual audit of implemented frontend code |
| 185 | [`gsd-ultraplan-phase`](./references/gsd-core.md#gsd-ultraplan-phase) | `gsd-core` | `gsd-core.md` | [BETA] Offload plan phase to Claude Code's ultraplan cloud; review in browser and import back. |
| 186 | [`gsd-undo`](./references/gsd-core.md#gsd-undo) | `gsd-core` | `gsd-core.md` | Safe git revert. Roll back phase or plan commits using the phase manifest with dependency checks. |
| 187 | [`gsd-update`](./references/gsd-core.md#gsd-update) | `gsd-core` | `gsd-core.md` | Update GSD to latest version with changelog display |
| 188 | [`gsd-validate-phase`](./references/gsd-core.md#gsd-validate-phase) | `gsd-core` | `gsd-core.md` | Retroactively audit and fill Nyquist validation gaps for a completed phase |
| 189 | [`gsd-verify-work`](./references/gsd-core.md#gsd-verify-work) | `gsd-core` | `gsd-core.md` | Validate built features through conversational UAT |
| 190 | [`gsd-workspace`](./references/gsd-core.md#gsd-workspace) | `gsd-core` | `gsd-core.md` | Manage GSD workspaces — create, list, or remove isolated workspace environments |
| 191 | [`gsd-workstreams`](./references/gsd-core.md#gsd-workstreams) | `gsd-core` | `gsd-core.md` | Manage parallel workstreams — list, create, switch, status, progress, complete, and resume |
| 192 | [`nvidia-skill-finder`](./references/specialist-tools.md#nvidia-skill-finder) | `nvidia-skill-finder` | `specialist-tools.md` | Use for NVIDIA-related requests where an NVIDIA skill might help, even if the user did not ask fo... |
| 193 | [`reverse-engineer-anything`](./references/specialist-tools.md#reverse-engineer-anything) | `reverse-engineer-anything` | `specialist-tools.md` | Reverse engineer native, managed, Electron/JavaScript, packaged, firmware, and browser targets wi... |
| 194 | [`skillevaluator`](./references/specialist-tools.md#skillevaluator) | `skillevaluator` | `specialist-tools.md` | Run and interpret SkillEvaluator for agent skills. Use for any skill benchmark or eval - validati... |
| 195 | [`brainstorming`](./references/superpowers-workflows.md#brainstorming) | `superpowers` | `superpowers-workflows.md` | You MUST use this before any creative work - creating features, building components, adding funct... |
| 196 | [`diagnosing-superpowers`](./references/superpowers-workflows.md#diagnosing-superpowers) | `superpowers` | `superpowers-workflows.md` | Use when a superpowers session went wrong and your human partner wants to know why — repeated wor... |
| 197 | [`dispatching-parallel-agents`](./references/superpowers-workflows.md#dispatching-parallel-agents) | `superpowers` | `superpowers-workflows.md` | Use when facing 2+ independent tasks that can be worked on without shared state or sequential dep... |
| 198 | [`executing-plans`](./references/superpowers-workflows.md#executing-plans) | `superpowers` | `superpowers-workflows.md` | Use when executing an implementation plan in the current session as the implementer yourself — yo... |
| 199 | [`finishing-a-development-branch`](./references/superpowers-workflows.md#finishing-a-development-branch) | `superpowers` | `superpowers-workflows.md` | Use when implementation is complete, all tests pass, and you need to decide how to integrate the ... |
| 200 | [`receiving-code-review`](./references/superpowers-workflows.md#receiving-code-review) | `superpowers` | `superpowers-workflows.md` | Use when receiving code review feedback, before implementing suggestions, especially if feedback ... |
| 201 | [`requesting-code-review`](./references/superpowers-workflows.md#requesting-code-review) | `superpowers` | `superpowers-workflows.md` | Use when completing tasks, implementing major features, or before merging to verify work meets re... |
| 202 | [`subagent-driven-development`](./references/superpowers-workflows.md#subagent-driven-development) | `superpowers` | `superpowers-workflows.md` | Use when executing implementation plans with independent tasks in the current session |
| 203 | [`systematic-debugging`](./references/superpowers-workflows.md#systematic-debugging) | `superpowers` | `superpowers-workflows.md` | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes |
| 204 | [`test-driven-development-superpowers`](./references/superpowers-workflows.md#test-driven-development-superpowers) | `superpowers` | `superpowers-workflows.md` | Use when implementing any feature or bugfix, before writing implementation code |
| 205 | [`using-git-worktrees`](./references/superpowers-workflows.md#using-git-worktrees) | `superpowers` | `superpowers-workflows.md` | Use when starting feature work that needs isolation from current workspace or before executing im... |
| 206 | [`using-superpowers`](./references/superpowers-workflows.md#using-superpowers) | `superpowers` | `superpowers-workflows.md` | Use when starting any conversation - establishes how to find and use skills, requiring skill invo... |
| 207 | [`verification-before-completion`](./references/superpowers-workflows.md#verification-before-completion) | `superpowers` | `superpowers-workflows.md` | Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - ... |
| 208 | [`writing-plans`](./references/superpowers-workflows.md#writing-plans) | `superpowers` | `superpowers-workflows.md` | Use when you have a spec or requirements for a multi-step task, before touching code |
| 209 | [`writing-skills`](./references/superpowers-workflows.md#writing-skills) | `superpowers` | `superpowers-workflows.md` | Use when creating new skills, editing existing skills, or verifying skills work before deployment |

---

## ⚡ Installation

<img src="./assets/13-terminal-quickstart.png" alt="Terminal Quickstart Screenshot" width="100%" />

Clone directly into your agent's global skills folder (`~/.agents/skills/` is recognized across Gemini CLI, Codex, and Copilot CLI):

```bash
git clone https://github.com/JAHYNGROUPOFTRADERS/omni-dev-skill.git ~/.agents/skills/omni-dev-skill
```

Link it into **Antigravity / Gemini CLI** global skills:

```bash
ln -s ~/.agents/skills/omni-dev-skill ~/.gemini/config/skills/omni-dev-skill
```

Optional — also install **GSD Core v1.25.0** runtime hooks & slash commands directly:

```bash
npx @opengsd/gsd-core@latest --antigravity --global
```

Then start a project with `/gsd-new-project` or onboard an existing repo with `/gsd-onboard` — every matching workflow routes cleanly through `SKILL.md` to the exact reference module.

---

## 📜 License & Attribution

Compiled and curated by **[JAHYNGROUPOFTRADERS](https://github.com/JAHYNGROUPOFTRADERS)** for unified AI engineering workflows. Individual upstream skill suites (`gsd-core`, `ecc`, `superpowers`, `agent-skills`, `cloudflare`, `gravitas`, `graphify`, `understand-anything`, `reverse-engineer-anything`, `skillevaluator`, `nvidia-skill-finder`) retain their respective upstream licenses and attributions.
