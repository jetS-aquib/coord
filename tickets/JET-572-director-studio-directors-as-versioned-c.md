---
id: JET-572
title: Director studio: directors as versioned config, reference-video analysis proposes spec changes, test-render and activate
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-18T13:15:08+05:30
updated: 2026-12-18T14:58:00+05:30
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

1. `GET /api/admin/directors/specs/live` returns `version: seed` and every director as it renders today.
2. `POST /api/admin/directors/specs` with Mira's performanceRatio set to Dev's is refused (400, names the clash); with a valid change it saves version 1, and `POST .../specs/1/activate` (re-auth) makes it live. `GET /api/v1/music-videos/directors` shows the change; activating `seed` rolls it back.
3. Upload a music video through the presign and `POST /api/admin/directors/references {videoUrl}`; within ~30s `GET .../references/:id` is `done` with `analysis.measured`, `grammar` and `suggested`, and the upload is gone from the bucket.
4. `POST /api/admin/directors/proposals {directorId, referenceIds:[id]}` returns an override, a reason and `problem: ''`; posting its `payload` to `/specs` saves it.
5. `POST .../specs/1/tests {projectId}` starts a paid render under version 1; when it finishes, `POST .../tests/:id/score` returns QA counts and the video's cuts/shots/motion/palette.

## Thread
2026-12-18T13:15:08+05:30 aquib N: created ticket, status: - -> open
2026-12-18T13:15:18+05:30 aquib N: linked decision D-142 (QA rules and directors become versioned config bundles, edited in Atlas; real places only from team-uploaded licensed photos)
2026-12-18T13:15:55+05:30 aquib N: linked decision D-143 (QA rules and directors become versioned config bundles, edited in our admin console (music-jetkreate-web); real places only from team-uploaded licensed photos)
2026-12-18T13:18:46+05:30 aquib N: status: open -> approved
2026-12-18T14:45:49+05:30 aquib N: Steps 1-6 built, uncommitted. 1: server-only directorSpecs bundle = per-director overrides over directorsV1.ts (seed + fallback); ids, fits and leans stay code; refused when out of range or when two directors would share a lane ratio, cut percentile or camera vocabulary (the directorsV1.test invariant). Live version refreshed every 10s at render start and on GET /directors; the profile on the plan records specsVersion. 2: ReferenceVideo + videoAnalysisV1 (analyze moved from scripts/rnd, one grammar call extended with place kinds, story beats, place changes); the uploaded video is deleted after it is read. 3: proposals return an override + why + ready-to-save payload, not stored. 4: tests = a full render of a golden project pinned to a version (project's own director, owner's account), scored by QA verdict counts + analyze() of the final video. 5: /api/admin/directors (config.* permissions; activate is C2). 6: tests. Contract api-admin updated.
2026-12-18T14:48:35+05:30 aquib N: Changed per dev: no ffmpeg in Node for this. videoAnalysisV1 now measures through video-processing POST /api/v1/video-analysis (filed JET-577, waiting on approve) and cuts frames through the existing /api/v1/frame-extraction; the vision call stays here. Until JET-577 ships, a reference read ends 'failed' and test scoring returns the error; proposals and versions work. scripts/rnd/analyzeVideo.ts left as it was (dev-only).
2026-12-18T14:57:18+05:30 aquib N: Committed 871131d. Live check against local video-processing (JET-577, 808ec52): analyzeVideoUrlV1 on a finished render returned measured + grammar + suggested in ~19s, no ffmpeg in Node. api-admin.md Director studio notes the source.
2026-12-18T14:57:31+05:30 aquib N: status: approved -> in_progress
2026-12-18T14:58:00+05:30 aquib N: status: in_progress -> review — built and committed; test steps filled
