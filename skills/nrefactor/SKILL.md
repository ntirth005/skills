---
name: nrefactor
description: >-
  To be updated by the owner. Draft placeholder for cross-component refactoring
  and merging duplicate versions across components. Yet to be updated — do not
  treat as ready.
---

# nrefactor — Draft (Yet to be updated.)

> **Yet to be updated.** This skill is saved on the `future-skills` branch so context from the original session is not lost. Do **not** run this as a finished workflow until the owner reviews, edits, and merges it to `main`.

## Intended Role
- **Independent skill** (to be tested later by the owner).
- Main job: change structure without changing behavior, and consolidate duplicate or different versions across components when `COMPONENT-MAP.md` or a repo-wide search surfaces them.

## Main Workflow & Rules
**Yet to be updated.**

## Notes Saved From Prior Research (Not Final Rules)
Before the owner finishes this skill, here is the common sequence seen in the three cloned reference repos (`mattpocock/skills`, `pstack`, `addyosmani/agent-skills`) paired with `AGENTS.md §1.3, §2, §4.5`:
1. **Check why the code looks like that first (Chesterton's Fence):** `git blame` + callers before deleting or moving anything.
2. **Pin current behavior before moving structure:** characterization test, snapshot, or equivalence harness (lint and types are not a pin).
3. **Subtract before adding:** remove dead wrappers and zombie code first.
4. **`Build beside → switch → prove → remove`:** migrate callers and delete the old path in one wave; do not leave parallel versions behind.
5. **Prove unchanged behavior & lower reader load:** diff old vs. new outputs on real inputs; revert if the change does not reduce complexity/concepts a reader holds.
6. **Owner boundaries & continuity:** moving jobs between components or splitting/merging modules stays an owner call (`AGENTS.md §2`); update `COMPONENT-MAP.md` and append one row to `decisions.tsv` after approval.

## Owner Decisions Still Open
- **Yet to be updated.** Exact scope, triggers, comment-cleanup rules, DB/API expand-and-contract steps, and whether to add a `web` flag or split out deep-module HTML reports.
