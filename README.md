# n — AI Engineering Skills & Protocol

Six lifecycle skills built around [The AI Engineering Protocol](templates/ai-engineering-protocol.md) and [`AGENTS.md`](templates/AGENTS.md), packaged so **one `skills/` folder** installs natively across Claude Code, OpenAI Codex CLI, Google Antigravity, Cursor, Gemini CLI, and `skills.sh`.

When installed as plugin **`n`**, skills namespace cleanly under `n` (for example `/n:grill-me`, `/n:design`, `/n:get-ready`, `/n:implement`, `/n:debug`, `/n:doubt` in Claude Code and Antigravity).

## Included Skills

| Skill | Purpose |
|---|---|
| `grill-me` | Align on ideas/PRDs first: 1 fresh subagent across repo components + web prior art by default (`local` flag skips web); 1 question at a time |
| `design` | Sequential, concern-separated `docs/01-*.md` specs + `COMPONENT-MAP.md` + `Reuse vs. New Owner` gate (`web` flag optional) |
| `get-ready` | Cold-start resume from `START.md`, component map, `grep`/`tail` on `decisions.tsv`, doc-vs-code drift audit, two-way model-tier check, direct execution on approval |
| `implement` | Inline/real-time & mid-session implementation: repo-wide synonym reuse check, Context7 versioned API docs, `RED → GREEN` / batched live runs, honest gates, commit gate |
| `debug` | Root-cause debugging: tight red loop first, minimal repro, 3–5 falsifiable hypotheses, 2-strike premise check, real-surface reality check, verified cleanup |
| `doubt` | Fresh-context adversarial stress-test for design docs and branch diffs (`EXTRACT` without author bias, cross-component overlap check, strict stop before edits) |

## Install

### Claude Code
```bash
/plugin marketplace add ntirth005/skills
/plugin install n@ntirth005
```
*(Invoked as `/n:grill-me`, `/n:design`, `/n:get-ready`, `/n:implement`, `/n:debug`, `/n:doubt`.)*

### OpenAI Codex CLI (v0.122+)
```bash
codex plugin marketplace add ntirth005/skills
codex plugin add n@ntirth005
```

### Google Antigravity (`agy`)
```bash
agy plugin install https://github.com/ntirth005/skills.git
```

### Gemini CLI
```bash
gemini skills install https://github.com/ntirth005/skills.git --path skills
```

### Universal Installer (`skills.sh` — Cursor, OpenCode, Copilot, Windsurf, Cline, etc.)
```bash
npx skills add ntirth005/skills
```
*(Standalone `npx skills add` / `gemini skills install` installs skill folders without plugin prefixing.)*

## Inheriting `AGENTS.md` Across Repositories

Copy [`templates/AGENTS.md`](templates/AGENTS.md), [`templates/START.md`](templates/START.md), [`templates/COMPONENT-MAP.md`](templates/COMPONENT-MAP.md), and [`templates/decisions.tsv`](templates/decisions.tsv) into a target repo, and fill in `## Project` at the top of `AGENTS.md`:

- **Antigravity / Codex / Cursor / OpenCode** read `AGENTS.md` at the repo root automatically.
- **Claude Code:** symlink `ln -s AGENTS.md CLAUDE.md` (or import `@AGENTS.md` from `CLAUDE.md`).
