---
id: D-177
title: The action chooses the camera, not its place in the section
date: 2027-01-02
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-684
---

## Context

D-034 and D-046 set each shot's size and camera move by arithmetic (position in the section, a rotation) before anyone knew what happens in it, and the shot rules banned hands, held objects and two people in a close shot. In film mvr_1798885182463_855a8e39 the winning envelope the story turns on was in none of the 33 prompts.

## Options considered

1) Keep the arithmetic and only lift the bans. 2) The shot list writer directs the action first, then picks size and camera for a reason from the director's own moves, and may cut to a second or third shot inside one clip. 3) A general story critic on top (D-175 found one did not help).

## Decision

Option 2. This replaces only the parts of D-034 and D-046 that choose size and camera by arithmetic. Lane, lyric mode, cut lengths on the beat and the director as parameters stay. Singing shots keep the arithmetic size and move, and their scene-plan wording. The arithmetic is otherwise only the fallback when the writer gives none. Cuts inside a clip are for Omni only, about one shot per 2.5 seconds, three at most, kept in the shot's own line as 'Cut to:'. Two narrow story checks: before drawing, a reader who sees only the shots retells the story and missing moments are written again once; after filming, a clip that does not show its moment gets one retake.

## Reason

Plans only, three songs: every story moment has a shot and the blind reader could retell each story. On Omni three planned shots inside one clip came through in 2 of 2 tests. The check looks only for missing moments, which is why it is not the critic D-175 dropped.

## Consequences

The shot list call takes about 90 to 120 s on the planning model, so its limit is 240 s instead of 90 s; at 90 s it fell back to the fast model and wrote visibly weaker shots. Planned cuts are not failed as jumps, and a clip with cuts is not checked for the number of people or for hands without a body. Films shot with real cuts are not chopped into zooms unless a person picks a cut style. Seedance stays at one shot per clip. Plan scores no longer reward a varied camera rota.
