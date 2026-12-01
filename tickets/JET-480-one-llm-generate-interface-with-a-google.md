---
id: JET-480
title: One llm.generate() interface with a Google adapter; move render text steps onto it
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-01T12:28:55+05:30
updated: 2026-12-01T12:52:41+05:30
decisions: 
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 2a. Remove @google/genai shapes (Type schemas, thinkingConfig, candidates[0] parsing, googleSearch) from callers while staying Google-only. Google adapter wraps the existing shared.ts Proxy so callGate/logging/billing are untouched.

## Plan

1. src/services/models/llm.ts + adapters/googleGenai.ts: parts, JSON schema (from Zod), thinking, web_search, usage.
2. Migrate songContext, cast, script, treatment, shotList, safety, brief, specialRequest, edits, publish one by one.
3. Schema round-trip test per step; evalPlans.ts on 3 songs before/after.

## Reason

—

## Related files

—

## Acceptance criteria

No render step imports @google/genai; planScoreV1 within noise on 3 songs; costs per render unchanged.

## Test steps

—

## Thread
2026-12-01T12:28:55+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:52:41+05:30 aquib N: status: open -> approved
