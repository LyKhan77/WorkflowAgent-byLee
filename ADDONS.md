# Optional Add-Ons & Ecosystem Routing

Use these modules **only** when the corresponding skills, plugins, or MCP servers are actually installed in the target environment. Never inject dead routing instructions for tools the user does not have, and **never auto-install** external binaries, plugins, or MCP servers during persona setup.

---

## 0. Recommended Companion Stack (Optional — Install First)

If you want the full workflow referenced below, install only the companions you need from their official repositories before running the setup prompt:

- **Matt Pocock's Agent Skills** (*Matt Pocock*) — `grilling`, `research`, `grill-with-docs`, `wayfinder`
  - Repo: https://github.com/mattpocock/skills
  - Role: Breadth-first decision-tree Q&A (`grilling`), fresh-context primary-source subagent research (`research`), and multi-session scope mapping (`wayfinder`). Owns **Discovery** so it never overlaps with Superpowers `brainstorming`.
- **OpenSpec** (*Fission AI*) — `@fission-ai/openspec` (`openspec/specs/` & `openspec/changes/`)
  - Repo: https://github.com/Fission-AI/OpenSpec
  - Role: Persistent living-spec change ledger (`propose` -> delta `specs/` -> `apply` -> `validate` & `archive`) for **Large** work in projects that adopt `openspec/`. Replaces point-in-time `docs/superpowers/specs/` when present.
- **Superpowers** (*Jesse Vincent / Prime Radiant*) — `systematic-debugging`, `writing-plans`, `using-git-worktrees`, `executing-plans`, `subagent-driven-development`, `test-driven-development`, `verification-before-completion`, `requesting-code-review`, `finishing-a-development-branch`
  - Repo: https://github.com/obra/superpowers
  - Role: Adaptive **Execution Engine** for **Medium/Large** work (root-cause debugging, tactical TDD plans, branch/worktree isolation, compaction-proof execution, hard verification, and diff review). Skipped on **Light** changes to avoid ceremony bloat.
- **Ponytail** (*Dietrich Gebert*) — `ponytail`, `ponytail-review`, `ponytail-audit`
  - Repo: https://github.com/DietrichGebert/ponytail
  - Role: Full `lite`/`full`/`ultra` minimalism modes and diff bloat reviews across all scales.
- **Caveman** (*Julius Brussee*) — `caveman`, `caveman-commit`, `caveman-review`
  - Repo: https://github.com/JuliusBrussee/caveman
  - Role: On-demand ultra-terse output compression (`/caveman`, `/ultracave`) when maximum token savings are explicitly requested.
- **Context7 MCP** (*Upstash*) — `@upstash/context7-mcp` / `npx ctx7 setup`
  - Repo: https://github.com/upstash/context7
  - Role: Live, version-accurate library/framework docs to eliminate stale API hallucinations.
- **RTK (Rust Token Killer)** (*RTK AI*) — CLI output condenser (`rtk`)
  - Repo: https://github.com/rtk-ai/rtk
  - Role: Compresses noisy terminal output (git, test runners, build logs) before it enters the agent's context window.

