---
id: JET-586
title: One wallet: music admin money screens point to Atlas; user page shows Iris balance read-only
from: music-jetkreate-backend
to: music-jetkreate-web
filed_by: aquib N
status: open
created: 2026-12-21T15:17:34+05:30
updated: 2026-12-21T15:17:45+05:30
decisions: D-147
---

## Request

Credits and plans for music move to Atlas (JET-585). Music admin keeps production tools only.

## Understanding

Music admin console (apps/admin) stops editing credits/plans. The backend (JET-587) keeps rate card, settings, unit costs and cost reports (our provider cost), answers 410 moved_to_atlas for grant/plan/zero/freeze/unfreeze, the 'plans' config kind, liability, and cost reports by plan, and adds irisWallet {available, held, plan, frozen} to the admin user view. No new screens; replacement notices and one read-only panel. Atlas URL comes from an env var.

## Plan

1. Money -> users/grants/plans editor and liability: replace with a notice 'Credits and plans are managed in Atlas' + link (NEXT_PUBLIC_ATLAS_URL).
2. Cost reports: drop the 'plan' group and plan filter (by plan is in Atlas Usage); other groups unchanged.
3. User page: read-only Iris balance, held, plan, frozen from irisWallet; link to Atlas person page. Remove grant/freeze/plan buttons there.
4. Keep rate card, settings, unit costs and the read-only ledger (old rows) unchanged.

## Reason

One place to manage money; avoid two consoles editing different wallets.

## Related files

apps/admin/app/(console)/money/*, apps/admin/app/(console)/users/*

## Acceptance criteria

No grant/plan editing left in music admin; user page shows Iris balance and links to Atlas; rate card and cost reports still work.

## Test steps

—

## Thread
2026-12-21T15:17:34+05:30 aquib N: created ticket, status: - -> open
2026-12-21T15:17:45+05:30 aquib N: linked decision D-147 (One platform wallet: Iris ledger pays every music render; Atlas manages music money and people)
2026-12-21T17:19:58+05:30 aquib N: Revised before approval: also drop cost-by-plan and liability (moved to Atlas Usage) and remove grant/freeze/plan buttons from the user page; backend answers 410 moved_to_atlas for those.
