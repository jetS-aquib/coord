---
id: JET-480
title: One llm.generate() interface with a Google adapter; move render text steps onto it
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T12:28:55+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: 
closed: 2026-12-07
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

1. `npx vitest run src/services/models`: all pass. `llm.test.ts` checks the exact request sent to Google (parts, thinking, schema, search, sampling).
2. `grep -rn "generateContent(\|@google/genai\|from '../ai/shared'" src/services/render`: no render step calls Google directly.
3. Run `scripts/rnd/evalPlans.ts` on 3 songs on this build and on the build before it: planScoreV1 is within noise. It costs real Gemini calls, so it has not been run yet.
4. Render one song end to end on staging. Every step works, GenerationLog rows keep the same fn names and models, and the cost per render is unchanged.

## Thread
2026-12-01T12:28:55+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:52:41+05:30 aquib N: status: open -> approved
2026-12-01T13:01:19+05:30 aquib N: Built. src/services/models/llm.ts: generateV1({step, fn, parts, schema, json, thinking, webSearch, temperature, maxOutputTokens, modelKey, jobType}) returns {text, model, usage, finishReason}. The Google adapter goes through the shared client (gate, timeouts, failure rows unchanged), maps JSON Schema to Gemini's upper-case types and sends contents {parts} exactly as before. All 10 render text steps, the frame gate and clip QA, storyboard and cast are moved; none imports the Google SDK. generateV1 logs usage itself under the same fn names. Not run: evalPlans on 3 songs (costs real calls), in Test steps.
2026-12-01T13:01:20+05:30 aquib N: status: approved -> in_progress
2026-12-01T13:01:20+05:30 aquib N: status: in_progress -> review — built; see the BUILT note and Test steps
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
