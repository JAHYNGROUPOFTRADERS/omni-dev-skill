---
name: omni-dev-skill
description: Use when working on software engineering, architecture, planning, spec-driven phase loops (GSD Core), multi-agent ECC workflows/councils/evals, debugging, TDD, UI/UX, accessibility, security, performance, CI/CD, git workflows, Cloudflare Workers/Agents/Zero Trust, Rust/Python/TypeScript reliability, codebase knowledge graphs, reverse engineering (REA), skill benchmarking (SkillEvaluator), or NVIDIA SDK discovery across any project.
---

# Omni Dev Skill

A single unified AI engineering skill combining **10 skill suites** (**209 entries / 208 unique skills**) into one progressive-disclosure router.

> **How to use:** Do **not** load every reference file at once. Match the user's task to the right module below, read only the relevant section(s) of that file, and follow those instructions directly.

---

## Domain Router

| Task / Trigger | Reference Module | Suites Included | Count |
|----------------|------------------|-----------------|-------|
| Spec-driven 5-step phase loop (Discuss → Plan → Execute → Verify → Ship), milestones, quick tasks, audits, AI evals, UI review, graphify, mempalace, workstreams, namespace routers | [references/gsd-core.md](references/gsd-core.md) | `gsd-core` | 73 |
| Multi-agent councils, eval harnesses, testing/verification loops, continuous learning, unified memory, context budget, strategic compaction, code tours, production/click-path audits, hookify rules, skill authoring/compliance | [references/ecc-skills.md](references/ecc-skills.md) | `ecc` | 54 |
| Ideas, specs, PRDs, planning, API design, frontend UI, accessibility, TDD, debugging, code review, simplification, security, performance, observability, CI/CD, git, migrations, docs/ADRs, launch | [references/engineering-lifecycle.md](references/engineering-lifecycle.md) | `agent-skills` | 26 |
| Cloudflare Workers, Wrangler, `cf` CLI, Agents SDK, Durable Objects, R2/Basin Iceberg & SQL, K2 Streams, Sandbox SDK, Turnstile, Email Service, Gateway Workers, Cloudflare One / Zero Trust, Next.js/frameworks on Workers, web perf & profiling | [references/cloudflare-edge.md](references/cloudflare-edge.md) | `cloudflare` | 22 |
| Brainstorming, writing/executing plans, parallel subagents, git worktrees, finishing branches, systematic debugging, TDD (superpowers edition), code review protocols, writing skills, verification gates | [references/superpowers-workflows.md](references/superpowers-workflows.md) | `superpowers` | 15 |
| Turning codebases, docs, domains, or Figma designs into persistent knowledge graphs, tours, diffs, onboarding guides, or architecture queries | [references/code-intelligence.md](references/code-intelligence.md) | `graphify`, `understand-anything` | 11 |
| Scoped recon, adaptive planning, evidence-backed verification, high-stakes safety checkpoints, Rust / Python / TypeScript language profiles | [references/gravitas-reliability.md](references/gravitas-reliability.md) | `gravitas` | 5 |
| Reverse engineering shipped binaries/packages/Electron/firmware/browser targets (REA), Tier 1–3 skill benchmarking & CI gating (SkillEvaluator), and NVIDIA SDK/hardware skill discovery | [references/specialist-tools.md](references/specialist-tools.md) | `reverse-engineer-anything`, `skillevaluator`, `nvidia-skill-finder` | 3 |

A machine-readable index of every skill (slug, suite, group, trigger description, size) is available in [catalog.json](catalog.json).

---

## Quick Lookup by Phase

1. **Understand, Map & Reverse Engineer**
   - Unfamiliar codebase or architecture question → `graphify`, `understand`, `understand-chat`, `understand-explain`, `understand-domain`, `understand-onboard`, `gsd-map-codebase`, `gsd-graphify`
   - Figma design analysis → `understand-figma`
   - Git diff / PR impact → `understand-diff`
   - Shipped binary / APK / Electron / firmware / browser RE → `reverse-engineer-anything` (`references/specialist-tools.md`)
2. **Ideate, Discuss & Specify**
   - Underspecified request → `interview-me`, `idea-refine`, `brainstorming`, `gsd-explore`, `gsd-discuss-phase`
   - Requirements, specs & contracts → `spec-driven-development`, `constraint-driven-development`, `api-and-interface-design`, `gsd-spec-phase`
   - Implementation plans → `planning-and-task-breakdown`, `writing-plans`, `gsd-plan-phase`, `gsd-plan-review-convergence`
3. **Build & Execute**
   - Phase loop & autonomous execution → `gsd-execute-phase`, `gsd-autonomous`, `gsd-quick`, `gsd-fast`, `gsd-mvp-phase`
   - Thin vertical slices → `incremental-implementation`, `executing-plans`, `subagent-driven-development`, `dispatching-parallel-agents`, `using-git-worktrees`
   - UI & accessibility → `frontend-ui-engineering`, `accessibility-engineering`, `browser-testing-with-devtools`, `gsd-ui-phase`, `gsd-ui-review`
   - Edge & AI agents → `references/cloudflare-edge.md`
   - NVIDIA GPU / AI SDKs → `nvidia-skill-finder` (`references/specialist-tools.md`)
   - Language-specific rigor → `gravitas`, `gravitas-rust`, `gravitas-python`, `gravitas-typescript` (`references/gravitas-reliability.md`)
4. **Debug, Test, Evaluate & Harden**
   - Red-green-refactor → `test-driven-development` / `test-driven-development-superpowers`, `gsd-add-tests`
   - Root-cause debugging → `debugging-and-error-recovery`, `systematic-debugging`, `gsd-debug`, `gsd-forensics`
   - Security, reliability & high-stakes ops → `security-and-hardening`, `gravitas-highstakes`, `doubt-driven-development`, `gsd-secure-phase`
   - Code quality & simplification → `code-review-and-quality`, `requesting-code-review`, `receiving-code-review`, `code-simplification`, `gsd-code-review`
   - AI & Skill benchmarking → `skillevaluator`, `gsd-eval-review`, `gsd-verify-work`
5. **Ship, Observe & Maintain**
   - CI/CD & releases → `ci-cd-and-automation`, `git-workflow-and-versioning`, `shipping-and-launch`, `finishing-a-development-branch`, `gsd-ship`, `gsd-pr-branch`
   - Performance & telemetry → `performance-optimization`, `web-perf`, `workers-profiling`, `observability-and-instrumentation`
   - Milestones, docs & cleanup → `gsd-complete-milestone`, `gsd-milestone-summary`, `gsd-docs-update`, `deprecation-and-migration`, `documentation-and-adrs`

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
