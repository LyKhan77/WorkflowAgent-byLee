# WorkflowAgent-byLee

<p align="center">
  <img src="./assets/poster.svg" alt="WorkflowAgent-byLee — Always-on principal-engineer persona and workflow template for AI coding agents" width="100%" />
</p>

A lean, single-source-of-truth behavioral persona and adaptive engineering workflow template for AI coding agents (Antigravity, Claude Code, Codex, Cursor, Oh My Pi, GitHub Copilot).

Built to make agents act like a **demanding principal engineer** instead of a sycophantic code generator:
- **Critical evaluation first** — challenges false premises, audits flaws by severity, provides counterarguments on proposals/claims, holds ground when right, and never fabricates data.
- **Structured research & brainstorming** — locks *Destination*, *Out of Scope*, and *Fog of War*, explores breadth-first via round-based Q&A (`Q1`, `Q2`, `->` defaults), and verifies facts against primary sources before writing specs.
- **Adaptive scale triage (Light / Medium / Large)** — sizes process weight to real risk and scope: zero ceremony on 1–2 file patches, root-cause debugging + TDD on medium bugs/features, and right-sized post-discussion design + isolated execution + diff review on large/risky changes.
- **Language-adaptive by default** — automatically matches the user's conversation language while keeping code, documentation, specs, comments, and commits strictly in **Technical English**.

---

## Workflow Architecture

<p align="center">
  <img src="./assets/workflow.svg" alt="WorkflowAgent-byLee — Adaptive Light/Medium/Large engineering workflow from critical evaluation through discovery, single-owner spec/execution routing, verification, and optional companion ecosystem" width="100%" />
</p>

---

## Why Always-On Root Rules (Not a Skill Alone)

Modern coding agents load `SKILL.md` files via **progressive disclosure** (on-demand): only the skill name and description enter the initial context. A global persona, critical stance, scale triage, and language policy will **not** stay active on every turn if packaged solely as an on-demand skill.

This repository treats **always-on root rules** (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `copilot-instructions.md`, `.cursor/rules/*.mdc`) as the primary installation target, and delegates optional specialized workflows to installed skills with **single-owner boundaries** (no overlapping ceremonies).

---

## Repository Layout

| File | Purpose |
|---|---|
| [`GUIDELINES.md`](./GUIDELINES.md) | **Single source of truth.** Standalone, zero-dependency base persona template with adaptive scale triage and `<!-- Core Agent Guidelines -->` update markers. |
| [`ADDONS.md`](./ADDONS.md) | Optional routing, anti-redundancy ownership rules, and agent-specific precedence notes (`mattpocock/skills`, `OpenSpec`, `Superpowers`, `ponytail`, `caveman`, Context7 MCP, RTK, Oh My Pi). |
| [`assets/`](./assets) | Vector poster (`poster.svg`) and adaptive workflow architecture diagram (`workflow.svg`). |
| [`LICENSE`](./LICENSE) | MIT License. |

---

## Recommended Companion Stack & Credits (Optional — Install First)

`GUIDELINES.md` works **standalone with zero external dependencies**. However, `WorkflowAgent-byLee` is designed as a lightweight orchestrator that correlates cleanly—with strict single-owner boundaries to avoid overlap—with the work of these open-source creators.

If you want the full ecosystem, **install whichever companions fit your workflow first** (from their official repositories below) before running the Agent Setup Prompt, so your agent detects and wires only what exists locally:

