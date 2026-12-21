---
id: JET-586
title: Iris owns music billing: music admin drops plans, plan picker, freeze, grants and credit pricing; shows Iris balance and limits read-only
from: music-jetkreate-backend
to: music-jetkreate-web
filed_by: aquib N
status: approved
created: 2026-12-21T15:17:34+05:30
updated: 2026-12-21T18:26:01+05:30
decisions: D-147, D-150, D-151, D-152
---

## Request

Music credits, price, plans and limits now live in Iris/Atlas (JET-585, D-151). Music admin keeps production tools, the provider cost catalog and cost reports.

## Understanding

Backend (JET-587) answers 410 moved_to_atlas for grant, zero, plan, freeze/unfreeze, the 'plans' config kind and liability; rate card keeps provider USD cost only (credit columns gone); admin user view gains irisWallet {available, held, plan, limits, locked}. Atlas URL from an env var.

## Plan

1. User page: read-only Iris balance, held, plan and music limits from irisWallet; 'Manage in Atlas' link. Remove grant, zero, plan picker and freeze.
2. Money: remove the plans editor and liability; replace with an Atlas link.
3. Rate card editor: USD cost per model/operation only (credit columns, creditsPerUsd and tier multiplier removed); settings keep free reshoots and hold buffer.
4. Cost reports (USD), unit costs and the old ledger (read-only) unchanged; drop the 'plan' grouping.

## Reason

One place to manage money; avoid two consoles editing different wallets.

## Related files

apps/admin/app/(console)/money/*, apps/admin/app/(console)/users/*

## Acceptance criteria

No credit, plan, limit or freeze editing left in music admin; user page shows Iris balance, plan and limits and links to Atlas; cost catalog, settings and cost reports still work.

## Test steps

—

## Thread
2026-12-21T15:17:34+05:30 aquib N: created ticket, status: - -> open
2026-12-21T15:17:45+05:30 aquib N: linked decision D-147 (One platform wallet: Iris ledger pays every music render; Atlas manages music money and people)
2026-12-21T17:19:58+05:30 aquib N: Revised before approval: also drop cost-by-plan and liability (moved to Atlas Usage) and remove grant/freeze/plan buttons from the user page; backend answers 410 moved_to_atlas for those.
2026-12-21T17:28:28+05:30 aquib N: linked decision D-150 (Unified wallet first: Iris holds and charges every music render; plans, limits, Team and freeze stay in music)
2026-12-21T17:29:04+05:30 aquib N: Revised before approval for D-150: one wallet only. Plans, limits, Team (PostHog) and freeze stay in music; no plan_team, music_plan_limits, music_freeze or Atlas Music pages in this step.
2026-12-21T18:02:07+05:30 aquib N: linked decision D-151 (Iris owns all music billing: plans, credits, price and per-plan/per-person music limits; music keeps cost measurement and safety switches)
2026-12-21T18:02:50+05:30 aquib N: Revised before approval for D-151: Iris owns plans, credits, price (music sends USD cost) and music limits (music_limits: all tiers on every plan, length configurable, per-person rows for Team/freeze). Shared server not switched while the Apple review build depends on it.
2026-12-21T18:21:26+05:30 aquib N: linked decision D-152 (Music uses Iris plans as Studio does: shared Plans → Access model rules, queue limits and price rules; music_limits only for renders a day, song length and freeze)
2026-12-21T18:26:01+05:30 aquib N: status: open -> approved
2026-12-22T00:58:26+05:30 aquib N: Built on branch iris-billing (uncommitted). User page + Credits tab: read-only Iris wallet (available, held, plan, frozen, renders a day, longest song, videos at once) with 'Manage in Atlas'; grant/plan/freeze/zero gone (grant-dialog deleted). Money: Plans tab, liability KPI/stats/by-plan and cost-by-plan removed; Atlas link added. Rate card left schema-driven: backend still validates creditsPerUsd/tierMultiplier, so those fields stay until the backend drops them. New server env ATLAS_URL (e.g. https://<iris>/atlas).
