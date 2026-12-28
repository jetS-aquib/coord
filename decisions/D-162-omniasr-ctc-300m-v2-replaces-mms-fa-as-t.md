---
id: D-162
title: omniASR CTC 300M v2 replaces MMS_FA as the forced aligner
date: 2026-12-28
status: active
superseded_by: 
repos: video-processing-backend
tickets: JET-628
---

## Context

MMS_FA's weights are CC-BY-NC 4.0, so they cannot be used for paying users (noted in D-160).

## Options considered

Keep MMS_FA for internal testing; Vakyansh Hindi (MIT); the MIT English wav2vec2; Gemini asked for times; omniASR (Apache-2.0)

## Decision

omniASR everywhere aligner.py is used; MMS_FA is gone from the code. Weights pinned to a commit and a sha256. It needs each language in its own script, so one gemini-3.6-flash text call writes Roman-typed words in one script per song first; if that fails the endpoint answers 502 and caches nothing.

## Reason

The dev said yes on 2026-12-28. On 5 songs it placed as many or more lines right than MMS_FA on four, and 2 points fewer on Oye Hoye. Its licence allows commercial use.

## Consequences

1.3 GB download on first use; about 3.5 GB peak on a Mac. Sure cut-offs are new (line 0.01, word 0.005) and too strict for Punjabi: Yaar Rus Jave has 9% sure though 67 of 67 comparable words sat where MMS_FA put them. Tune once JET-270 songs are checked. The endpoint now needs GEMINI_API_KEY. The JET-323 switch (off) uses the new model too and must be measured again before it is turned on.
