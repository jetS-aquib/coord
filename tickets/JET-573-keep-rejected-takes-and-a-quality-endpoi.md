---
id: JET-573
title: Keep rejected takes and a quality endpoint (split from JET-533)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-18T13:15:10+05:30
updated: 2026-12-18T14:58:00+05:30
decisions: 
---

## Request

QA throws away the takes it rejects; keep them so we can show what was caught and reshot.

## Understanding

Split from JET-533 so the QA lab can ship alone. clip.rejectedTakes[] and the same on stills {url, stillUrl, reason, kind, severity, at}, kept in the project's GCS folder and deleted with it. GET /render/:jobId/quality returns catches with before/after URLs and a plain sentence per reason, no scores, behind availability flag qaShowcase. Additive.

## Plan

1. Keep rejected takes on clips and stills (additive fields).
2. Delete them with the project.
3. GET render/:jobId/quality with plain reasons; flag qaShowcase.
4. Tests + contract.

## Reason

—

## Related files

—

## Acceptance criteria

A render with a reshot clip returns it from /quality with a before and after URL; old clients see no change.

## Test steps

1. Render any song; when QA redraws a still or retakes a clip, the plan's clip/anchor has `rejectedTakes` with the old URL and the kind.
2. `GET /api/v1/music-videos/render/:jobId/quality` lists each catch with before/after URLs and a plain sentence, oldest first.
3. Turn the `render.qaShowcase` flag off: the same request returns 404.

## Thread
2026-12-18T13:15:10+05:30 aquib N: created ticket, status: - -> open
2026-12-18T13:18:50+05:30 aquib N: status: open -> approved
2026-12-18T14:35:37+05:30 aquib N: Built, uncommitted: clips and stills keep rejectedTakes [{url, kind, reason, at}] when QA replaces them (clip drift retake kept, seam retake kept, still gate redraw kept incl. grid panel). The URLs stay on the plan, so account deletion removes them with the render (project delete removes no render files today, same as before). GET /api/music-videos/render/:jobId/quality -> {catches:[{what, index, kind, reason (plain sentence per kind), before, after, at}]} behind availability flag qaShowcase (on). Severity left out: nothing assigns one yet (same as JET-533). Contracts updated: api-music-videos (quality, rejectedTakes) and api-admin (QA lab + location library sections for JET-575).
2026-12-18T14:57:31+05:30 aquib N: status: approved -> in_progress
2026-12-18T14:58:00+05:30 aquib N: status: in_progress -> review — built and committed; test steps filled
