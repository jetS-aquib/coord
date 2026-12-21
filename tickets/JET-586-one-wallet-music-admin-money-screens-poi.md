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

Music admin console (apps/admin) stops editing credits/plans. Assumes the backend keeps /api/admin/billing rate-card, settings and cost reports (our provider cost), and adds a read-only Iris balance/plan to the admin user view. No new screens; replacement notices and one read-only panel. Atlas URL comes from an env var.

## Plan

1. Money -> users/grants/plans parts: replace with a notice 'Credits and plans are managed in Atlas' + link (NEXT_PUBLIC_ATLAS_URL).
2. User page: read-only Iris balance, held, plan from the admin user view field irisWallet; link to Atlas person page.
3. Keep rate card, settings, cost reports unchanged.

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
