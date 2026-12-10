# Everett structure map

## What already exists in the repo (reuse, do not rebuild)

| Piece | Location | Everett use |
| --- | --- | --- |
| City record | `data/cities.ts` (`everett-wa`, North Sound) | The city this project serves |
| Vertical definitions | `data/verticals.ts` (`painters`, `roofers`) | Buyer intent, priority fields, proof assets, CTA — already written |
| Directory route | `app/directory/[vertical]/page.tsx` | Vertical pages render from the data files |
| Lead rails | `lib/lead-scoring.ts`, `lib/lead-lifecycle.ts`, `lib/estimate-lifecycle.ts`, `lib/appointment-lifecycle.ts` | Intake, scoring, estimate and booking flow |
| Content pipeline | `lib/content-pipeline.ts`, `content/blog/`, `content-plan/30_DAY_BLOG_CALENDAR.md` | Everett content production and calendar conventions |
| Offers config | `lib/offers.ts` | Pilot offer flag, sponsor-slot rules, activation gates |
| Revenue measurement | `lib/revenue-events.ts`, `lib/funnel-report.ts` | Lead-to-closed-revenue tracing |
| Blog calendar | `content-plan/30_DAY_BLOG_CALENDAR.md` | Tag convention for city/vertical pieces |
| Strategy docs | `strategy/` | Site copy constraints and monetization posture |

## What this project adds (later phases, on their own branches)

| Piece | Proposed location | Phase |
| --- | --- | --- |
| Everett city landing (placeholder copy) | `app/(marketing)/everett/` or city route convention chosen at build time | 1 |
| Everett speed-to-lead + follow-up workflow config | `projects/everett/workflows/` | 1 |
| Everett question bank (real collected questions) | `projects/everett/questions/` | 2 |
| Everett content calendar entries | appended to `content-plan/`, tagged `everett` + vertical | 2 |
| Reactivation + partner referral maps | `projects/everett/reactivation/`, `projects/everett/partners/` | 3 |
| Monthly revenue readout template | `projects/everett/readout/` | 4 |

## Parked work this project must respect

- PR #74 (lead pipeline rails: scoring, status flow, CRM conversion) is parked
  unmerged for the owner's batch sweep. Phase 1 reads its diff before writing
  any intake code; if it merges first, Phase 1 builds on it.
- The offers library (13 offer docs) lives in the private goat-offers repo;
  only config-level placeholders belong in this public repo.
