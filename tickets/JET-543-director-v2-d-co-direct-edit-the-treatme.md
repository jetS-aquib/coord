---
id: JET-543
title: Director v2 D: co-direct - edit the treatment and talk to the director before filming
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-15T13:21:28+05:30
updated: 2026-12-15T17:27:21+05:30
decisions: D-134, D-135
---

## Request

Users who want to should be able to work with the director to plan and finalise the story before filming.

## Understanding

New endpoints only, inside the existing review state (no new plan status; JET-539 showed unknown states break clients). GET/PATCH /render/:jobId/treatment edits logline, beats, places, wardrobe and re-plans only changed sections, showing credits first. POST /render/:jobId/director/messages is a chat that returns a proposal (diff + credits) applied through the existing edits/:id/apply and undo. Both optional; Film now unchanged. One availability flag (coDirect). Builds on JET-541 song map fields.

## Plan

1. Treatment read/patch with dry-run + apply via the edits pattern.
2. Partial re-plan of changed sections only.
3. Director messages endpoint: history on the plan (capped), proposal output reusing edit proposals.
4. Contract, iris proxy allowlist paths listed for the iris request.
5. Tests: patch one beat re-plans only that section; undo restores.

## Reason

Today the call sheet allows cast lock/regenerate, shot regenerate and one-turn edits; the treatment (story) cannot be edited and there is no conversation.

## Related files

src/modules/musicVideo/*, src/services/render/editsV1 (existing edits code), renderOrchestratorV1.ts, contract music-videos

## Acceptance criteria

Edit a chorus beat: proposal shows diff and credits; apply changes only that section's shots; undo restores; old clients unaffected.

## Test steps

—

## Thread
2026-12-15T13:21:28+05:30 aquib N: created ticket, status: - -> open
2026-12-15T13:22:00+05:30 aquib N: linked decision D-134 (Feature flags only gate user-facing availability; quality and prompt fixes ship directly)
2026-12-15T13:22:00+05:30 aquib N: linked decision D-135 (Director v2 stays on /api/v1: references are Elements, co-directing lives inside the review state)
2026-12-15T17:27:21+05:30 aquib N: status: open -> approved
2026-12-15T17:42:25+05:30 aquib N: Built, uncommitted. GET/PATCH render/:jobId/treatment and GET/POST render/:jobId/director/messages, flag render.coDirect. A story change is an edit (kind treatment): dry run with credits, only changed sections re-planned (locked shots kept), applied/undone via the existing edits apply/undo; undo puts the story back too; only the newest story change is undoable; a proposal against an older story is refused. No new plan status. Tests: coDirectV1.test.ts.
2026-12-18T13:07:13+05:30 aquib N: Committed in c689f11 (JET-541/542/543), flag coDirect on, tests coDirectV1.test.ts. Ready for done.
