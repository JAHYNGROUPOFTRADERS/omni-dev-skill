<div align="center">

<img src="./assets/01-hero-banner.png" alt="OMNI DEV SKILL — 78 Unique Skills, One Unified AI Engineering Core" width="100%" />

# ⚡ OMNI DEV SKILL

**All 6 AI engineering skill suites fused into ONE clean, progressive-disclosure skill.**

![Skills](https://img.shields.io/badge/Skills-78%20Unique%20(79%20Entries)-00f0ff?style=for-the-badge&labelColor=0b0e1e)
![Suites](https://img.shields.io/badge/Suites-6%20Merged-a855f7?style=for-the-badge&labelColor=0b0e1e)
![Modules](https://img.shields.io/badge/Modules-5%20Domain%20Refs-10b981?style=for-the-badge&labelColor=0b0e1e)
![Knowledge](https://img.shields.io/badge/Knowledge-~950%20KB-ff7a18?style=for-the-badge&labelColor=0b0e1e)

[Architecture](#-architecture) • [Pipeline](#-engineering-lifecycle) • [Cloudflare Stack](#-cloudflare-edge--ai-agents) • [Knowledge Graph](#-codebase-intelligence--reliability) • [Install](#-installation) • [Full Skill Index](#-included-skill-suites)

</div>

---

## 🚀 Why Omni Dev Skill?

Instead of juggling dozens of separate skills across different plugins and folders, **`omni-dev-skill`** merges **every single skill** into one unified repository with a lightweight router (`SKILL.md`) and 5 organized domain modules (`references/`).

- **Zero context bloat** — Progressive disclosure loads only the exact module & skill section needed for the current prompt.
- **Nothing lost** — All **79 skill entries** (**78 unique skills**, with both `test-driven-development` editions preserved) are compiled in full with their triggers and instructions.
- **Works anywhere** — Compatible with Antigravity, Gemini CLI, Claude Code, Codex, Copilot CLI, and any agent that reads `SKILL.md`.
- **Machine-readable index** — Includes [`catalog.json`](./catalog.json) with every skill's slug, suite, domain group, trigger description, and size.

---

## 🧠 Architecture

<img src="./assets/02-skill-architecture.png" alt="Unified Skill Router Architecture" width="100%" />

```text
omni-dev-skill/
├── SKILL.md                           # Lightweight master router & non-negotiables
├── catalog.json                       # Machine-readable index of all 79 skill entries
├── README.md                          # Visual documentation & install guide
├── assets/                            # 5 custom cyberpunk visuals
│   ├── 01-hero-banner.png
│   ├── 02-skill-architecture.png
│   ├── 03-engineering-lifecycle.png
│   ├── 04-cloudflare-stack.png
│   └── 05-knowledge-graph.png
└── references/                        # Full compiled skill bodies by domain
    ├── engineering-lifecycle.md       # 26 skills (agent-skills)
    ├── superpowers-workflows.md       # 15 skills (superpowers)
    ├── cloudflare-edge.md             # 22 skills (cloudflare)
    ├── gravitas-reliability.md        #  5 skills (gravitas + gravitas-rust)
    └── code-intelligence.md           # 11 skills (graphify + understand-anything)
```

---

## 🔄 Engineering Lifecycle

<img src="./assets/03-engineering-lifecycle.png" alt="End-to-End Engineering Lifecycle Pipeline" width="100%" />

Every non-trivial task flows through a disciplined **5-stage pipeline**:
1. **IDEA** — `idea-refine`, `brainstorming`, `interview-me`, `context-engineering`
2. **SPEC** — `spec-driven-development`, `writing-plans`, `api-and-interface-design`, `constraint-driven-development`
3. **BUILD** — `incremental-implementation`, `frontend-ui-engineering`, `subagent-driven-development`, `using-git-worktrees`
4. **TEST** — `test-driven-development`, `systematic-debugging`, `code-review-and-quality`, `accessibility-engineering`, `security-and-hardening`
5. **SHIP** — `ci-cd-and-automation`, `observability-and-instrumentation`, `performance-optimization`, `shipping-and-launch`

---

## ☁️ Cloudflare Edge & AI Agents

<img src="./assets/04-cloudflare-stack.png" alt="Cloudflare Edge & AI Agents Stack" width="100%" />

Includes **22 Cloudflare skills** covering:
- **Workers & CLI:** `cloudflare`, `workers-best-practices`, `workers-development`, `wrangler`, `cf-cli`, `frameworks-on-cloudflare`, `nextjs-on-cloudflare`, `cloudflare-app-bootstrap`
- **AI Agents & State:** `agents-sdk`, `durable-objects`, `sandbox-stable`, `sandbox-next`, `sandbox-migrate-to-next`
- **Data & Messaging:** `basin` (R2 Iceberg & SQL), `k2` (durable log streams), `cloudflare-email-service`
- **Security & Performance:** `cloudflare-one`, `cloudflare-one-migrations`, `gateway-workers`, `turnstile-spin`, `web-perf`, `workers-profiling`

---

## 🕸️ Codebase Intelligence & Reliability

<img src="./assets/05-knowledge-graph.png" alt="Codebase Intelligence & Knowledge Graph" width="100%" />

Combines **Graphify**, **Understand-Anything**, and **Gravitas**:
- **Graphify (`1`):** Persistent knowledge graphs, god-node detection, community clustering, path/query/explain workflows.
- **Understand-Anything (`10`):** `understand`, `understand-chat`, `understand-dashboard`, `understand-diff`, `understand-domain`, `understand-explain`, `understand-figma`, `understand-knowledge`, `understand-onboard`, `understand-publish`.
- **Gravitas (`5`):** `gravitas`, `gravitas-highstakes`, `gravitas-rust`, `gravitas-python`, `gravitas-typescript`.

---

## 📦 Included Skill Suites

| Suite | Count | Domain Module | Size |
|-------|------:|---------------|-----:|
| `agent-skills` | 26 | [`references/engineering-lifecycle.md`](./references/engineering-lifecycle.md) | ~368 KB |
| `superpowers` | 15 | [`references/superpowers-workflows.md`](./references/superpowers-workflows.md) | ~156 KB |
| `cloudflare` | 22 | [`references/cloudflare-edge.md`](./references/cloudflare-edge.md) | ~221 KB |
| `gravitas` | 5 | [`references/gravitas-reliability.md`](./references/gravitas-reliability.md) | ~23 KB |
| `understand-anything` + `graphify` | 11 | [`references/code-intelligence.md`](./references/code-intelligence.md) | ~182 KB |
| **Total** | **79 entries (78 unique)** | **5 modules** | **~950 KB** |

---

## ⚡ Installation

Clone directly into your agent's global skills folder (`~/.agents/skills/` is recognized across Gemini CLI, Codex, and Copilot CLI):

```bash
git clone https://github.com/JAHYNGROUPOFTRADERS/omni-dev-skill.git ~/.agents/skills/omni-dev-skill
```

Or link it into Gemini / Antigravity config skills:

```bash
ln -s ~/.agents/skills/omni-dev-skill ~/.gemini/config/skills/omni-dev-skill
```

Then simply use your agent normally — whenever a task matches any engineering, Cloudflare, debugging, reliability, or codebase-intelligence workflow, the agent routes via `SKILL.md` to the exact reference module.

---

## License

Compiled for personal workflow unification. Individual source skills retain their respective upstream licenses and attributions.
