---
id: JET-572
title: Director studio: directors as versioned config, reference-video analysis proposes spec changes, test-render and activate
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-18T13:15:08+05:30
updated: 2026-12-18T13:18:46+05:30
decisions: D-142, D-143
---

## Request

Keep tuning directors (locations, cuts, stories) to new trends by uploading music videos, without a deploy.

## Understanding

Not model training (dev's decision): versioned director specs, reviewed and activated by a person. Starts after the QA lab (JET-533) can score a version. Directors move from directorsV1.ts into a server-only 'directors' config bundle (TS stays seed and fallback, directorsV1.test.ts validates before publish). Reference video analysis reuses scripts/rnd analyzeVideo + stealStyle, moved into src, extended with place kinds, story beats and scene-change rate; grammar only, no people, names or copied scenes.

## Plan

1. 'directors' config bundle: publish/activate/rollback; resolver reads active, falls back to TS.
2. ReferenceVideo collection + upload; videoAnalysisV1 (analyze + stealStyle, extended).
3. Propose: Gemini turns chosen analyses into a diff on one director's spec; admin edits it.
4. Test render on a fixed golden song; scored by QA lab + analyzeVideo scoreboard; stored per version.
5. Admin API for versions, reference videos, proposals, scores.
6. Tests: no bundle = today's directors; invalid version refused.

## Reason

—

## Related files

src/pipeline/direction/directorsV1.ts, src/pipeline/direction/videoAnalysisV1.ts (new), src/modules/config/configBundlesV1.ts, src/models/ReferenceVideo.ts (new), src/routes/admin.ts

## Acceptance criteria

Upload one reference video, get a proposed diff, test-render the golden song, activate, then roll back; the next render uses the previous spec.

## Test steps

—

## Thread
2026-12-18T13:15:08+05:30 aquib N: created ticket, status: - -> open
2026-12-18T13:15:18+05:30 aquib N: linked decision D-142 (QA rules and directors become versioned config bundles, edited in Atlas; real places only from team-uploaded licensed photos)
2026-12-18T13:15:55+05:30 aquib N: linked decision D-143 (QA rules and directors become versioned config bundles, edited in our admin console (music-jetkreate-web); real places only from team-uploaded licensed photos)
2026-12-18T13:18:46+05:30 aquib N: status: open -> approved
