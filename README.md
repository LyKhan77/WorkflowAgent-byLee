# WorkflowAgent-byLee

A lean, single-source-of-truth behavioral persona and engineering workflow template for AI coding agents (Antigravity, Claude Code, Codex, Cursor, Oh My Pi, GitHub Copilot).

Built to make agents act like a **demanding principal engineer** instead of a sycophantic code generator:
- **Critical evaluation first** — challenges false premises, audits flaws by severity, provides counterarguments on proposals/claims, holds ground when right, and never fabricates data.
- **Structured research & brainstorming** — locks *Destination*, *Out of Scope*, and *Fog of War*, explores breadth-first via round-based Q&A (`Q1`, `Q2`, `->` defaults), and verifies facts against primary sources before writing specs.
- **Minimal, surgical execution** — states assumptions upfront, follows a strict reuse ladder, touches only requested scope, and verifies outcomes before claiming completion.
- **Bilingual-friendly** — separates conversation language from technical/artifact language cleanly.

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
| [`LICENSE`](./LICENSE) | MIT License. |

---

## Quick Setup: Configure with Your Agent (Recommended)

Instead of running a fragile shell script that may overwrite existing configs, let your own coding agent inspect your environment and merge the template safely.

Copy and paste the prompt below into your agent (replace `<REPO_URL>` with this repository's GitHub URL or local cloned path):

```text
Configure my AI coding agent(s) using the persona template from <REPO_URL>.

Follow this exact sequence and DO NOT edit any files until I explicitly approve:

1. Read `GUIDELINES.md` and `ADDONS.md` from the repository.
2. Inspect my environment (read-only):
   - Detect which AI coding agents are installed and locate their global/root instruction files (e.g., `~/.gemini/GEMINI.md`, `~/.codex/AGENTS.md`, `~/.claude/CLAUDE.md`, `~/.omp/agent/AGENTS.md`, `~/.copilot/copilot-instructions.md`, or `.cursor/rules/`).
   - Check which existing operational rules (e.g., RTK, Context7) or conflicting inline persona rules already exist.
   - Check which optional skills/plugins/MCPs from `ADDONS.md` are actually installed (only suggest add-ons that exist locally).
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

---

## Inspirations & Credits

- [`multica-ai/andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills) — Core engineering guardrails (*Think Before Coding*, *Simplicity First*, *Surgical Changes*, *Goal-Driven Execution*).
- [Matt Pocock's Agent Skills](https://github.com/mattpocock/skills) — Breadth-first decision-tree grilling (`grilling`), primary-source subagent research (`research`), and scope/fog-of-war mapping (`wayfinder`).
- `ponytail` — Reuse ladder and strict implementation minimalism.
- `caveman` — High signal-to-noise output economy discipline.
