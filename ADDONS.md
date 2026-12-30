# Optional Add-Ons & Ecosystem Routing

Use these modules **only** when the corresponding skills, plugins, or MCP servers are actually installed in the target environment. Never inject dead routing instructions for tools the user does not have, and **never auto-install** external binaries, plugins, or MCP servers during persona setup.

---

## 0. Recommended Companion Stack (Optional — Install First)

If you want the full workflow referenced below, install only the companions you need from their official repositories before running the setup prompt:

- **Matt Pocock's Agent Skills** (*Matt Pocock*) — `grilling`, `research`, `grill-with-docs`, `wayfinder`
  - Repo: https://github.com/mattpocock/skills
  - Role: Deep round-based design-tree Q&A, fresh-context primary-source subagent research, and multi-session planning.
- **Ponytail** (*Dietrich Gebert*) — `ponytail`, `ponytail-review`, `ponytail-audit`
  - Repo: https://github.com/DietrichGebert/ponytail
  - Role: Full `lite`/`full`/`ultra` lazy-senior-dev minimalism modes and diff bloat reviews.
- **Caveman** (*Julius Brussee*) — `caveman`, `caveman-commit`, `caveman-review`
  - Repo: https://github.com/JuliusBrussee/caveman
  - Role: On-demand ultra-terse output compression (`/caveman`, `/ultracave`) when maximum token savings are desired.
- **Context7 MCP** (*Upstash*) — `@upstash/context7-mcp` / `npx ctx7 setup`
  - Repo: https://github.com/upstash/context7
  - Role: Live, version-accurate library/framework docs to eliminate stale API hallucinations.
- **RTK (Rust Token Killer)** (*RTK AI*) — CLI output condenser (`rtk`)
  - Repo: https://github.com/rtk-ai/rtk
  - Role: Compresses noisy terminal output (git, test runners, build logs) before it enters the agent's context window.

> **Base Engineering Credit:** The core coding discipline embedded directly in `GUIDELINES.md` (*Think Before Coding*, *Surgical Changes*, *Goal-Driven Execution*) is adapted from [`multica-ai/andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills) (*Multica / Forrest Chang*, distilled from *Andrej Karpathy*'s LLM coding observations).

---

## 1. Skill & Tool Routing Block

Append inside `<!-- Core Agent Guidelines -->` (replacing `{{OPTIONAL_ADDONS}}`), keeping **only** the rows that exist in the user's environment:

```markdown

## 5. Skill & Tool Routing
Load installed skills on-demand rather than duplicating procedures inline:
- **Research / Fact-finding:** `research` (primary sources, fresh context)
- **Structured Q&A / Stress-Testing:** `grilling` / `grill-with-docs`
- **Multi-Session Ambiguous Planning:** `wayfinder`
- **Minimalist Coding / Review:** `ponytail` / `ponytail-review`
- **Ultra-Terse Chat Compression:** `caveman` (invoke only when explicitly requested via `/caveman` or `/caveman ultra`)
- **Library / Framework / API Docs:** Context7 MCP (`resolve-library-id` -> `query-docs`)
- **Condensed Shell Output:** RTK rules (preserved per agent)
```

---

## 2. Agent-Specific Precedence & Integration Notes

### Oh My Pi (`~/.omp/agent/AGENTS.md`) — `caveman-plugin` Override
If `~/.omp/caveman-plugin` is installed and forces always-on terse grammar, insert this note directly below `# Core Agent Guidelines`:

```markdown
> **Precedence Note (Oh My Pi):** These guidelines override default plugin voice rules (including `caveman-plugin`). Keep conversation clear and natural by default; activate terse caveman phrasing only when explicitly invoked via `/caveman`, `/ultracave`, or `/megacave`.
```

### Codex (`~/.codex/AGENTS.md`) — Preventing Rule Bloat
- Preserve `@~/.codex/RTK.md` and any `<!-- context7 -->` MCP block.
- If long inline copies of Ponytail or Caveman rules already exist in `AGENTS.md` **and** those skills are installed under `~/.codex/skills/`, replace the inline copies with `Core Agent Guidelines` + the routing block above to avoid duplicate tokens and conflicting tone rules.

### Antigravity (`~/.gemini/GEMINI.md`)
- Preserve existing `# Command output` (RTK) rules at the top of `~/.gemini/GEMINI.md` and append the `<!-- Core Agent Guidelines -->` block below.
- Keep total file size comfortably under Antigravity's 24 KB per-file rule cap.

### Cursor (`.cursor/rules/core-guidelines.mdc`)
Wrap the `<!-- Core Agent Guidelines -->` block with Cursor frontmatter:

```markdown
---
description: Core Agent Guidelines — strict technical critique, breadth-first research, and minimal surgical execution
alwaysApply: true
---
```

### Claude Code (`~/.claude/CLAUDE.md` or `./CLAUDE.md`)
- Append `<!-- Core Agent Guidelines -->` without removing existing project/global operational rules.

### GitHub Copilot (`~/.copilot/copilot-instructions.md` or `.github/copilot-instructions.md`)
- Omit skill-invocation rows in Section 5 if your Copilot setup does not load `SKILL.md` files; the standalone rules in `GUIDELINES.md` already cover minimalism, output economy, and structured research inline.

---

## 3. Reference Configuration Example (Indonesian + Full Ecosystem)

Example parameter values for a bilingual developer using Antigravity, Codex, Oh My Pi, and Copilot:
- `{{CONVERSATION_LANGUAGE}}`: `Indonesian`
- `{{TECHNICAL_LANGUAGE}}`: `Technical English`
- Enabled add-ons: `research`, `grilling`, `grill-with-docs`, `wayfinder`, `ponytail`, `caveman`, `Context7 MCP`, `RTK`, plus the Oh My Pi precedence note.
