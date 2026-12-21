---
id: JET-586
title: Unified wallet: music admin shows the Iris balance; grants move to Atlas; plans/limits/freeze stay
from: music-jetkreate-backend
to: music-jetkreate-web
filed_by: aquib N
status: open
created: 2026-12-21T15:17:34+05:30
updated: 2026-12-21T17:28:28+05:30
decisions: D-147, D-150
---

## Request

Music credits now live in Iris (JET-585, D-150). Music admin keeps plans, limits, plan assignment and freeze, but stops giving or zeroing credits.

## Understanding

Backend (JET-587) answers 410 moved_to_atlas for grant and zero, and for liability; adds irisWallet {available, held, plan} to the admin user view. Plan editor keeps limits (allowed tiers, max seconds, renders per day, concurrent renders) but the money fields (signup grant, refill, rollover, max balance, credit caps per day/week/month) are no longer used. Plan assignment and freeze unchanged. Atlas URL comes from an env var.

## Plan

1. User page: replace balance/grant/zero with a read-only Iris balance, held and Iris plan from irisWallet, and a 'Give credits in Atlas' link (NEXT_PUBLIC_ATLAS_URL). Plan picker and freeze stay.
2. Plans editor: hide signup grant, refill, rollover, max balance and the credit caps; keep limits and allowed tiers.
3. Money overview: liability replaced by a link to Atlas; cost reports, rate card, settings, unit costs and the old ledger (read-only) unchanged.

## Reason

One place to manage money; avoid two consoles editing different wallets.

## Related files

apps/admin/app/(console)/money/*, apps/admin/app/(console)/users/*

## Acceptance criteria

No credit giving or zeroing left in music admin; user page shows the Iris balance and links to Atlas; plan picker, freeze, limits editor, rate card and cost reports still work.

## Test steps

—

## Thread
2026-12-21T15:17:34+05:30 aquib N: created ticket, status: - -> open
2026-12-21T15:17:45+05:30 aquib N: linked decision D-147 (One platform wallet: Iris ledger pays every music render; Atlas manages music money and people)
2026-12-21T17:19:58+05:30 aquib N: Revised before approval: also drop cost-by-plan and liability (moved to Atlas Usage) and remove grant/freeze/plan buttons from the user page; backend answers 410 moved_to_atlas for those.
2026-12-21T17:28:28+05:30 aquib N: linked decision D-150 (Unified wallet first: Iris holds and charges every music render; plans, limits, Team and freeze stay in music)
2026-12-21T17:29:04+05:30 aquib N: Revised before approval for D-150: one wallet only. Plans, limits, Team (PostHog) and freeze stay in music; no plan_team, music_plan_limits, music_freeze or Atlas Music pages in this step.
