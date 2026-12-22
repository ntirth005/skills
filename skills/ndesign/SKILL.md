---
name: ndesign
description: >-
  Use AFTER ngrill-me and BEFORE ndoubt or nimplement to create sequential,
  concern-separated design docs (docs/01-*.md, 02-*.md, ...), one durable
  milestones/steps execution doc (for multi-step work), and COMPONENT-MAP.md.
  Enforces one state authority, deep modules/seams, generalization, security/OS
  boundaries, task complexity/risk signals (no model names), and verifiable
  stage boundaries before any code is written.
---

# ndesign — Staged, Concern-Separated Design

## Modes (trailing argument)
- `ndesign` *(default)*: Use confirmed alignment (`ngrill-me`) + local repo truth. No web search.
- `ndesign web`: Also search external repos and established systems first (only if `ngrill-me` was skipped).

## File Layout & Naming (No Fixed Doc Count)
- **Match existing layout first:** If the repo already has design docs, follow its folder and numbering.
- **Otherwise use `docs/` with `01-`, `02-`, ... sequence:** Ask the owner before creating `docs/`. Create only as many numbered docs as the project needs (2–3 for small tools, 7–8+ for complex systems).
- **Split by concern, never by stage notes:** Durable topics (architecture, contracts, security, etc.) get clean separate docs; live progress (`done / next / blockers`) is overwritten in place in `START.md` (`<80 lines`), and chronological history (`ts\tcomponent\tphase\twhat\twhy\tevidence\tresult`) goes only to a grep-on-demand `decisions.tsv`—never into design docs or `AGENTS.md`.
- **One durable Milestones & Steps doc (for multi-step work):** Keep all milestones, ordered steps, step boundaries, and links to the other concern docs in **one** numbered doc (e.g., `docs/0X-milestones.md`, matching repo numbering; skip only for tiny single-step tools). Never put live `[x]` checkboxes here (`START.md` stays the single live authority) and never hardcode model or agent names.
- **Lazy ADRs (`docs/adr/0001-*.md`):** Create only for hard-to-reverse, non-obvious trade-offs (*context, choice, rejected options, why*). Mark changed ADRs `Superseded by ADR-XXXX` instead of deleting history.
- **Index docs & component ownership:** Link every created doc from `START.md` (or `01-...`), and keep a short **component map** (`docs/COMPONENT-MAP.md` or a table in `START.md`: `Component / Path | Owns (Work & State) | Entry Point`) linked from `AGENTS.md`. Never put implementation details in it—just who owns what.

## Workflow

1. **Check cross-component ownership & wiring first:**
   Read the component map (or inspect top-level components/shared folders), active branches, contracts, and `START.md`, grep `decisions.tsv` by component/topic if tracked (never read the full log), and call out anything wrong in the PRD. Search **across all components** by 3–5 domain synonyms and data types before proposing any new module or helper, and write a short **Reuse vs. New Owner** check (`Checked [terms] → reuse/extend [path]` or `new owner [component]`). If divergent versions already exist across components, flag them for consolidation (`Build beside → switch → prove → remove`) instead of adding another version.

2. **Check external domain concerns (only when needed):**
   For multi-component, backend, frontend, or unfamiliar systems, read `references/concerns-by-repo.md` and keep **only** the concern groups that match this repo's stack (skip everything else).

3. **Core Architecture Rules (always enforced inline):**
   - **One state authority & data shapes first:** One source of truth per kind of state (everything else is a cache that rebuilds from it); define core types/state shapes before logic.
   - **Deep modules & clean seams:** Small interfaces hiding complexity, fewest/highest verification seams, and explicit **Build beside → switch → prove → remove** migration paths.
   - **Generalize & no hardcoded meaning:** Never lock to one device, model, or vendor; never use word lists or fixed handlers to decide message meaning (let the model judge, except safety floors and explicit owner commands).
   - **Kernel/OS & security boundaries:** List any required system/kernel-level steps explicitly (never fake them in app code); enforce tighten-only security, fail-closed auth/rights, zero secrets or user text in logs, and a fixed event-code catalogue.
   - **Complexity & risk signals (never model/agent names):** Tag each step with plain task facts (`bounded wiring`, `cross-component contract`, `concurrency`, `crash recovery`, `security`, `protocol`, `kernel`)—never write which model or agent to use—so any executing agent (even a smaller one) spots high-risk work and judges the right tier/effort itself.

4. **Write the durable Milestones & Steps doc (vertical order, `Out of Scope`):**
   Keep all milestones and ordered steps in **one** numbered doc (skip only for tiny single-step tools; keep live `[x]` status strictly in `START.md`). Order steps vertically so each milestone ends in a verifiable **built vs. proven-live** gate (including boundary crash/restart checks), with explicit **`Out of Scope`**, and no fragile code dumps or line numbers. For every step, state:
   - **Design refs:** exact concern doc/section pointers (`02-state.md#...`) so the next agent loads only what that step needs.
   - **Boundary:** `starts after <prior step>` and `stops before <next step>` (prevents spill-over into the next stage).
   - **Parallel safety:** `independent (disjoint files + frozen contract)` or `sequential (waits on <step>)`.
   - **Complexity & risk signals:** plain task-nature/risk tags only—never model or agent names.
   - **Done check:** exact behavior/test proving that step alone.

5. **Batch remaining choices once, then stop:**
   Batch any unsettled design choices once (question, short explanation, options + recommendation + real use-case trade-off). Write approved docs, update the doc index, component map, `START.md`, and append a 1-line row to `decisions.tsv` if tracked (never log to `AGENTS.md`), then stop before coding.
