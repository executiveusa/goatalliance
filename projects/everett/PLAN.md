# Everett build plan

Each phase lists the playbook doctrine it serves (see PLAYBOOK.md for sources).
Phases are sequential; a phase does not start until the one before it is proven.

## Phase 0 — structure (this branch)

- This project folder: plan, structure map, playbook wiring.
- No code changes, no content, nothing user-facing.

## Phase 1 — pipeline on existing rails

Doctrine: "Every lead has a clock. Speed-to-lead and estimate follow-up recover
revenue that slow replies donate to competitors."

- Everett entry point: city page for `everett-wa` plus the `painters` and
  `roofers` vertical pages under the existing directory route
  (`app/directory/[vertical]`), using the vertical definitions already in
  `data/verticals.ts` (buyer intent, priority fields, proof assets are done).
- Lead intake through the existing rails: `lib/lead-scoring.ts`,
  `lib/lead-lifecycle.ts`, `lib/estimate-lifecycle.ts`,
  `lib/appointment-lifecycle.ts`. If PR #74 is merged by then, rebase onto its
  scoring/status flow instead.
- Speed-to-lead workflow: what happens in the first 5 minutes after an Everett
  painting or roofing lead arrives — who is notified, what the lead sees.
- Estimate follow-up cadence: day 2, day 5, day 14 touches after an estimate
  goes out (the seat's standing questions).
- Proof requirements per vertical: license checked (WA L&I), insurance, and the
  proof assets listed in `data/verticals.ts`. Every "verified" claim names what
  was checked, by whom, and when it expires.

## Phase 2 — content engine

Doctrine: "Real questions make the content. Pull what customers actually ask
and answer it where they search, including AI search."

- Everett-specific Q&A content through `lib/content-pipeline.ts`, following the
  conventions in `content-plan/30_DAY_BLOG_CALENDAR.md` (one piece per day, city
  and vertical tagged).
- Starter question set: collected from real Everett painting/roofing searches
  and intake questions, not invented. Placeholder until the question list is
  pulled from real sources.
- AI-readable structure: the `aiReadableAngle` fields in `data/verticals.ts`
  define what must be machine-readable on every Everett profile (license status,
  service radius, roof types/materials, paint systems/prep, warranties).

## Phase 3 — past-customer and referral engines

Doctrine: "Past customers are the cheapest revenue" and "Referrals can be a
system."

- Reactivation workflow for Everett contractors' past-customer lists, modeled
  on the `roofing-lead-reactivation` offer shape (see `lib/offers.ts`; full doc
  in the private goat-offers repo).
- Partner referral map for Everett: who already serves the painting/roofing
  buyer (suppliers, realtors, property managers, adjacent trades) and the
  nurture cadence for each.

## Phase 4 — measurement to revenue

Doctrine: "Measure to revenue, not to spend."

- Wire `lib/revenue-events.ts` and `lib/funnel-report.ts` so every Everett lead
  can be traced: source -> lead -> estimate -> closed job -> revenue.
- Monthly readout format: spend through leads to closed revenue, per vertical.

## Phase 5 — monetization (LAST, owner approval required)

Doctrine: "Monetize a directory last: pilot one offer with one cohort first.
Editorial rank is never for sale."

- One pilot offer only: `directory-verified-profile` is flagged `pilot: true`
  in `lib/offers.ts`. One cohort: Everett painters + roofers.
- Sponsor slots, if any, are labeled and kept out of editorial rank.
- Activation still requires everything `lib/offers.ts` lists: real Stripe price
  IDs, test mode first, and explicit owner approval. Until then every offer
  reports `purchasable: false`.
