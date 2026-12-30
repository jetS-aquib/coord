---
id: JET-565
title: Hide the Lip sync toggle in the music studio (lip sync paused)
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: review
created: 2026-12-18T01:49:32+05:30
updated: 2026-12-22T12:38:31+05:30
decisions: D-141
---

## Request

Lip sync on Seedance does not land well enough to ship (first full render, mv_1797536590266_bd6bo3: mouths off the words). Pause it by hiding the Lip sync switch; keep the code.

## Understanding

Hide the Lip sync switch under VIDEO MODEL (JET-562) so create-and-render never sends lipSync: true. The Who sings panel on the call sheet already shows only when plan.lipSync is true, so it stays hidden by itself; existing lip-sync videos still show theirs, which is fine. Assumption: a code constant (not a PostHog flag, per D-134 flags are for availability and this is a short pause) is enough, e.g. LIP_SYNC_ENABLED = false; turning it back on is one line. JET-562's Iris changes may still be uncommitted; this lands with or on top of them.

## Plan

1. music-studio.tsx: LIP_SYNC_ENABLED = false; render the switch and send lipSync only when true.
2. Leave call-sheet Who sings panel and the PATCH proxy as they are (dormant).
3. tsc + oxlint + tests.
4. Check: pick Seedance 2.5 on Ready, no Lip sync switch; the create-and-render request has no lipSync.

## Reason

Backend lip sync is opt-in only (lipSync: true on create-and-render); with nobody sending it, every render is unchanged. Hiding the switch is the off switch. JET-560.

## Related files

components/music-studio/music-studio.tsx

## Acceptance criteria

No Lip sync switch anywhere in the studio; requests never carry lipSync; Seedance renders otherwise unchanged.

## Test steps

1. Open /music-video, take a song to Ready, and pick Seedance 2.5 under Video model.
2. There is no Lip sync switch, and Film now is still there.
3. Press Preview stills: the create-and-render request has no lipSync.

## Thread
2026-12-18T01:49:32+05:30 aquib N: created ticket, status: - -> open
2026-12-18T13:04:16+05:30 aquib N: linked decision D-141 (Lip sync parked until we have a dedicated lip-sync model; code and requests kept)
2026-12-22T12:26:29+05:30 aquib N: status: open -> approved
2026-12-22T12:38:31+05:30 aquib N: status: approved -> in_progress
2026-12-22T12:38:31+05:30 aquib N: status: in_progress -> review — Switch hidden behind LIP_SYNC_ENABLED = false (now in use-studio.ts).
2026-12-30T16:42:21+05:30 aquib N: Out of date: JET-606 replaced this switch, and JET-668 finishes it. Suggest closing.
