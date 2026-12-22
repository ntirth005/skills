---
name: ngrill-me
description: >-
  Use FIRST (before ndesign) to align with the owner before writing design docs
  or editing code. Proposes one fresh-context scout subagent (per AGENTS.md §7)
  for local repo facts and cross-component search, checks real-world GitHub
  repos/solutions by default (or skips web search with "local"), refines
  directions, and asks one decision at a time.
---

# ngrill-me — Understand, Check What Exists, Confirm

## Modes (trailing argument)
- `ngrill-me` *(default)*: Local repo research + real-world web/GitHub search.
- `ngrill-me local`: Local repo research only — **no web search**.

## Workflow

1. **Local repo facts (one fresh-context scout, via `AGENTS.md §7` Spawn Plan):**
   Propose **one** fresh-context scout through the `AGENTS.md §7` Spawn Plan gate
   (unless standing session approval applies, or run directly here if the owner
   prefers or spawning is unsupported) to read `START.md`, component map (if
   present), docs, and constraints, **grep** `decisions.tsv` by component or
   topic if tracked (never read the whole log), **and** search across all
   components and shared folders by domain synonyms and core data types—not
   just the active folder—to see if this job (or divergent versions of it)
   already exists. Recommend `standard`+ (`medium`–`high` effort) for
   cross-component duplicate searches, returning exact terms searched and
   matched paths (never just `"none found"`). Never ask the owner for facts you
   can look up in the repo.

2. **Real-world prior-art check (skip only when `local` is passed):**
   - Translate the request into plain outsider keywords and neighboring-field terms.
   - Search existing GitHub repos, libraries, similar names, and established systems.
   - Verify what candidates actually implement (not just README claims) and note
     what can be reused, wrapped, or learned from—plus any naming conflicts.

3. **Statement-first restate & idea refinement (no yes-machine):**
   Reply in plain short sentences covering:
   - **Who & Goal:** Who benefits, what problem is solved, and what **success** looks like.
   - **Local Reality:** Existing component owner(s), any overlap/divergent versions across components, wiring touched, and binding constraints.
   - **Prior Art** *(unless `local`)*: What already exists externally and the remaining gap.
   - **2–3 Distinct Directions:** Stress-tested via simplification/inversion/assumption
     checks (not shallow clones), including reusing an existing repo if one fits.
   - **Hidden Assumptions & Kill Risks:** What you're betting is true and what could break it.
   - **Not Doing (Out of Scope):** Explicit exclusions and why.

4. **Ask one question at a time (discussion mode, not a batch):**
   Ask **one** unsettled big owner decision per turn so each answer can reshape
   what comes next (save batched questions for post-design/implementation steps):
   - Question first
   - A clear, concise explanation with enough context (never a bare one-liner)
   - Concrete options with one recommended pick
   - Real use-case trade-off for each option ("what changes in practice")

5. **Hard gate — stop and wait:**
   Do not accept vague delegation (*"whatever you think"*) on open owner choices,
   and do not write design docs or edit code until the owner explicitly confirms.
