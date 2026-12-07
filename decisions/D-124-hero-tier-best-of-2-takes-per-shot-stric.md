---
id: D-124
title: Hero tier = best of 2 takes per shot, stricter clip QA, up to 3 attempts; tiers own their retake budget again
date: 2026-12-07
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-515, JET-516
---

## Context

With flags.render.clipQa on, standard and hero ran the identical pipeline (same checks, budget ceil(n/2), model, price). A hero render watched side by side with a standard one looked no better and hallucinated more. Retakes repaired shots after the fact, with a prompt quoting the defect and one noisy yes/no vision read deciding keep-or-revert.

## Options considered

A) Bigger retake budget only (what hero was). B) Better clip model for hero: none stronger on Google is onboarded; Seedance 2.5 is BytePlus and preview. C) Best of 2 takes per shot chosen by a pairwise vision call, plus stricter QA (two reads must agree, anatomy acted on) and a third attempt.

## Decision

C. Hero films 2 takes of every shot in parallel (take 2 on plan.seed+1 when a seed is pinned), a side-by-side vision call keeps the better, seam score breaks a tie, the first take is kept when neither can decide. Hero's clip QA fails a clip only when two reads agree and re-shoots on anatomy too; hero retakes are kept or reverted by the same pairwise call; maxAttempts 3. Every tier's retake budget is its own again (demo 0, standard 1/5, hero 1/2); clip QA still runs on all tiers. Retake prompts describe what to film, not the defect. The loser's URL is kept on clip.pairPick, not as an undo take.

## Reason

Choosing between two options is far more reliable for a vision model than an absolute yes/no, and a parallel second take never carries a correction prompt. B stays available with no code change via policy.tiers.hero in the models catalog.

## Consequences

Hero clip spend is about 2x standard plus retakes; the estimate and the credit reservation count the second take. tierMultiplier.hero (billing config) is still 1 and must be set by a person; with freeReshoots on, the losing take is billed as a reshoot and so is free to the user. Standard loses its QA-raised budget (half the song back to a fifth).
