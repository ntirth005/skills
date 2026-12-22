---
name: nharden
description: >-
  Independent — use ANYTIME (or after building a milestone, before release) to
  test the real runtime surface and harden security, observability, and
  performance against AGENTS.md §3-7. Builds repeatable real-caller verification
  harnesses, audits trust boundaries, secrets, PII-free logs, event-code
  catalogues, and A/B benchmarks—stopping and asking before modifying files.
---

# nharden — Real-Surface Testing, Security, Observability & Perf Hardening

Audits and builds verification evidence. **Never lower gates, test against live production/user data (`AGENTS.md §7`), or edit product files without owner approval.**

## Workflow (Pick Only the Lenses Needed for This Target)

1. **Real-Surface Verification Harness (`AGENTS.md §3, §4.6`):**
   - Identify the target's real surface (`CLI`, `API`, `Web UI/Browser`, `daemon/device gateway`) and build or run a repeatable **`Launch → Doctor → Drive → Evidence → Cleanup`** harness—not unit mocks alone.
   - Prove boundaries from the **real caller**, including **crash/restart recovery** and cleanup without deleting proof artifacts. Keep all verification assertions strict (`Never pass a gate by lowering it`).
   - For web UIs, check live browser console errors, failed network requests, responsive viewports, and keyboard/focus behavior.

2. **Security & Trust-Boundary Audit (`AGENTS.md §5`):**
   - Map untrusted inputs (HTTP/forms, webhooks, files, queues, **LLM outputs**, CLI/env/derived paths). Run quick **STRIDE** checks plus abuse cases as tests.
   - Verify: **tighten-only** security bars (lowering requires human path + floor + expiry); **fail-closed** authN/authZ on every resource; parameterized DB/shell queries; SSRF private-IP/redirect/DNS checks; derived-path deletes resolved under an allowlisted root + ownership check; **staged-diff secret scan**; and lockfile/install-script supply-chain checks before releases.
   - **Privileged / kernel code:** Flag any requirement needing `cgroups`, `namespaces`, `signals`, `firewall`, or `sysfs` explicitly (`AGENTS.md §4–5`)—never fake security in app code.

3. **Observability & Log Privacy Audit (`AGENTS.md §6`):**
   - Verify logs carry **IDs, paths, event codes, and lengths** + `correlationId` / `entryPoint`, with **zero secrets, user words, document text, or model output** in general logs.
   - Verify raw prompts/replies live in a **separate trace** (`§6.3`), telemetry uses a **fixed event-code catalogue + matching test** (`§6.4`), metric labels stay bounded cardinality, and alerts fire only past thresholds (`§6.6`).

4. **Honest Performance & Benchmark Vetting (`AGENTS.md §3, §7`):**
   - Only run extra benchmarks when perf/latency is in scope (`§7`). Profile first to name the true limiter (*"why not double?"*), verify production-equivalent tuning and error counts, run **`>=5` alternating A/B trials** (report median & range + end-to-end impact), and mark unmeasured numbers **`Unmeasured`**. *"Neutral is a revert."*

5. **Report, Gate & Owner Handoff (`AGENTS.md §5.4, §9`):**
   - Separate **`Proven Live`** vs. **`Built / Static Only`** vs. **`Blocking Gaps`** with exact file lines and commands run.
   - Propose concrete fixes (and clean `chmod 0600` runbooks/scripts for owner-only secret, `sudo`, or hardware steps), then **stop and ask** before editing files, adding dependencies, or changing configs (`append 1 row to decisions.tsv` once approved fixes land).
