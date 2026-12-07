---
id: JET-488
title: Settings > Advanced > AI models: pick text, still look and clip model
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: done
created: 2026-12-01T12:29:06+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-115
closed: 2026-12-07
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

music-jetkreate-mobile: src/lib/models.ts, src/app/(app)/models.tsx, src/app/(app)/settings.tsx, src/app/(app)/_layout.tsx, src/app/(create)/ready.tsx

## Acceptance criteria

Flag off: no screen. Flag on: pick a clip model, render, and the admin render detail shows that model.

## Test steps

1. With `advanced-models` off for your user, open Settings. There is no Advanced section.
2. Turn `advanced-models` on for that user in PostHog, leave Settings and come back. Advanced > AI models shows. Open it: three groups (Stills, Video, Writing), each with Automatic selected and the model Automatic uses under it. Unavailable models are dimmed with the reason.
3. Pick a Video model. It saves at once (kill the app and reopen: still picked). Start a new song; the Ready screen shows "Video: <model> · change in Settings" under Quality.
4. Film it. The admin render detail's modelSnapshot shows that clip model with reason `user`.
5. Switch that model off in admin, then pick it again on AI models (or another just switched off): the app says it became unavailable and reloads the list; nothing is saved. A saved pick that was switched off shows "<model> is not available right now, so Automatic is used".

## Thread
2026-12-01T12:29:06+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:29:20+05:30 aquib N: linked decision D-115 (Users pick models only in an opt-in Advanced section with three slots; tiers remain the default)
2026-12-01T14:43:19+05:30 aquib N: status: open -> approved
2026-12-01T15:04:19+05:30 aquib N: Deviation from plan step 3: the render does NOT send models. Per the contract, an absent models field applies the person's saved picks (only those still available), so the Ready line shows effective picks, which is exactly what the server uses, and the render never hits a 409. The 409 refetch-and-ask-again lives on the AI models screen's save instead. The Advanced row is gated on the server's advanced field (it evaluates advanced-models), not a client PostHog read.
2026-12-01T15:04:22+05:30 aquib N: status: approved -> in_progress
2026-12-01T15:04:22+05:30 aquib N: status: in_progress -> review — Built in mobile, not committed; Test steps filled
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
