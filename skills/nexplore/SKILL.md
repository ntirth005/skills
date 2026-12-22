---
name: nexplore
description: >-
  Independent — use ANYTIME (or optionally before ngrill-me/ndesign on
  unfamiliar repos) for read-only codebase walkthroughs and git-history
  archaeology ("how does X work?", "why was Y built this way?", "where should Z
  live?"). Surfaces cross-component overlap and can seed COMPONENT-MAP.md and
  GLOSSARY.md on owner approval without editing product code.
---

# nexplore — Read-Only Codebase & History Explorer

Strict read-only exploration by default. Never edit product code or jump into designing/implementing here.

## Workflow

1. **Ground first (keep it scoped):**
   - Read `START.md`, `COMPONENT-MAP.md` (if present), and `GLOSSARY.md` (if present).
   - If `decisions.tsv` exists, query only via `grep` by component/topic or `tail -n 20`—never read the entire log.
   - If exploring across a very large multi-component tree, follow `AGENTS.md §7` (Spawn Plan gate; recommend `standard`+ with `medium`–`high` effort for cross-component overlap scans, returning exact search terms and matched paths—not just `"none found"`).

2. **Separate "How it works" from "Why it exists":**
   - **How (runtime & ownership):** Trace real entry points, state authority, cross-component callers, and layering from live code—not stale docs.
   - **Why (git history & ADRs):** Answer motivation questions strictly from `git log` / `git blame`, commit bodies, PR discussions, `docs/adr/`, and `decisions.tsv`—never invent reasoning from reading current code alone. Explicitly separate **Observed in record** vs. **Inferred** vs. **Unknown**.

3. **Catch cross-component overlap early:**
   - Search **repo-wide** across sibling components and shared folders using 3–5 domain synonyms and core data types (`AGENTS.md §1.3`). Flag duplicate implementations, competing state authorities, or overloaded terms (`Order` vs `Request`).

4. **Report concisely (ask before updating maps):**
   Reply in plain short prose covering:
   - **Mental Model / Flow:** How the subsystem runs and who owns state/work.
   - **Where Things Live:** Exact file paths and public entry points.
   - **Why / Decisions Found:** Cited commits, ADRs, or `decisions.tsv` rows (plus explicit unknowns).
   - **Overlap & Gotchas:** Cross-component duplicates, hidden wiring, or brittle assumptions.
   - **Map / Glossary gate:** If `COMPONENT-MAP.md` or `GLOSSARY.md` is missing or stale, ask once before writing or updating them (*"Want me to write/update `COMPONENT-MAP.md` and `GLOSSARY.md` with these findings?"*).
