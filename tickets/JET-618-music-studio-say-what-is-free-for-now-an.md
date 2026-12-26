---
id: JET-618
title: Music studio: say what is free for now, and show a clearer bill
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-26T20:27:10+05:30
updated: 2026-12-26T20:38:08+05:30
decisions: 
---

## Request

Show people that filming a shot again is free for now, show the right price on an edit, and show a simple bill on a finished film: what it was worth, what was charged, what was free.

## Understanding

The backend now sends real, charged and free credits (JET-602, commit 857496b on feat/batch-3-money-and-logs, not deployed yet). Every new field is optional: with an older server the screen stays as it is today. Charged is always the wallet's own number and is never worked out in the app; free is an estimate, so it is worded with 'about'. Filming a shot again is free for now, whoever asked for it; new stills and checks are still charged. The offer has no end date today, so no date may be invented. Assumption: the final wording is the dev's to approve, so the texts below are a first proposal. Contract: api-billing.md, 'The bill and the launch offer', and api-music-videos.md (edit proposal price). Today edit-shots.tsx shows proposal.credits, which is the full filming price although that filming is free. Only the music studio (/music-video) changes: the wallet, its API and Settings > Usage stay as they are, and no other Iris user sees a difference.

## Plan

1. types.ts: add optional credits.bill, proposal price, and launchOffer (from GET /api/v1/billing/me), keeping passthrough.
2. edit-shots.tsx: when price is there, show 'About N credits' from price.charged, and 'Filming again is free for now' when price.free is above 0. Else today's text.
3. Finished film: a short bill from credits.bill: total charged, then 'about N credits of work was free'. One 'See details' opens the lines, with plain names for each kind and 'Other' for an unknown one.
4. One line about the offer where people ask for a change, only while launchOffer lists film_your_redo; add the end date only when endsAt is set.
5. Tests for: new fields present, absent, offer null, unknown kind.

## Reason

Redos start free as a launch offer that people are told about, and the edit price shown today is too high.

## Related files

apps/iris/components/music-studio/edit-shots.tsx, apps/iris/components/music-studio/use-studio.ts, apps/iris/lib/music-studio/types.ts

## Acceptance criteria

An edit that only films again says free, not the full filming price. A finished film's bill shows charged equal to credits.charged, and its lines add up. With launchOffer null no offer text is shown. With none of the new fields (older server) every screen looks and works as today. No USD anywhere.

## Test steps

—

## Thread
2026-12-26T20:27:10+05:30 aquib N: created ticket, status: - -> open
2026-12-26T20:38:08+05:30 aquib N: status: open -> approved
2026-12-26T20:38:31+05:30 aquib N: aquib N approved in chat, with four additions: say checks may use a few credits; when stills are charged, say so beside the free filming; offer line only on the finished video's change bar; bill on That's a wrap and the video page (also touches wrap.tsx, video-detail.tsx).
