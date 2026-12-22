---
name: ndoubt
description: >-
  Use AFTER ndesign (in a fresh context, before coding) to stress-test
  incomplete design docs, OR AFTER nimplement/ndebug (before shipping) to audit
  branch diffs. Probes claims against the real codebase and component map, flags
  cross-component duplicates and protocol breaches, and stops before any edit
  until the owner confirms.
---

# ndoubt — Fresh-Context Adversarial Audit

Strict read-only diagnosis. **Never edit design docs, ADRs, or code—and never proceed into implementation—without asking the owner first.**

## Core Rule: Strip Author Reasoning (`EXTRACT`, don't validate)
- Run in a **new chat** (recommended for fresh context) or propose **one** fresh-context reviewer subagent via the `AGENTS.md §7` Spawn Plan gate (unless standing session approval applies). Label honestly whether it is a **fresh-context review** (same model family, stripped reasoning) or a **cross-model review** (different model family when available)—never call same-model review independent `maker ≠ checker`.
- Pass **ONLY** the raw **Artifact** (design docs or diff), the **Contract / Requirements + `AGENTS.md` + component map**, and relevant **existing repo files**.
- **Never pass the author's reasoning** (*"we chose X because Y"*). Frame the prompt hostilely: *"Assume this has hidden holes, contradictions, or duplicates. Find concrete failures; do not validate or praise."*

## Mode 1: Design Docs Stress-Test (Pre-Implementation)
Run sequentially across all `docs/*.md`, `ADRs`, and `START.md`:

1. **Completeness & Unhandled Paths:** Check missing failure states (crash mid-step, partial failure, restart recovery, offline/empty/timeout), missing rollback/migration paths (`Build beside → switch → prove → remove`), and undefined contracts/data shapes.
2. **Cross-Doc Consistency:** Flag contradictions between `01-*`, `02-*`, ADRs, and `START.md` (conflicting state owners, mismatched field names, wrong stage dependencies, stale ADRs not marked `Superseded`).
3. **Repo Reality & Cross-Component Duplicate Check:** Read the component map, `grep` `decisions.tsv` on demand for prior reverts/decisions in the touched components (never read the whole log), and probe **actual sibling components in the repo** (`grep` domain synonyms). Flag if the design assumes non-existent symbols, clashes with another component's state authority, revives an abandoned path without explaining why, or **re-invents something another component already handles**.
4. **Protocol & Gate Audit (`AGENTS.md §3–7`):** Flag hardcoded word-lists/meaning rules, weak/non-tighten-only auth, user text/secrets logged outside trace, faked OS/kernel rules in app code, hardcoded model/agent names or live `[x]` checkboxes inside the milestones doc, missing `starts after` / `stops before` boundaries, unmarked high-risk steps missing complexity/risk signals, or vague/soft verification gates (`Built` without `Proven Live`).

## Mode 2: Branch / Code Review (2 Separate Axes, Never Merged)
Pin diff against base (`git diff --merge-base <base>`) + untracked files, then audit on two strictly separate axes (passing one never masks failing the other):

- **Axis A — Spec & Reality Match:** Missing spec requirements, unapproved scope creep, contract mismatches, and claims lacking real execution proof (`Prove It Works` — reject `"compiles"` or mock-only passes for boundary/security claims).
- **Axis B — Architecture, Reuse & Smells:** Duplicate logic/bespoke helpers repeating another component's canonical owner, split state authority, scattered edits (`Shotgun Surgery`), speculative abstractions (`Speculative Generality`), lowered thresholds/silenced checks, or leaked secrets/user words. Skip checks already enforced by lint/typecheck.

## Reconcile, Hard Gate & Stop (`max 3 cycles`)
Re-read the actual doc/code before trusting any finding, then classify each item:
1. **`Ambiguous Contract`** — requirement/doc needs clarification first.
2. **`Blocking Hole`** — real gap, contradiction, duplicate component, or unsafe flaw to resolve before proceeding.
3. **`Accepted Trade-off`** — real risk worth keeping; propose recording the reason in design doc/ADR.
4. **`False Alarm`** — cite exact repo/doc proof and drop (no bloat).

- **Hard gate — always ask before editing or proceeding:** Report the findings and concrete proposed fixes, then **STOP**. Ask the owner:
  1. Which findings to fix vs. accept (and get explicit approval before editing any file),
  2. Whether to run a cross-model second opinion (passing stripped `Artifact + Contract` to another model/CLI — never run external CLIs without permission), and
  3. Even when zero blocking findings remain, ask explicitly before moving forward into implementation/coding.
- **Bounded loop (`max 3 cycles`):** Only run Cycle 2 or 3 **after** owner-approved edits land. If Cycle 3 still surfaces structural holes, stop patching and recommend re-opening alignment (`ngrill-me`).
