---
name: omni-dev-skill
description: Use when working on software engineering, architecture, planning, debugging, TDD, UI/UX, accessibility, security, performance, CI/CD, git workflows, Cloudflare Workers/Agents/Zero Trust, Rust/Python/TypeScript reliability, or codebase knowledge graphs across any project.
---

# Omni Dev Skill

A single unified AI engineering skill combining **6 skill suites** (**79 entries / 78 unique skills**) into one progressive-disclosure router.

> **How to use:** Do **not** load every reference file at once. Match the user's task to the right module below, read only the relevant section(s) of that file, and follow those instructions directly.

---

## Domain Router

| Task / Trigger | Reference Module | Suites Included | Count |
|----------------|------------------|-----------------|-------|
| Ideas, specs, PRDs, planning, API design, frontend UI, accessibility, TDD, debugging, code review, simplification, security, performance, observability, CI/CD, git, migrations, docs/ADRs, launch | [references/engineering-lifecycle.md](references/engineering-lifecycle.md) | `agent-skills` | 26 |
| Brainstorming, writing/executing plans, parallel subagents, git worktrees, finishing branches, systematic debugging, TDD (superpowers edition), code review protocols, writing skills, verification gates | [references/superpowers-workflows.md](references/superpowers-workflows.md) | `superpowers` | 15 |
| Cloudflare Workers, Wrangler, `cf` CLI, Agents SDK, Durable Objects, R2/Basin Iceberg & SQL, K2 Streams, Sandbox SDK, Turnstile, Email Service, Gateway Workers, Cloudflare One / Zero Trust, Next.js/frameworks on Workers, web perf & profiling | [references/cloudflare-edge.md](references/cloudflare-edge.md) | `cloudflare` | 22 |
| Scoped recon, adaptive planning, evidence-backed verification, high-stakes safety checkpoints, Rust / Python / TypeScript language profiles | [references/gravitas-reliability.md](references/gravitas-reliability.md) | `gravitas` | 5 |
| Turning codebases, docs, domains, or Figma designs into persistent knowledge graphs, tours, diffs, onboarding guides, or architecture queries | [references/code-intelligence.md](references/code-intelligence.md) | `graphify`, `understand-anything` | 11 |

A machine-readable index of every skill (slug, suite, group, trigger description, size) is available in [catalog.json](catalog.json).

---

## Quick Lookup by Phase

1. **Understand & Explore**
   - Unfamiliar codebase or architecture question → `graphify`, `understand`, `understand-chat`, `understand-explain`, `understand-domain`, `understand-onboard` (`references/code-intelligence.md`)
   - Figma design analysis → `understand-figma` (`references/code-intelligence.md`)
   - Git diff / PR impact → `understand-diff` (`references/code-intelligence.md`)
2. **Ideate, Clarify & Specify**
   - Underspecified request → `interview-me`, `idea-refine`, `brainstorming`
   - Requirements & contracts → `spec-driven-development`, `constraint-driven-development`, `api-and-interface-design`
   - Implementation plans → `planning-and-task-breakdown`, `writing-plans`
3. **Build & Execute**
   - Thin vertical slices → `incremental-implementation`, `executing-plans`, `subagent-driven-development`, `dispatching-parallel-agents`, `using-git-worktrees`
   - UI & accessibility → `frontend-ui-engineering`, `accessibility-engineering`, `browser-testing-with-devtools`
   - Edge & AI agents → `references/cloudflare-edge.md`
   - Language-specific rigor → `gravitas`, `gravitas-rust`, `gravitas-python`, `gravitas-typescript` (`references/gravitas-reliability.md`)
4. **Debug, Test & Harden**
   - Red-green-refactor → `test-driven-development` / `test-driven-development-superpowers`
   - Root-cause debugging → `debugging-and-error-recovery`, `systematic-debugging`
   - Security, reliability & high-stakes ops → `security-and-hardening`, `gravitas-highstakes`, `doubt-driven-development`
   - Code quality & simplification → `code-review-and-quality`, `requesting-code-review`, `receiving-code-review`, `code-simplification`
5. **Ship, Observe & Maintain**
   - CI/CD & releases → `ci-cd-and-automation`, `git-workflow-and-versioning`, `shipping-and-launch`, `finishing-a-development-branch`
   - Performance & telemetry → `performance-optimization`, `web-perf`, `workers-profiling`, `observability-and-instrumentation`
   - Deprecation & docs → `deprecation-and-migration`, `documentation-and-adrs`

---

## Core Non-Negotiables

- **Evidence before assertions:** Never claim a fix, build, or test passed without running the verification command and observing its output.
- **Minimal, surgical changes:** Solve the root cause, avoid speculative bloat, and keep diffs reviewable.
- **High-stakes checkpoint:** For irreversible actions (schema migrations, destructive deletions, auth/security changes, production config, force-pushes), load `gravitas-highstakes` first.
- **Rust verification gate:** When editing Rust crates, pass `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test`.
- **Progressive disclosure:** Read only the matching section in `references/*.md` (grep for `## <skill-slug>`) instead of loading the entire file when context is tight.

---

## Note on Overlapping Skills

`test-driven-development` existed in both `agent-skills` and `superpowers`. Both versions are preserved so no rule or workflow is lost:
- `test-driven-development` in [references/engineering-lifecycle.md](references/engineering-lifecycle.md)
- `test-driven-development-superpowers` in [references/superpowers-workflows.md](references/superpowers-workflows.md)
