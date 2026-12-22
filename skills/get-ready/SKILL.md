---
name: get-ready
description: >-
  Use FIRST in any NEW conversation/context (replaces starting with nimplement)
  to cold-start a repo: read START.md, component map, and grep/tail of
  decisions.tsv; audit doc-vs-code drift; preload the next stage; run a two-way
  model-tier check; ask before continuing; and execute directly on approval.
---

# get-ready — New-Context Resume, Drift Audit & Stage Execution

Strict read-only check until the owner explicitly approves continuing.

## Workflow

1. **Read the resume trail & live repo state (this workspace only):**
   - Read `AGENTS.md`, `START.md` (short in-place snapshot), the component map (if tracked), and active decision/handoff trails in this workspace. Query `decisions.tsv` **only via `tail -n 20` or targeted `grep`** by upcoming component/keywords—never load the entire log file or unrelated projects' chats.
   - Check live `git status`, active branch, and recent commits (`git log`). Treat resume notes as *"true when written"* and verify claims against real files on disk.
   - Report dirty/uncommitted changes clearly without modifying, stashing, or reverting them.

2. **Check doc-vs-code drift (did prior implementations update the docs?):**
   - Compare recently changed code (commits + uncommitted diffs) against `START.md`, design docs, and contracts.
   - If git history is shallow or branches diverged so order can't be verified, report **"can't tell"** instead of calling docs current.
   - List any exact mismatch (stale status, outdated contract, or code already built that docs mark pending).

3. **Preload the next stage & run a two-way model-tier check:**
   - Read the design docs, contracts, and ADRs for the **next pending stage**.
   - Check whether the design doc marks a required model tier **or** the stage touches critical work (`concurrency`, `crash recovery`, `security`, `protocols`, `kernel code`) vs. routine/mechanical work.
   - Compare against the currently active model (if visible; otherwise state the tier required):
     - **Critical / high-risk stage ahead:** Tell the owner why a **stronger model** is needed and ask whether to switch up or keep the current model before starting.
     - **Routine stage ahead while on a stronger model** (especially when a critical stage comes later): Tell the owner this stage is mechanical/low-risk and offer stepping down to a **standard model** until the critical stage arrives to save cost/quota.

4. **Report readiness, gate, and continue directly on approval:**
   Summarize concisely in plain words:
   - **Current State:** Branch, uncommitted state, and what is verified done vs. half-done.
   - **Doc Sync Check:** Current / Stale (exact mismatches) / Can't tell.
   - **Next Up (Preloaded):** Next stage/docs ready to run.
   - **Model Tier Check:** Keep current / Switch to stronger model / Optional step-down to standard model until Stage X.
   - **Gate:** Wait for explicit confirmation before acting (*"Ready at [Stage/Task]. Shall I continue from here?"* or *"Docs are behind on [X]. Update docs first, or continue directly?"*).
   - When the owner confirms *"yes, continue"*, proceed directly into executing the preloaded stage (using Context7 for exact library/framework APIs, honest verification without lowering gates, `Built` vs. `Proven Live` reporting, overwriting `START.md` in place + updating component map and appending 1 TSV row to `decisions.tsv`, never logging to `AGENTS.md`, and asking before committing or pushing)—never tell the owner to invoke `nimplement` separately.
