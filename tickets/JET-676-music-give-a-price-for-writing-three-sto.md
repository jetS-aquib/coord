---
id: JET-676
title: Music: give a price for writing three story ideas before it is charged
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-31T13:19:06+05:30
updated: 2026-12-31T13:54:37+05:30
decisions: 
---

## Request

A free way to ask what POST story-ideas will cost for this song, or the price in an answer the studio already gets, such as estimate.

## Understanding

Opening Story on a new song, or pressing Show three others, writes three stories and charges about 3 credits. No answer the studio gets says so beforehand, so the screen can only say 'a few credits'. I am assuming the charge depends on the song, and that asking again for the same stories is free.

## Plan

1. Work out the usual charge for story-ideas. 2. Return it, free, before the stories are written. 3. Say when a repeat is free. 4. Note it in the contract. Iris then shows the number in place of 'a few credits'.

## Reason

JET-675 asks that every button that spends credits shows its price.

## Related files

—

## Acceptance criteria

The studio can show the price of writing stories before anything is charged, and the later charge matches it.

## Test steps

—

## Thread
2026-12-31T13:19:06+05:30 aquib N: created ticket, status: - -> open
2026-12-31T13:54:37+05:30 aquib N: status: open -> approved
2026-12-31T14:04:45+05:30 aquib N: Built, not committed. POST /api/v1/music-videos/price/story-ideas gives { credits } free, 0 when the ideas are already written. The charge is now one flat price, so it always matches. Details in the contract under story-ideas.
2026-12-31T14:06:10+05:30 aquib N: Committed as 6617265, not pushed.
2026-12-31T14:08:57+05:30 aquib N: Iris side built, not committed: People and Story show the price (3 credits here) in place of 'a few credits', and it is sent with story-ideas. A draft reopened on Story sends credits 0, so nothing is charged before the person presses the button beside the price. An older backend without the price still says 'a few credits'. Checked in Chrome with made-up answers, not on the real backend.
2026-12-31T14:10:15+05:30 aquib N: Iris side committed (1e28c840), not pushed.
