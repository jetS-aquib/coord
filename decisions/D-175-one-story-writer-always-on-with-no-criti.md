---
id: D-175
title: One story writer, always on, with no critic
date: 2026-12-30
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-663, JET-664
---

## Context

D-082 switched the old writer off: it made up a moment per section, so the story kept restarting. JET-663 asked for a new one with a separate critic.

## Options considered

1) Writer and critic, two calls. 2) Writer alone on Carbon. 3) Writer alone on the everyday model. 4) Leave it off.

## Decision

Option 2, with no switch: one call writes one story from every filmed line; the treatment stages it and skips its own review. If the call fails, the treatment writes the story as before.

## Reason

Blind AI judge, three songs, two runs, both orders: the writer won 9 of 12 with the director's pitch in place, about 10 s more per plan. The critic took about 14 s and changed nothing (6 to 6 against no critic). The everyday model as writer only tied (6 to 6).

## Consequences

Replaces D-082. The five-reader test in JET-663 is still open. render.script is a planning step on Carbon: live in the local catalog (v7), staging needs its catalog changed after the deploy. scripts/rnd/storyAB.ts is gone, because it only flipped the old switch.
