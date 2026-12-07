---
id: JET-489
title: Clip adapter interface with start/status and the Omni adapter; re-attach to in-flight clips on resume
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T12:29:07+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: 
closed: 2026-12-07
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 6a. generateClipV1 becomes the google-interactions adapter behind start/status; the operation id is stored on the clip so a restart re-attaches instead of paying again. Still Omni only.

## Plan

1. ClipAdapter {start, status}; dispatch by snapshot adapter.
2. Persist operationId on the clip; reclaimInFlightClipsV1 polls it first.
3. Gate interactions.get in callGate.

## Reason

—

## Related files

—

## Acceptance criteria

Kill the server mid-clip, restart: the clip completes from the same provider operation with no second charge.

## Test steps

1. `npx vitest run src/services/ai/omniClipAdapter.test.ts`: all pass. They cover:
   - a blocking call, exactly as today
   - a background start that hands out the operation id before the clip exists
   - a polling blip that does not fail the clip
   - a re-attach that never calls create
   - a gone operation that fails the re-attach
   - a refusal that stays a refusal
2. Leave `render-clip-background` unset and render one short song. Nothing changes: clips have no `operationId`, and each clip writes one `generateClipV1` row.
3. Turn PostHog `render-clip-background` on for yourself only, then render one short song. While a clip is generating, its plan row shows `clips[i].operationId`. The clip finishes and the id is cleared.
4. With it on, kill the server while a clip shows `operationId`, then restart. The log says `re-attaching to <id>`. The clip finishes without a second `interactions.create` for it, and GenerationLog has one `generateClipV1` row for that clip.

## Thread
2026-12-01T12:29:07+05:30 aquib N: created ticket, status: - -> open
2026-12-01T15:32:13+05:30 aquib N: status: open -> approved
2026-12-01T15:40:10+05:30 aquib N: Built, not committed (on top of uncommitted b4/b5). Adapter interface ClipAdapterV1 {start,status} in omniVideoService.ts; CLIP_ADAPTERS_V1 by catalog adapter. Re-attach only works in background mode: create() blocks until the clip is done in every observed run, so there is no id to keep otherwise. Background is flags.render.clipBackground (PostHog render-clip-background), OFF by default because 'background: true' on a video interaction is unverified on the live API, and checking it costs one paid clip. In background mode the clip holds its video-lane slot across start and poll (the submit goes on the text lane), so the concurrency cap still means concurrent generations. interactions.get is now gated (text lane, 429 waits). Re-attach happens only when the clip's prompt is unchanged; a correction is a new generation.
2026-12-01T15:40:10+05:30 aquib N: status: approved -> in_progress
2026-12-01T15:40:10+05:30 aquib N: status: in_progress -> review — Built, not committed; Test steps filled
2026-12-01T17:14:33+05:30 aquib N: Fix after a live render failed every clip: Omni create() now answers in_progress, so the poll ran, and it called interactions.get({name}) — SDK 2.17 is get(id). The URL became interactions/name,<id> → 400 on every clip. Now get(id) in the adapter and in the gated proxy; id taken from interaction.id. Test now asserts get('<id>'). Verified on the emulator: resumed mvr_1796120668217_21e710ad, 23/23 clips done, 0 failed; operation ids stored while in flight even with clipBackground off.
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