| Companion & Creator | How It Correlates with `WorkflowAgent-byLee` | Official Repo (Install First) |
|---|---|---|
| **Andrej Karpathy Skills** — *Multica / Forrest Chang* (distilled from *Andrej Karpathy*) | Forms the core guardrails in **Section 4**: *Think Before Coding*, *Surgical Changes*, and *Goal-Driven Verification*. Already embedded in `GUIDELINES.md` (no separate install needed). | [`multica-ai/andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills) |
| **Matt Pocock's Agent Skills** — *Matt Pocock* | Owns **Section 3 (Discovery & Alignment)**: round-based decision-tree Q&A (`grilling`), fresh-context primary-source subagents (`research`), and multi-session scope mapping (`wayfinder`). | [`mattpocock/skills`](https://github.com/mattpocock/skills) |
| **OpenSpec** — *Fission AI* | Owns **Large Living Specs** (`propose` -> delta `specs/` -> `apply` -> `validate` & `archive`) **only** in repos using `openspec/`, replacing point-in-time spec files. | [`Fission-AI/OpenSpec`](https://github.com/Fission-AI/OpenSpec) |
| **Superpowers** — *Jesse Vincent / Prime Radiant* | Owns the **Medium/Large Execution Engine**: `systematic-debugging`, `writing-plans`, `using-git-worktrees`, `executing-plans` / `subagent-driven-development`, `test-driven-development`, `verification-before-completion`, `requesting-code-review`, and `finishing-a-development-branch`. | [`obra/superpowers`](https://github.com/obra/superpowers) |
| **Ponytail** — *Dietrich Gebert* | Shapes the minimalism reuse ladder and skipped/risk footer across all scales; adds on-demand `lite`/`full`/`ultra` modes and `ponytail-review`. | [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail) |
| **Caveman** — *Julius Brussee* | Inspires **Section 2 (Output Economy)** and adds on-demand ultra-compression (`/caveman`, `/ultracave`) without forcing broken grammar by default. | [`JuliusBrussee/caveman`](https://github.com/JuliusBrussee/caveman) |
| **Context7 MCP** — *Upstash* | Reinforces **Section 1 (Zero Fabrication)** and **Section 3 (Primary Sources)** with live, version-specific library and API docs. | [`upstash/context7`](https://github.com/upstash/context7) |
| **RTK (Rust Token Killer)** — *RTK AI* | Complements **Section 2 (Output Economy)** on the input side by condensing noisy shell command output before it enters context. | [`rtk-ai/rtk`](https://github.com/rtk-ai/rtk) |

See [`ADDONS.md`](./ADDONS.md) for anti-redundancy ownership rules and agent-specific integration details.

---

## Quick Setup: Configure with Your Agent (Recommended)

Instead of running a fragile shell script that may overwrite existing configs, let your own coding agent inspect your environment and merge the template safely.

Copy and paste the prompt below into your agent:

```text
Configure my AI coding agent(s) using the persona template from https://github.com/LyKhan77/WorkflowAgent-byLee.

Follow this exact sequence and DO NOT edit any files until I explicitly approve:

1. Read `GUIDELINES.md` and `ADDONS.md` from the repository. (If network/web fetch is unavailable in your environment, ask me to clone the repository locally and provide the local path instead.)
2. Inspect my environment (read-only):
   - Detect which AI coding agents are installed and locate their global/root instruction files (e.g., `~/.gemini/GEMINI.md`, `~/.codex/AGENTS.md`, `~/.claude/CLAUDE.md`, `~/.omp/agent/AGENTS.md`, `~/.copilot/copilot-instructions.md`, or `.cursor/rules/`).
   - Check which existing operational rules (e.g., RTK, Context7) or conflicting inline persona rules already exist.
   - Check which optional companions from `ADDONS.md` are actually installed (only wire routing rules for companions that exist locally following the single-owner rules in `ADDONS.md`; list missing recommended companions as optional suggestions with their official repo links—do NOT auto-install them).
3. Ask me in ONE concise round (with recommended defaults) to confirm:
   - Conversation language policy: adaptive to my prompt language (default) or pinned to a fixed language (e.g., Indonesian, English, Japanese), while keeping Technical English for code/docs.
   - Scope: global user root files vs current project root, and which detected agents to update.
   - Which detected optional add-ons from `ADDONS.md` to include, and whether to replace redundant inline rules while preserving operational rules (such as RTK and Context7).
4. Show me the exact final customized `<!-- Core Agent Guidelines -->` block and target file list, then wait for my confirmation.
5. After I approve:
   - Insert or update ONLY the section bounded by `<!-- Core Agent Guidelines -->` and `<!-- End Core Agent Guidelines -->` (idempotent update).
   - Never delete or overwrite unrelated existing rules unless I explicitly approved removing redundant duplicates.
   - Verify all modified files on disk and report file paths, line counts, and any remaining risks.
```

---

## Manual Installation

If you prefer setting it up manually:

1. Copy the block between `<!-- Core Agent Guidelines -->` and `<!-- End Core Agent Guidelines -->` from [`GUIDELINES.md`](./GUIDELINES.md).
2. Optionally append matching routing rows from [`ADDONS.md`](./ADDONS.md) directly before `<!-- End Core Agent Guidelines -->`, or pin a fixed conversation language if you do not want adaptive matching.
3. Paste it into your agent's root instruction file (preserving existing operational rules):

| Agent | Global Root File | Project-Level File |
|---|---|---|
| Antigravity (`agy`) | `~/.gemini/GEMINI.md` | `./GEMINI.md` or `./AGENTS.md` |
| Codex (`codex`) | `~/.codex/AGENTS.md` | `./AGENTS.md` |
| Claude Code | `~/.claude/CLAUDE.md` | `./CLAUDE.md` |
| Oh My Pi (`omp`) | `~/.omp/agent/AGENTS.md` | `./AGENTS.md` |
| GitHub Copilot | `~/.copilot/copilot-instructions.md` | `.github/copilot-instructions.md` |
| Cursor | Cursor User Rules | `.cursor/rules/core-guidelines.mdc` (`alwaysApply: true`) |

---

## Updating Later

Because the block is wrapped in explicit markers:

```html
<!-- Core Agent Guidelines -->
...
<!-- End Core Agent Guidelines -->
```

Re-running the setup prompt safely replaces only the guidelines block without touching your other rules.
