---
id: JET-619
title: Mobile: say what is free for now, and show a clearer bill
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: approved
created: 2026-12-26T20:27:12+05:30
updated: 2026-12-26T20:38:10+05:30
decisions: 
---

## Request

The same as on Iris: show people that filming a shot again is free for now, show the right price on an edit, and show a simple bill on a finished film.

## Understanding

The backend now sends real, charged and free credits (JET-602, commit 857496b on feat/batch-3-money-and-logs, not deployed yet). Every new field is optional: with an older server the screen stays as it is today. Charged is always the wallet's own number and is never worked out in the app; free is an estimate, so it is worded with 'about'. Filming a shot again is free for now, whoever asked for it; new stills and checks are still charged. The offer has no end date today, so no date may be invented. Assumption: the final wording is the dev's to approve, so the texts below are a first proposal. Contract: api-billing.md, 'The bill and the launch offer', and api-music-videos.md (edit proposal price). Today edit-bar.tsx shows 'Uses N credits' from proposal.credits, which is the full filming price although that filming is free. The words and names must match the Iris request filed with this one. The app may reach people before or after the backend, so both orders must work.

## Plan

1. billing.ts and generation.ts: add optional launchOffer, credits.bill and the proposal's price.
2. edit-bar.tsx: when price is there, show price.charged ('Uses about N credits', or 'Free' at 0), and 'Filming again is free for now' when price.free is above 0. Else today's text.
3. credit-fit.ts creditsLine: when a bill is there, say what was charged and 'about N credits of work was free'. Else today's line.
4. Finished film: the same short bill as Iris, with its lines behind 'See details', plain names, and 'Other' for an unknown kind.
5. One line about the offer where people ask for a change, only while launchOffer lists film_your_redo; the end date only when endsAt is set.
6. Tests for: new fields present, absent, offer null, unknown kind.

## Reason

Redos start free as a launch offer that people are told about, and the edit price shown today is too high. Web and mobile stay the same.

## Related files

src/features/create/edit-bar.tsx, src/lib/credit-fit.ts, src/lib/billing.ts, src/lib/generation.ts, src/app/(create)/working/[id].tsx

## Acceptance criteria

An edit that only films again says free, not the full filming price. A finished film's bill shows charged equal to credits.charged, and its lines add up. With launchOffer null no offer text is shown. With none of the new fields (older server) every screen looks and works as today. No USD anywhere.

## Test steps

—

## Thread
2026-12-26T20:27:12+05:30 aquib N: created ticket, status: - -> open
2026-12-26T20:38:10+05:30 aquib N: status: open -> approved
