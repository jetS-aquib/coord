---
id: JET-600
title: Cleanup 1: prompt snapshots, a green test run, and six render faults
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-25T02:52:07+05:30
updated: 2026-12-26T18:18:53+05:30
decisions: 
---

## Request

Before new features: make the pipeline safe to change, and fix the faults the 2026-12-25 audit found.

## Understanding

The engine is sound; this is a safety net plus fixes, not a rewrite. The faults come from reading the code and must be reproduced before each fix: (1) a finished clip that fails to download or upload is filmed and paid for again; (2) a refilm updates finalVideoUrl but not versions, so switching version and back restores the old film; (3) changing one shot's length shifts every later cut; (4) refilm, apply-edit, cancel and pause read then save, so two at once can overwrite each other; (5) edits made while planning runs can be lost when the direction pass saves; (6) spend with no user id is logged to a hardcoded person's account. The 13 failing tests are a stale PostHog mock (12) and a test that reads this machine's .env (1), not product faults. Compatibility rule (dev's): additive only. The live TestFlight build and current Iris keep working unchanged: no route, field, director id or clip index changes meaning; new fields are optional and absent means today's behaviour; old plans still open, edit and undo. Code rules (dev's, 2026-12-26): simple code; a file opens with two or three lines saying what it does and why; a short JSDoc on each shared function; long history moves out of headers into requests; aim for under 400 lines a file; code sits in the folder of its layer; a split is its own commit that only moves code. Also here, because every later step relies on it: proof that no AI call skips the logger, and one page that maps the journey from song to film.

## Plan

1. Fix the PostHog mock and the captcha test; suite green.
2. Snapshot tests of every assembled writer, still, cast and safety prompt: three songs x all directors plus house. Store the final still text on the plan.
3. A failing test for each fault, then the fix. (1) retry the download, not the generation; (2) write the refilm into versions; (3) neighbours absorb the change so the total stays on the song; (4)(5) one atomic claim on the plan for every change; (6) log as system, no person.
4. Check the live mobile build's request shapes against the routes.
5. A test that fails when a model is called without going through the logged gateway (llm.ts, shared.ts, the provider adapters).
6. docs/pipeline-map.md: one page, each layer in order, its folder, what it receives and what it hands on. A two-line guide in each src/pipeline folder.

## Reason

Every later step changes prompts or plans; without this we cannot see what a change did.

## Related files

src/pipeline/run/renderOrchestratorV1.ts, src/pipeline/generation/clipGenerationV1.ts, src/pipeline/generation/clipsV1.ts, src/pipeline/assembly/stitchV1.ts, src/pipeline/direction/directV1.ts, src/utils/dbLogger.ts, src/shared/posthog.test.ts, src/shared/services/captchaBypass.test.ts

## Acceptance criteria

All tests pass; each fault has a test that failed before the fix; snapshots exist for every director; mobile request shapes unchanged. The logger test catches a deliberately unlogged call; someone new can follow the map from song to film.

## Test steps

In music-jetkreate-backend, branch feat/batch-1-safety-net (9799c80 to 900db3f, not pushed).

1. Run `POSTHOG_API_KEY= npx vitest run`: 1094 passed, 36 skipped, none failed. This includes the installed app's request shapes (JET-616) and the prompt snapshots for every director.
2. With local Mongo running, run `MONGO_TEST_URI=mongodb://127.0.0.1:27017 npx vitest run clipDownloadV1 refilmVersionsV1 shotLengthV1 changesAtOnceV1 editsWhilePlanningV1 dbLogger.test`: 44 passed. These cover the six faults.
3. In src/services/models/decisionsV1.ts, remove the logTokenUsage line (line 52) and run `npx vitest run aiCallsAreLogged`: it fails and names the function. Undo the change.
4. In the app on the local backend, open a plan in review and make one shot longer: the shots beside it get shorter and the film's total length stays the same.
5. Open docs/pipeline-map.md and follow a song to a finished film without asking anyone.

Not covered: no real film has been made with these changes yet.

## Thread
2026-12-25T02:52:07+05:30 aquib N: created ticket, status: - -> open
2026-12-26T15:02:39+05:30 aquib N: Revised 2026-12-26 after the dev's feedback on the plan, before approval: adds a test that no AI call skips the logger, a one-page map of the pipeline, and the code rules.
2026-12-26T15:48:10+05:30 aquib N: status: open -> approved
2026-12-26T16:01:47+05:30 aquib N: status: approved -> in_progress
2026-12-26T18:18:53+05:30 aquib N: status: in_progress -> review
