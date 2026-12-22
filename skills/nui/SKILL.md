---
name: nui
description: >-
  Independent — use ANYTIME when designing UI (or before ndesign/nimplement on
  frontend features) to generate 3-5 structurally distinct, modern, non-generic
  UI variants the user can click through and choose from. Uses modern CSS/Web
  guidance, bans recognizable AI-slop defaults, enforces accessible real states,
  and folds in only the chosen design after owner approval.
---

# nui — Modern, Non-Generic Multi-Variant UI Explorer

Generate **3 structurally distinct UI options** (up to 5 max) that differ in **layout, information hierarchy, and primary interaction**—never three color swaps on the same card grid—so the owner can click through, pick a winner (or mix parts), and build cleanly.

## Workflow

1. **Check Modern Web Standards First (when tooling is available):**
   - If **`modern-web-guidance`** (`npx -y modern-web-guidance@latest search`) is available in your environment, check modern CSS/browser patterns first (`@container`, `:has()`, `:user-valid`, anchor positioning, View Transitions, scroll-driven animations, native `<dialog>`/`popover`) so layouts stay current instead of 2020 workarounds.
   - Respect the repo's existing component library, tokens, `COMPONENT-MAP.md`, and typography if integrating into an existing app.

2. **Establish a Brief-Specific Visual Plan (Kill AI Slop Before Coding):**
   Before generating HTML/UI, lock a crisp 4-part direction tailored to the domain:
   - **Palette (4–6 semantic tokens):** Grounded in the product's world—never default to generic purple/indigo SaaS schemes, `#F4F1EA` cream + `#D97757` terracotta, or `#0B0B0B` acid-green clichés unless requested.
   - **Typography & hierarchy:** Deliberate pairing (1–2 readable families), `<80ch` line lengths, real scale, plain sentence case. Ban tracked-out ALL-CAPS eyebrows above every heading, arbitrary `01 / 02 / 03` markers on non-sequential content, single italic headline-word accents, and `→` glued to every button.
   - **Layout & restraint:** Purpose-driven alignment and spacing scale. Ban uniform `rounded-2xl` cookie-cutter card grids, heavy stacked `rgba(0,0,0,.1)` shadows, generic hero stat-boxes, and decorative gradient washes. Spend boldness in **one** focal place.
   - **Real copy & states:** Use realistic domain content (never *lorem ipsum*) and represent **empty, loading, error, and keyboard-focus** states cleanly (`WCAG 2.1 AA`, `4.5:1` contrast, `prefers-reduced-motion`).

3. **Build Selectable Variants (Pick the Matching Surface):**
   - **Inside an existing web app (preferred):** Mount `VariantA`, `VariantB`, `VariantC` on the **real route** (keeping real header, sidebar, data shapes, auth) using a `?variant=A/B/C` URL query param + a fixed bottom switcher pill (`←`/`→` buttons + keyboard arrows, ignoring inputs; hidden in production builds). Put stub handlers on mutations—never mutate real prod data.
   - **Standalone UI concept / artifact selection:** Build a single self-contained interactive HTML artifact (in OS `$TMPDIR` or the host's interactive artifact viewer) containing the **3+ switchable variants** with a floating bottom selector bar and responsive desktop + mobile (~360px) previews.

4. **Pause for Owner Selection & Clean Up (`AGENTS.md §2`):**
   - Present the URL or artifact path with a 1-line contrast of what makes each variant structurally different (*"A: dense command split-pane; B: progressive master-detail; C: timeline stream"*).
   - Wait for the owner's selection (e.g., *"Use B, take header from A"*).
   - Once approved, promote **only** the winning direction into tested, scope-clean production components (`nimplement`), **remove** losing variants and the switcher bar completely from `main`, and log the design choice (`decisions.tsv` / `COMPONENT-MAP.md`).
