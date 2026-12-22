# skills — AI Engineering Protocol

Six lifecycle skills built around [The AI Engineering Protocol](templates/ai-engineering-protocol.md) and [`AGENTS.md`](templates/AGENTS.md), packaged so **one `skills/` folder** installs natively across Claude Code, OpenAI Codex CLI, Google Antigravity, Cursor, Gemini CLI, and `skills.sh`.

All six skills carry collision-free names (`ngrill-me`, `ndesign`, `get-ready`, `nimplement`, `ndebug`, `ndoubt`) so they do not clash with built-in commands or third-party packs, allowing short bare invocation (`/ngrill-me`, `/get-ready`, …) wherever the host supports it.

## Included Skills

| Skill | Purpose |
|---|---|
| `ngrill-me` | Align on ideas/PRDs first: 1 fresh subagent across repo components + web prior art by default (`local` flag skips web); 1 question at a time |
| `ndesign` | Sequential, concern-separated `docs/01-*.md` specs + `COMPONENT-MAP.md` + `Reuse vs. New Owner` gate (`web` flag optional) |
| `get-ready` | Cold-start resume from `START.md`, component map, `grep`/`tail` on `decisions.tsv`, doc-vs-code drift audit, two-way model-tier check, direct execution on approval |
| `nimplement` | Inline/real-time & mid-session implementation: repo-wide synonym reuse check, Context7 versioned API docs, `RED → GREEN` / batched live runs, honest gates, commit gate |
| `ndebug` | Root-cause debugging: tight red loop first, minimal repro, 3–5 falsifiable hypotheses, 2-strike premise check, real-surface reality check, verified cleanup |
| `ndoubt` | Fresh-context adversarial stress-test for design docs and branch diffs (`EXTRACT` without author bias, cross-component overlap check, strict stop before edits) |

## Install

### Claude Code
```bash
/plugin marketplace add ntirth005/skills
/plugin install skills@ntirth005
```
Because these names avoid collisions, Claude Code lets you run the short bare commands directly without a colon prefix: `/ngrill-me`, `/ndesign`, `/get-ready`, `/nimplement`, `/ndebug`, `/ndoubt` (full namespaced form `/skills:ngrill-me`, etc., is also available).

### OpenAI Codex CLI (v0.122+)
```bash
codex plugin marketplace add ntirth005/skills
codex plugin add skills@ntirth005
```
Invoke in Codex with `@ngrill-me`, `@ndesign`, `@get-ready`, `@nimplement`, `@ndebug`, `@ndoubt`.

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