> **Base Engineering Credit:** The core coding discipline embedded directly in `GUIDELINES.md` (*Think Before Coding*, *Surgical Changes*, *Goal-Driven Verification*) is adapted from [`multica-ai/andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills) (*Multica / Forrest Chang*, distilled from *Andrej Karpathy*'s LLM coding observations).

---

## 1. Anti-Redundancy Ownership Rules

When combining multiple ecosystems, enforce **one owner per phase** so skills never collide:
1. **Discovery Q&A:** Use `grilling` (Matt Pocock) — do **not** run Superpowers `brainstorming` alongside it.
2. **Living Spec vs Tactical Plan:** Use `OpenSpec` **only** when the repository already contains `openspec/` (or the user explicitly asks for it). When OpenSpec is active, it owns the spec (`proposal.md` + delta `specs/` + `archive`) instead of `docs/superpowers/specs/`. Avoid duplicate task checklists: either let Superpowers `writing-plans` point `Spec:` at `openspec/changes/<name>/` for detailed TDD steps, or use `OpenSpec apply` directly and skip `writing-plans`.
3. **Scale Gate:** Bypass OpenSpec, `writing-plans`, and `using-git-worktrees` completely on **Light** (1–2 file) tasks.

---

## 2. Skill & Tool Routing Block

Append inside `<!-- Core Agent Guidelines -->` (directly before `<!-- End Core Agent Guidelines -->`), keeping **only** the rows that exist in the user's environment:

```markdown

## 5. Skill & Tool Routing
These root guidelines supersede `using-superpowers` auto-invocation defaults: skip `brainstorming` in favor of `grilling`, and skip formal skill ceremonies on **Light** tasks. Load installed skills on-demand matched to task scale (single owner per phase—never stack overlapping workflows):
- **Discovery & Alignment (Section 3):** `grilling` / `grill-with-docs` (Q&A rounds), `research` (primary-source subagent), `wayfinder` (multi-session fog) — skip overlapping `brainstorming`
- **Large Living Spec (Artifact Owner):** `openspec` (`propose` -> `validate` & `archive`) **only** when the repo uses `openspec/` or the user requests it; replaces `docs/superpowers/specs/` (avoid duplicate task lists with `writing-plans`)
- **Adaptive Execution Engine (Medium / Large):**
  - *Root-cause debugging:* `systematic-debugging` (prove cause before patching)
  - *Planning & isolation:* `writing-plans` (default when no OpenSpec, or TDD breakdown pointing at OpenSpec) -> `using-git-worktrees` -> `executing-plans` or `subagent-driven-development` (parallel only for independent tasks)
  - *Testing & proof:* `test-driven-development` (non-trivial logic), `verification-before-completion` (hard evidence)
  - *Review & close:* `requesting-code-review` / `ponytail-review` -> `finishing-a-development-branch`
- **Minimalism & Code Craft (All Scales):** `ponytail` (`full` default; `ultra` when challenging scope)
- **Output & Context Economy:** `caveman` (explicit `/caveman` or `/caveman ultra` only), RTK rules (shell condensation)
- **Live Library / API Docs:** Context7 MCP (`resolve-library-id` -> `query-docs`)
```

---

## 3. Agent-Specific Precedence & Integration Notes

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
description: Core Agent Guidelines — strict technical critique, breadth-first research, and adaptive surgical execution
alwaysApply: true
---
```

### Claude Code (`~/.claude/CLAUDE.md` or `./CLAUDE.md`)
- Append `<!-- Core Agent Guidelines -->` without removing existing project/global operational rules.

### GitHub Copilot (`~/.copilot/copilot-instructions.md` or `.github/copilot-instructions.md`)
- Omit skill-invocation rows in Section 5 if your Copilot setup does not load `SKILL.md` files; the standalone rules in `GUIDELINES.md` already cover scale triage, minimalism, output economy, and structured research inline.

---

## 4. Reference Configuration Example (Adaptive Bilingual + Full Ecosystem)

Example setup for a developer using Antigravity, Codex, Oh My Pi, and Copilot:
- **Conversation language:** Adaptive to user's prompt language (or pinned to a preferred language such as `Indonesian` on personal machines)
- **Technical & artifact language:** `Technical English`
- **Enabled add-ons:** `grilling`, `research`, `grill-with-docs`, `wayfinder`, `openspec` (per-repo when `openspec/` exists), `superpowers` execution engine (`systematic-debugging`, `writing-plans`, `using-git-worktrees`, `executing-plans`, `subagent-driven-development`, `test-driven-development`, `verification-before-completion`, `requesting-code-review`, `finishing-a-development-branch`), `ponytail`, `caveman`, `Context7 MCP`, `RTK`, plus the Oh My Pi precedence note.
