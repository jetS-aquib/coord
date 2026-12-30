---
id: JET-662
title: Fewer risky camera moves, and crowds that look full
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-30T12:33:03+05:30
updated: 2026-12-30T14:23:19+05:30
decisions: D-173
---

## Request

Plan shots so fewer clips jump to another picture, instead of only filming them again, and fill crowded places.

## Understanding

Measured again on 30 December on the 145 saved Omni test clips of JET-650, by the camera move each was given: 'tracking beside them' jumped in 6 of 16, handheld in 6 of 70, a still camera in 1 of 59. (An earlier count said 11 of 56 against 1 of 49; it grouped the moves differently.) So most of the gain is in one move, not in banning movement. Limits: the clips come from a few repeated test shots, and push-ins, pull-backs, whip pans, cranes, tilts and circling were not in them at all, so nothing is known about those yet. The moves are each director's own (directorCatalogueV1.ts) and motivatedMoveV1 makes the 'tracking' one itself: it turns a push-in on someone walking into 'tracking with them'. JET-650 films a jumping clip again with a still camera and that stays. JET-655 to 658 did not touch camera moves. Crowds: the scene plan already says some people in front, beside and behind (JET-649), and the market was still thin after the last fix, so more of the same words is unlikely to help. Assumption: Omni only; Seedance keeps its moves until it is measured (batch 8).

## Plan

1. Before changing anything, count jumps for the moves we have no numbers on (push-in, pull-back, whip pan, crane, circling) in the films already saved, Heroine included; film a small set on Google credits only where there are none. 2. Where a move is proven risky, swap it for the nearest safe one when shots are planned: a track beside a walker becomes a camera that lets them cross the frame, or backs away ahead of them. One place: motivatedMoveV1. Directors keep their taste, and a director who holds still is unchanged. 3. Crowd: compare the still with its clip for the market shots to see which one is thin. Fix it where it goes wrong: the crowd picture and how many people the still is asked for, or the clip. 4. Film the same six test shots both ways, marked blind by the dev, and count jumps. 5. Tests and prompt snapshots.

## Reason

A jump costs a second filming that we pay for and the user does not, and the second one can jump too.

## Related files

src/pipeline/planning/cinematographyV1.ts, src/pipeline/planning/shotFramingV1.ts, src/pipeline/direction/directorCatalogueV1.ts, src/pipeline/planning/scenePlanV1.ts, src/pipeline/casting/stillBriefV1.ts, src/pipeline/prompts/stillPromptsV1.ts

## Acceptance criteria

On the same shots, clearly fewer clips jump than before, with the numbers written down, and the dev's blind marks are no worse. Plans still show different moves for different directors. The market shot reads as crowded in the dev's marks.

## Test steps

On the local server.

1. In Iris, start a new film of a song set in a crowded place (a market, a fair, a wedding) and go on to the stills.
2. The wide stills of that place are full: people near the camera, beside the singer and far behind.
3. Film it. Shots of someone walking stay with them from the front and do not cut to a side view.
4. A film with no crowd in its story looks as before.

## Thread
2026-12-30T12:33:03+05:30 aquib N: created ticket, status: - -> open
2026-12-30T12:37:50+05:30 aquib N: status: open -> approved
2026-12-30T14:23:18+05:30 aquib N: status: approved -> in_progress
2026-12-30T14:23:19+05:30 aquib N: Committed. The dev could not open the B clips and left the call to Claude: kept, on the jump counts (walking 8 of 24 to 1 of 24, seated handheld 4 of 8 to 0 of 8). No blind marks from the dev, so that part of 'done when' is not met.
2026-12-30T14:23:19+05:30 aquib N: status: in_progress -> review
2026-12-30T14:23:19+05:30 aquib N: linked decision D-173 (Swap only the camera moves that measurably cut away, and draw crowds from a full place picture)
