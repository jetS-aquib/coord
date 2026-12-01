---
id: JET-488
title: Settings > Advanced > AI models: pick text, still look and clip model
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: approved
created: 2026-12-01T12:29:06+05:30
updated: 2026-12-01T14:43:19+05:30
decisions: D-115
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 5b. Behind PostHog flag advanced-models (+ plan). Default is Automatic; the Ready screen shows the chosen look/clip model. OTA-shippable. Depends on the backend models API.

## Plan

1. Screen listing slots from GET /api/v1/models, with unavailable reasons.
2. Save via PUT /api/v1/me/model-preferences.
3. Pass models on render; on 409 refetch and ask again.

## Reason

—

## Related files

—

## Acceptance criteria

Flag off: no screen. Flag on: pick a clip model, render, and the admin render detail shows that model.

## Test steps

—

## Thread
2026-12-01T12:29:06+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-115 (Users pick models only in an opt-in Advanced section with three slots; tiers remain the default)
2026-12-01T14:43:19+05:30 aquib N: status: open -> approved
