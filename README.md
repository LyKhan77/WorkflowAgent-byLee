# WorkflowAgent-byLee

<p align="center">
  <img src="./assets/poster.svg" alt="WorkflowAgent-byLee — Always-on principal-engineer persona and workflow template for AI coding agents" width="100%" />
</p>

A lean, single-source-of-truth behavioral persona and engineering workflow template for AI coding agents (Antigravity, Claude Code, Codex, Cursor, Oh My Pi, GitHub Copilot).

Built to make agents act like a **demanding principal engineer** instead of a sycophantic code generator:
- **Critical evaluation first** — challenges false premises, audits flaws by severity, provides counterarguments on proposals/claims, holds ground when right, and never fabricates data.
- **Structured research & brainstorming** — locks *Destination*, *Out of Scope*, and *Fog of War*, explores breadth-first via round-based Q&A (`Q1`, `Q2`, `->` defaults), and verifies facts against primary sources before writing specs.
- **Minimal, surgical execution** — states assumptions upfront, follows a strict reuse ladder, touches only requested scope, and verifies outcomes before claiming completion.
- **Bilingual-friendly** — separates conversation language from technical/artifact language cleanly.

---

## Workflow Architecture

<p align="center">
  <img src="./assets/workflow.svg" alt="WorkflowAgent-byLee — End-to-end workflow architecture from user prompt through critical evaluation, research grilling, surgical execution, and optional companion ecosystem" width="100%" />
</p>

---

## Why Always-On Root Rules (Not a Skill Alone)

Modern coding agents load `SKILL.md` files via **progressive disclosure** (on-demand): only the skill name and description enter the initial context. A global persona, critical stance, and language policy will **not** stay active on every turn if packaged solely as an on-demand skill.

This repository treats **always-on root rules** (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `copilot-instructions.md`, `.cursor/rules/*.mdc`) as the primary installation target, and delegates optional heavy workflows to skills only when installed.

---

## Repository Layout

| File | Purpose |
|---|---|
| [`GUIDELINES.md`](./GUIDELINES.md) | **Single source of truth.** Standalone, zero-dependency base persona template with clean `<!-- Core Agent Guidelines -->` update markers. |
| [`ADDONS.md`](./ADDONS.md) | Optional routing & precedence snippets for users with installed skills/tools (`ponytail`, `caveman`, Matt Pocock skills, Context7 MCP, RTK, Oh My Pi). |
| [`assets/`](./assets) | Vector poster (`poster.svg`) and workflow architecture diagram (`workflow.svg`). |
| [`LICENSE`](./LICENSE) | MIT License. |

---

## Recommended Companion Stack & Credits (Optional — Install First)

`GUIDELINES.md` works **standalone with zero external dependencies**. However, `WorkflowAgent-byLee` is designed as a lightweight orchestrator that correlates cleanly with—and builds upon—the work of the following open-source creators.

If you want the full workflow, **install whichever companions fit your stack first** (from their official repositories below) before running the Agent Setup Prompt, so your agent automatically detects and wires them without dead routing rules:

| Companion & Creator | How It Correlates with `WorkflowAgent-byLee` | Official Repo (Install First) |
|---|---|---|
| **Andrej Karpathy Skills** — *Multica / Forrest Chang* (distilled from *Andrej Karpathy*) | Forms the core of **Section 4 (Disciplined Execution)**: *Think Before Coding*, *Surgical Changes*, and *Goal-Driven Execution*. Already embedded in `GUIDELINES.md` (no separate install needed). | [`multica-ai/andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills) |
| **Matt Pocock's Agent Skills** — *Matt Pocock* | Powers **Section 3 (Research & Brainstorming Protocol)**: round-based decision-tree interviews (`grilling`), fresh-context primary-source subagents (`research`), and multi-session scope/fog-of-war mapping (`wayfinder`). | [`mattpocock/skills`](https://github.com/mattpocock/skills) |
| **Ponytail** — *Dietrich Gebert* | Shapes the minimalism reuse ladder and skipped/risk footer in **Section 4**. Installing adds on-demand `lite`/`full`/`ultra` coding modes plus `ponytail-review` and `ponytail-audit`. | [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail) |
| **Caveman** — *Julius Brussee* | Inspires **Section 2 (Output Economy)** (answer-first, zero ceremony, verbatim payloads). Installing unlocks on-demand ultra-compression (`/caveman`, `/ultracave`) and `caveman-commit` / `caveman-review` without forcing broken grammar by default. | [`JuliusBrussee/caveman`](https://github.com/JuliusBrussee/caveman) |
| **Context7 MCP** — *Upstash* | Reinforces **Section 1 (Zero Fabrication)** and **Section 3 (Primary Sources)** by supplying live, version-specific library and API documentation directly into context. | [`upstash/context7`](https://github.com/upstash/context7) |
| **RTK (Rust Token Killer)** — *RTK AI* | Complements **Section 2 (Output Economy)** on the input side by condensing noisy shell command output before it enters your agent's context window. | [`rtk-ai/rtk`](https://github.com/rtk-ai/rtk) |

See [`ADDONS.md`](./ADDONS.md) for quick-install pointers and agent-specific integration rules.

---

## Quick Setup: Configure with Your Agent (Recommended)

Instead of running a fragile shell script that may overwrite existing configs, let your own coding agent inspect your environment and merge the template safely.

Copy and paste the prompt below into your agent:

```text
Configure my AI coding agent(s) using the persona template from https://github.com/LyKhan77/WorkflowAgent-byLee.

Follow this exact sequence and DO NOT edit any files until I explicitly approve:

1. Read `GUIDELINES.md` and `ADDONS.md` from the repository.
2. Inspect my environment (read-only):
   - Detect which AI coding agents are installed and locate their global/root instruction files (e.g., `~/.gemini/GEMINI.md`, `~/.codex/AGENTS.md`, `~/.claude/CLAUDE.md`, `~/.omp/agent/AGENTS.md`, `~/.copilot/copilot-instructions.md`, or `.cursor/rules/`).
   - Check which existing operational rules (e.g., RTK, Context7) or conflicting inline persona rules already exist.
   - Check which optional companions from `ADDONS.md` are actually installed (only wire routing rules for companions that exist locally; list missing recommended companions as optional suggestions with their official repo links—do NOT auto-install them).
3. Ask me in ONE concise round (with recommended defaults) to confirm:
   - `CONVERSATION_LANGUAGE` (e.g., English, Indonesian, or match user prompt) and `TECHNICAL_LANGUAGE` (default: Technical English).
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
2. Replace `{{CONVERSATION_LANGUAGE}}`, `{{TECHNICAL_LANGUAGE}}`, and `{{OPTIONAL_ADDONS}}` (or remove `{{OPTIONAL_ADDONS}}` if unused).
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
