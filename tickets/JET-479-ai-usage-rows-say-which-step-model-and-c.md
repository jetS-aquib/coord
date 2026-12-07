---
id: JET-479
title: AI usage rows say which step, model and catalog version: GenerationLog + PostHog props, failures and latency
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T12:28:53+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: 
closed: 2026-12-07
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 1b. Per-model and per-step cost/latency/error is needed before anyone can compare models. Depends on the resolver request.

## Plan

1. GenerationLog gains step, modelId, catalogVersion, durationMs, fallbackFrom; failed calls also write a row.
2. $ai_generation gets real $ai_provider, step, catalog_version, render_id.
3. Drop dbLogger.MODEL_PROVIDER_MAP in favour of the resolved model's adapter.

## Reason

—

## Related files

—

## Acceptance criteria

A render produces one GenerationLog row per AI call with step+modelId+durationMs; a forced provider error appears as a failed row; PostHog events carry step and catalog_version.

## Test steps

1. After a render, `db.generationlogs.find({jobId: '<id>'})`: every row has `step`, `modelId` and `durationMs` (clip rows: step `render.clip`, modelId `omni`).
2. Force a provider error (for example, a bad GEMINI_API_KEY on a local server) and call any AI route. A row with `status: 'failed'`, `errorMessage` and `durationMs` appears, and no credits are charged.
3. In PostHog, `$ai_generation` events carry `step`, `model_id`, `catalog_version` and `render_id`, and `$ai_provider` is the real provider.
4. A Seedream or Seedance legacy call still logs `provider: byteplus`.

## Thread
2026-12-01T12:28:53+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:39:48+05:30 aquib N: status: open -> approved
2026-12-01T12:50:17+05:30 aquib N: Built. GenerationLog gains step, modelId, catalogVersion and fallbackFrom (fallbackFrom stays empty until fallbacks exist), plus an index. durationMs is now written for token calls. dbLogger's MODEL_PROVIDER_MAP is deleted; the provider comes from the catalog row or the same string match as before. Failed generateContent and interactions.create calls write status:failed rows (userId service_account outside a request; never billed). $ai_generation carries step, model_id, catalog_version, render_id and the real $ai_provider.
2026-12-01T12:50:18+05:30 aquib N: status: approved -> in_progress
2026-12-01T12:50:18+05:30 aquib N: status: in_progress -> review — built; see the BUILT note and Test steps
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
