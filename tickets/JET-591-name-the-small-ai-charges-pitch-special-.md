---
id: JET-591
title: Name the small AI charges: pitch, special request, director chat and captions no longer show as 'other'
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-22T15:15:53+05:30
updated: 2026-12-22T16:07:08+05:30
decisions: 
---

## Request

Charges made outside a render (director's pitch, special request, director chat, caption rewrite) should carry a real category, so Usage in Iris and Atlas does not list them as 'other'.

## Understanding

1. categoryOfV1 (meterV1.ts) returns 'other' for any text call outside a render that matches no name rule. generateBriefV1, understandSpecialRequestV1 and writePublishV1 land there. 2. Iris uses meta.category as the feature and already labels 'planning' and 'captions', so no Iris change is needed. 3. Assumption: reuse existing categories instead of adding new ones, so the mobile credits page needs no update. 4. Only the label changes, not the price. Old rows keep 'other'.

## Plan

1. categoryOfV1: writePublishV1 becomes 'captions'; the brief, special request and director chat/edit functions become 'planning'. Anything unknown stays 'other'.
2. Extend the meter test with these function names.
3. Check that nothing prices or limits on category 'other'.

## Reason

Smoke test 2026-12-22: several 1-credit charges read 'other' in Usage, so a person cannot tell what they paid for.

## Related files

src/modules/billing/meterV1.ts and its test

## Acceptance criteria

A new pitch shows as Planning and a caption rewrite as Captions in Iris Settings > Usage; the credits charged are the same as before.

## Test steps

Music backend deployed with this change.

1. In the studio, open Direction so a director writes a pitch, then use "Write another" on a finished video's caption.
2. In Iris Settings > Usage > History, the pitch reads "Planning" and the caption rewrite reads "Captions", not "other". Older rows still say "other".
3. Each still costs what it did before (about 1 credit).

## Thread
2026-12-22T15:15:53+05:30 aquib N: created ticket, status: - -> open
2026-12-22T15:21:34+05:30 aquib N: status: open -> approved
2026-12-22T16:07:08+05:30 aquib N: status: approved -> in_progress
2026-12-22T16:07:08+05:30 aquib N: status: in_progress -> review
