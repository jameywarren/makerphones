# CONTENT-TODO — known stale facts & pending assets

**Version 1.2 · June 11, 2026**

Facts known to be stale in the written chapters. Migration is faithful —
these are **not** fixed during migration; they're fixed in a deliberate
editorial pass, one commit per correction, so the change history is clean.

## Sourcing chapter

- [x] **Zalytron** removed from the supplier list *(fixed June 11, 2026)*.
- [x] **miniDSP EARS** — sourcing-components no longer carries its own
      measurement-gear recommendations; it points to Budget Measurement
      Setup (4.2), the single source of truth for measurement gear
      *(fixed June 11, 2026)*.
- [x] **miniDSP UMIK-1** — supply-constraint note + keep-an-alternative
      advice added to sourcing-components, folded into the pointer to
      4.2; the price now lives only in 4.2 *(fixed June 11, 2026)*.
- [x] **Dayton in sourcing-components** — verified against the Parts
      Express catalog: the generic "excellent selection of Dayton
      drivers" framing replaced with the one genuinely
      headphone-applicable part, the CE38MB-32 (# 285-131, 38 mm/32 Ω,
      ~$3.49, bass-heavy closed-back caveat) *(fixed June 11, 2026)*.
- [x] **Dayton in driver-selection-guide** — verified and fixed:
      CE38MB-32 kept (with the Mylar-fragility/grille build note);
      PS95-8 (a 3-1/2" loudspeaker driver) removed from the headphone
      context; CE50MB-32 dropped — not found in Dayton's CE-series
      catalog or a targeted Parts Express search; governing principle
      added (headphone tell = 32 Ω + Mylar, the "MB-32" type)
      *(fixed June 11, 2026)*.

## Outdated author bio in chapter bodies

The bio is owned by hq/BIOFACTS.md (see it; copy of the short bio dated
2026-12-11): "Jamey Warren started in audio in 1997 as the first employee at
Grace Design, working under Michael and Eben Grace. He later spent three stints
at HeadRoom, starting in sales and finishing as President and CEO from 2012 to
2017. He calls those years his University of Rock & Roll. He runs Warren Labs
in Livingston, Montana." Since 2026-12-11 no year count appears anywhere; the
"25+ years" lines below were removed from these chapters. These chapters carried older "30 years"
framing in body copy (migrated faithfully):

- [x] `how-headphones-create-sound` — opening, "I've built headphones
      for 30 years," and the excerpt (the visible chapter lede) — all
      reconciled to "25+ years" *(fixed June 11, 2026)*.
- [x] `driver-selection-guide` — body + excerpt reconciled to
      "25+ years" *(fixed June 11, 2026)*.
- [x] `design-methodology` — reconciled to "25+ years"
      *(fixed June 11, 2026)*.

## Cross-links to non-frozen handles (migration report)

`your-first-build` and `troubleshooting-guide` are referenced but are
not in the frozen 30-chapter handle list (troubleshooting is a planned
appendix, handle TBD). Decide in the editorial pass: re-point, rewrite,
or hold until the target exists.

- [x] `your-first-build` — now exists as a build guide; the body
      links in four chapters and the `related` references in six
      resolve automatically *(June 11, 2026)*.
- [x] `troubleshooting-guide` — now exists as an appendix; the
      `related` references in `cables-connectors-hardware` and
      `design-methodology` resolve automatically *(June 11, 2026)*.
- Links to frozen-but-unwritten chapters (e.g. `budget-measurement-setup`,
  `3d-design-for-headphones`, `tuning-with-damping`) 404 until those
  chapters ship — expected; no action needed.

## Migration coercions to revisit

- [ ] `cables-connectors-hardware` and `design-methodology` were
      "Beginner to Intermediate" in the source; coerced to
      `Intermediate` (schema enum). Confirm or simplify in editorial.
- [ ] `cables-connectors-hardware` had a free-text prerequisite
      ("Basic understanding of headphone components") that maps to no
      handle — frontmatter has `prerequisites: []`. Decide if a real
      prerequisite chapter applies.
- [ ] Length vs. style guide (1,200–1,800 words):
      `headphone-form-factors` is ~760 words;
      `design-methodology` is ~1,920. Flag for editorial, not urgent.
- [x] `cables-connectors-hardware` — What's Next prose reworded to
      natural language (no part references); the gate's allowlist entry
      for this page is removed, so it's enforced strictly again
      *(fixed June 11, 2026)*.

## Real assets needed (v2 design placeholders)

The v2 design ships with styled placeholders — swap in real assets:

- [ ] **Bench portrait** of Jamey — homepage credibility strip
      (`src/components/home/CredStrip.astro`).
- [ ] **Workshop photo** — About page (`src/content/docs/about.md`).
- [ ] **The Daily Driver's first measurement plot** — the homepage "From
      the bench" band (`src/components/home/HomePage.astro`) uses an
      illustrative FR target, captioned as having no measured curve yet.
      Replace with the actual measured-vs-target plot once there's hardware
      to measure (per the Compass: never present invented data as
      measurement).
- The hero exploded-headphone diagram, FR-grid, and driver cutaway are
  real vector art from the design handoff — no replacement needed.

## Process

When fixing: verify against current supplier/retailer pages at the time of
the edit (per the Compass: accuracy over plausibility — never guess prices
or availability). Check off items here in the same commit as the fix.
