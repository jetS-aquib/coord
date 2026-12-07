---
id: JET-491
title: [After App Store release] BytePlus clip adapter: Seedance renderable in the v1 pipeline
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T17:20:27+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-116
closed: 2026-12-07
---

## Request

Onboard Seedance as a v1 clip model, behind the catalog. Deprioritised: start only after the App Store release (planned 2026-12-02). Ships as a backend deploy, no app release.

## Understanding

Moves the clip step off Google-only, which was the standing constraint, now lifted by aquib N for after the release. Assumes BytePlus credentials (BYTEPLUS_API_KEY) are already on staging and prod, since v0 uses them. Assumes Seedance clips are start-frame only (no end frame), which JET-490 planning already handles. Out of scope: the seam threshold and pinning-prompt tuning, which need paid R&D renders and are the follow-up request.

## Plan

1. byteplus ClipAdapterV1 in omniVideoService.ts (or its own file): start = create task via byteplusService (prompt, start frame, duration, aspect), status = poll the task; download the result URL instead of inline base64.
2. Register it in CLIP_ADAPTERS_V1 and ADAPTERS_BY_KIND_V1.video; the seed's Seedance rows become valid for render.clip.
3. Remove the Omni-only guard in startRenderV1; refuse only models with no adapter.
4. Map BytePlus refusal and error text to isPolicyRejectionV1 and failureCauseV1.
5. The task id is stored on clips[i].operationId, so restart re-attach (JET-489) works for it too.
6. Tests: adapter start/status/re-attach with a mocked API; render start accepts seedance only when the catalog allows it.

## Reason

Only the Omni (google-interactions) clip adapter exists. Seedance works only on the legacy v0 endpoints. The catalog validator refuses it for render.clip and startRenderV1 refuses any non-Omni clip model.

## Related files

src/services/ai/omniVideoService.ts, src/services/byteplusService.ts, src/services/models/catalogSeedV1.ts, src/services/render/renderOrchestratorV1.ts

## Acceptance criteria

With seedance-1-5-pro allowed for render.clip in a live catalog, an admin render with modelKey seedance-1-5-pro films every clip on BytePlus, start-pinned, and stitches. Omni renders are unchanged. Killing the server mid-clip re-attaches to the same BytePlus task.

## Test steps

1. `npx vitest run src/services/ai/omniClipAdapter.test.ts src/services/models/catalogV1.test.ts src/services/render/renderV1.test.ts`: all pass. They cover submit, poll, download, refusal, re-attach, the catalog key check, and no closing stills for Seedance.
2. With today's catalog, render a song. It films on Omni exactly as before, and `render.clip` allowed is still only `omni`.
3. On a server with `BYTEPLUS_API_KEY` set, save and make live a catalog that adds `seedance-1-5-pro` to `render.clip` allowed. As an admin, render a short song with `modelKey: "seedance-1-5-pro"` (PAID: about $0.05/s of video). Every clip films on BytePlus (`[Seedance]` in the log), starting on its still, with no closing stills drawn. The song stitches.
4. During that render, kill the server while a clip shows `operationId` (`cgt-…`), then restart. The log says `re-attaching to cgt-…` and no second task is submitted for that clip.
5. Remove `BYTEPLUS_API_KEY` and make that catalog live again: it is refused with `"seedance-1-5-pro" needs BYTEPLUS_API_KEY`.

## Thread
2026-12-01T17:20:27+05:30 aquib N: created ticket, status: - -> open
2026-12-01T17:20:35+05:30 aquib N: linked decision D-116 (Seedance (BytePlus) clips onboarded after the App Store release, as a backend-only deploy)
2026-12-02T14:53:59+05:30 aquib N: status: open -> approved
2026-12-02T15:02:25+05:30 aquib N: Built. byteplus ClipAdapterV1 (omniVideoService.ts): submit with start frame (no ratio, as v0 found) or ratio for text-only, whole seconds, 720p; polls GET task every 10s (429/5xx = still pending); downloads the result URL. Sensitive/Privacy/Copyright/RiskControl codes are refusals. The whole Seedance generation holds a video-lane slot. Render start now refuses only clip models with no adapter. The built-in catalog still allows Google models only (D-116); Seedance is offered only once a published catalog allows it. Start-only models: no closing stills drawn, no end pin, and the seam is scored on the opening frame only (otherwise every Seedance clip would score high and be re-rendered). Not run live: one Seedance clip costs money; that is Test step 3.
2026-12-02T15:02:25+05:30 aquib N: status: approved -> in_progress
2026-12-02T15:02:25+05:30 aquib N: status: in_progress -> review — Built, not committed; Test steps filled
2026-12-02T15:09:47+05:30 aquib N: 2026-12-02: the adapter's tests now run against seedance-2-5 (dreamina-seedance-2-5-260628); 1.5 Pro left the v1 registry because its endpoint is closed on our account. No adapter change.
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
