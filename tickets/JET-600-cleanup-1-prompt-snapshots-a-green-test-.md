---
id: JET-600
title: Cleanup 1: prompt snapshots, a green test run, and six render faults
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-25T02:52:07+05:30
updated: 2026-12-25T02:52:07+05:30
decisions: 
---

## Request

Before new features: make the pipeline safe to change, and fix the faults the 2026-12-25 audit found.

## Understanding

The engine is sound; this is a safety net plus fixes, not a rewrite. The faults come from reading the code and must be reproduced before each fix: (1) a finished clip that fails to download or upload is filmed and paid for again; (2) a refilm updates finalVideoUrl but not versions, so switching version and back restores the old film; (3) changing one shot's length shifts every later cut; (4) refilm, apply-edit, cancel and pause read then save, so two at once can overwrite each other; (5) edits made while planning runs can be lost when the direction pass saves; (6) spend with no user id is logged to a hardcoded person's account. The 13 failing tests are a stale PostHog mock (12) and a test that reads this machine's .env (1), not product faults. Compatibility rule (dev's): additive only. The live TestFlight build and current Iris keep working unchanged: no route, field, director id or clip index changes meaning; new fields are optional and absent means today's behaviour; old plans still open, edit and undo.

## Plan

1. Fix the PostHog mock and the captcha test; suite green.
2. Snapshot tests of every assembled writer, still, cast and safety prompt: three songs x all directors plus house. Store the final still text on the plan.
3. A failing test for each fault, then the fix. (1) retry the download, not the generation; (2) write the refilm into versions; (3) neighbours absorb the change so the total stays on the song; (4)(5) one atomic claim on the plan for every change; (6) log as system, no person.
4. Check the live mobile build's request shapes against the routes.

## Reason

Every later step changes prompts or plans; without this we cannot see what a change did.

## Related files

src/pipeline/run/renderOrchestratorV1.ts, src/pipeline/generation/clipGenerationV1.ts, src/pipeline/generation/clipsV1.ts, src/pipeline/assembly/stitchV1.ts, src/pipeline/direction/directV1.ts, src/utils/dbLogger.ts, src/shared/posthog.test.ts, src/shared/services/captchaBypass.test.ts

## Acceptance criteria

All tests pass; each fault has a test that failed before the fix; snapshots exist for every director; mobile request shapes unchanged.

## Test steps

—

## Thread
2026-12-25T02:52:07+05:30 aquib N: created ticket, status: - -> open
