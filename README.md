# skills — AI Engineering Protocol

Nine engineering skills built around [The AI Engineering Protocol](templates/ai-engineering-protocol.md) and [`AGENTS.md`](templates/AGENTS.md), packaged so **one `skills/` folder** installs natively across Claude Code, OpenAI Codex CLI, Google Antigravity, Cursor, Gemini CLI, and `skills.sh`.

Skills carry collision-free names (`ngrill-me`, `ndesign`, `get-ready`, `nimplement`, `ndebug`, `ndoubt`, `nexplore`, `nharden`, `nui`) so bare commands work cleanly without clashes.

---

## Core Sequential Workflow

Run these in order for planned features or multi-stage work:

```text
ngrill-me ──▶ ndesign ──▶ ndoubt (fresh context) ──▶ get-ready (new chat) / nimplement (same chat)
                                                               │
                                                               ▼
                                                    ndoubt (branch diff review)
```

| Order | Skill | When to run |
|---|---|---|
| 1 | `ngrill-me` | **Before `ndesign`**: align on raw idea/PRD, propose a scout (`AGENTS.md §7`) for sibling repo components + web prior art (`local` flag skips web), ask one decision at a time |
| 2 | `ndesign` | **After `ngrill-me`, before `ndoubt`/`nimplement`**: write concern-separated `docs/01-*.md` specs, one durable milestones/steps doc (boundaries, design refs, risk signals—no model names), `COMPONENT-MAP.md`, and `Reuse vs. New Owner` gate (`web` flag optional) |
| 3 | `ndoubt` | **After `ndesign` (fresh context, before coding)** or **after `nimplement`/`ndebug` (before shipping)**: adversarial audit that stops before any edit |
| 4a | `get-ready` | **First in any new conversation/context**: cold-start from `START.md`, component map, `grep`/`tail` on `decisions.tsv`, doc-drift audit, active step + linked design refs, two-way model-tier check, execute on approval |
| 4b | `nimplement` | **After `ndesign`/`ndoubt` in an ongoing chat** (skip `get-ready` when already grounded): repo-wide synonym check, Context7 APIs, `RED → GREEN` / batched tests, commit gate |

---

## Independent On-Demand Skills

Use any of these standalone whenever the situation calls for it:

| Skill | Purpose | Optional ordering tip |
|---|---|---|
| `nexplore` | Read-only codebase walkthrough (`how`), git-history archaeology (`why`), and `COMPONENT-MAP.md` / `GLOSSARY.md` seeding | Useful before `ngrill-me`/`ndesign` on unfamiliar repos, or anytime |
| `ndebug` | Evidence-first root-cause debugging (tight red loop, minimal repro, 3–5 hypotheses, 2-strike premise check, real-surface check, cleanups) | Pauses feature work whenever something breaks; pair with `ndoubt` on risky fixes |
| `nharden` | Repeatable real-caller verification harness, STRIDE/secret/SSRF/supply-chain audit, PII-free event-code log check, and A/B benchmarks | Run after a milestone, before launch, or standalone anytime |
| `nui` | 3–5 structurally distinct, modern, non-AI-generic selectable UI variants (`?variant=` bar or interactive HTML artifact) | Useful before `ndesign`/`nimplement` on UI features, or standalone anytime |

---

## Install

### Claude Code
```bash
/plugin marketplace add ntirth005/skills
/plugin install skills@ntirth005
```
Because these names avoid collisions, Claude Code lets you run bare short commands directly without a colon prefix: `/ngrill-me`, `/ndesign`, `/get-ready`, `/nimplement`, `/ndebug`, `/ndoubt`, `/nexplore`, `/nharden`, `/nui` (`/skills:<skill>` also works).

### OpenAI Codex CLI (v0.122+)
```bash
codex plugin marketplace add ntirth005/skills
codex plugin add skills@ntirth005
```
Invoke in Codex with `@ngrill-me`, `@nexplore`, `@nharden`, `@nui`, etc.

### Google Antigravity (`agy`)
```bash
agy plugin install https://github.com/ntirth005/skills.git
```
*(Plugin installs namespace under `/skills:<skill>`; standalone `.agents/skills/` or `npx skills add` installs use `/ngrill-me`, `/get-ready`, etc. directly.)*

### Gemini CLI
```bash
gemini skills install https://github.com/ntirth005/skills.git --path skills
```

### Universal Installer (`skills.sh` — Cursor, OpenCode, Copilot, Windsurf, Cline, etc.)
```bash
npx skills add ntirth005/skills
```

## Inheriting `AGENTS.md` Across Repositories

Copy [`templates/AGENTS.md`](templates/AGENTS.md), [`templates/START.md`](templates/START.md), [`templates/COMPONENT-MAP.md`](templates/COMPONENT-MAP.md), and [`templates/decisions.tsv`](templates/decisions.tsv) into a target repo, and fill in `## Project` at the top of `AGENTS.md`:

- **Antigravity / Codex / Cursor / OpenCode** read `AGENTS.md` at the repo root automatically.
- **Claude Code:** symlink `ln -s AGENTS.md CLAUDE.md` (or import `@AGENTS.md` from `CLAUDE.md`).
