---
id: JET-491
title: [After App Store release] BytePlus clip adapter: Seedance renderable in the v1 pipeline
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-01T17:20:27+05:30
updated: 2026-12-02T14:53:59+05:30
decisions: D-116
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

—

## Thread
2026-12-01T17:20:27+05:30 aquib N: created ticket, status: - -> open
2026-12-01T17:20:35+05:30 aquib N: linked decision D-116 (Seedance (BytePlus) clips onboarded after the App Store release, as a backend-only deploy)
2026-12-02T14:53:59+05:30 aquib N: status: open -> approved
