---
id: JET-481
title: Vision and legacy assistant calls onto llm.generate(); delete the six dead AI call sites
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T12:28:56+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: 
closed: 2026-12-07
---

## Request

—

## Understanding

Study: ~/.claude/plans/pasted-content-id-1330-system-wide-distributed-hollerith.md. Phase 2b. Frame gate, clip QA, transcribe and live /api/ai flows move to the interface; trending/optimize/thumbnail-predict/score have no live route and are deleted instead of migrated. Depends on 2a.

## Plan

1. frameGateV1.readFramesV1, clipCheckV1, transcribeAudio, describeStyleOfImage onto llm.generate with input.image/input.audio.
2. Ideas, podcasts, voiceover, enhance prompt onto step assistant.text.
3. Delete trendingService and dead thumbnail functions + their commented routes.

## Reason

—

## Related files

—

## Acceptance criteria

Frame gate verdicts unchanged on a stored render (scripts/rnd/clipQa.ts); legacy idea pipeline still works; grep shows no generateContent outside adapters.

## Test steps

1. POST `/api/ai/pipeline/start` with a topic: ideas, then the core storyboard, then the extra details come back as before.
2. POST `/api/ai/transcribe` with a short audio clip: you get the transcript.
3. Podcast: generate titles, expand one, then generate the script. Each step returns the same shape as before.
4. Generate audio with a `referenceImage`, and a video from a prompt with reference images. Both work, and GenerationLog shows `generateAudio.referenceImage` / `describeStyleOfImage` rows.
5. `grep -rn "generateContent(" src`: only image generation (thumbnails.ts, image.service.ts), TTS (audioService.ts) and the adapter (models/llm.ts) remain.

## Thread
2026-12-01T12:28:56+05:30 aquib N: created ticket, status: - -> open
2026-12-01T12:52:44+05:30 aquib N: status: open -> approved
2026-12-01T13:01:20+05:30 aquib N: Built. ideaGeneration, podcastGeneration, transcribe, voiceover, enhance prompt, visual prompts, the TTS reference-image read and describeStyleOfImage now go through generateV1 (new steps assistant.text / assistant.vision / assistant.transcribe; a person's textModel setting still applies via modelKey). Deleted, since no route reached them: generateThumbnail, generateThumbnailVariant, optimizeTitle, optimizeDescription, generateMoreTags, predictThumbnailPerformance, scoreThumbnailsBatch, trendingService, generateVeoVideo, their commented-out routes and 5 zod schemas. Left on raw generateContent by design: image generation and TTS (they get their own adapter later).
2026-12-01T13:01:20+05:30 aquib N: status: approved -> in_progress
2026-12-01T13:01:20+05:30 aquib N: status: in_progress -> review — built; see the BUILT note and Test steps
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
