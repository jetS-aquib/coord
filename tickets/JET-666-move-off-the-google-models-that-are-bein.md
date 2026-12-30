---
id: JET-666
title: Move off the Google models that are being switched off
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-30T13:08:32+05:30
updated: 2026-12-30T13:36:42+05:30
decisions: 
---

## Request

Replace the voice, text and image models Google is retiring, before their dates.

## Understanding

From Google's deprecations page, read 30 December 2026; dates are the earliest possible. (a) gemini-2.5-flash-preview-tts and gemini-2.5-pro-preview-tts, 30 January 2027: these are our only two voiceover models (AUDIO_MODEL_MAP), so voiceovers stop. Replacements: gemini-3.8-flash-tts or gemini-3.8-flash-lite-tts. (b) gemini-3-pro-preview is already shut down but is still key pro-3 and active in the catalog; replacement gemini-3.1-pro-preview. (c) gemini-2.5-flash-image, 15 March 2027, still behind key nano-banana; replacement gemini-3.1-flash-lite-image. (d) gemini-3.1-flash-lite, 7 May 2027, key flash-3.1; replacement gemini-3.5-flash-lite. No date yet: gemini-3-flash-preview (all our photo and clip readings except Decisions), so it stays and is only noted. Not checked: whether the new voice models take the same request, and how their voices sound. The apps and saved settings send our keys, so every key keeps working and only the model behind it changes.

## Plan

1. Try both new voice models with today's voices and settings; the dev listens to two or three samples. 2. Point the four groups of keys at the replacements, with prices. 3. A test that fails when a model in our maps is on a short list of retired ones with their dates. 4. Local catalog version; staging needs its own yes and must be live before 30 January 2027.

## Reason

Staging is also production and Apple's review server. Voiceovers would stop there on 30 January 2027.

## Related files

src/config/aiModels.ts, src/services/ai/audioService.ts, src/services/ai/thumbnails.ts, src/utils/tokenLogger.ts, src/services/ai/modelHygiene.test.ts

## Acceptance criteria

A voiceover, a thumbnail and a call with each text key work on the new models. No model in our maps has a shutdown date in the next three months. Old keys and saved settings still work, and mobileBuild19.contract.test.ts passes untouched.

## Test steps

1. Restart the backend on 5006 and make a voiceover: you should hear only the script, not our instructions.
2. Make a two-person voiceover: two voices, no names read out.
3. Make a picture with nano-banana at 2K: it comes back (about 1376x768).
4. Before 30 January 2027: deploy to staging, then make the same model list change there (local version 5), each with its own yes. Repeat steps 1 to 3 on staging.

## Thread
2026-12-30T13:08:32+05:30 aquib N: created ticket, status: - -> open
2026-12-30T13:12:18+05:30 aquib N: status: open -> approved
2026-12-30T13:22:34+05:30 aquib N: status: approved -> in_progress
2026-12-30T13:34:54+05:30 aquib N: Built, not committed. All old keys kept. The new voices read our instructions aloud and refuse the old two-speaker request, so speech now goes through a new small file, speechV1.ts. The new picture model refuses 2K, so we ask 1K (2K really gave 1344x768 before). Local catalog version 5 is live. Waiting: the dev picks a voice model by ear, then commit, then staging before 30 January 2027.
2026-12-30T13:36:42+05:30 aquib N: status: in_progress -> review
