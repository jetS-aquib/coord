---
id: JET-516
title: Hero tier, made real: best of 2 takes per shot, stricter checks, up to 3 attempts, priced above standard
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-07T17:06:29+05:30
updated: 2026-12-07T17:21:09+05:30
decisions: D-124
---

## Request

Make hero buy a visibly better video than standard, not just a bigger retake budget.

## Understanding

1) Hero renders 2 takes of every shot in parallel (same prompt, different seeds/requests), then one vision call is shown both takes' QA frames side by side and asked which breaks fewer of the existing QA rules (same CLIP_QA_ASKS_V1 + people/location). The winner is kept; the loser is kept as a take (takesV1) so it can be swapped by hand. Seam score is a tie-breaker. 2) Hero's check counts a clip as failed only when two reads agree, and acts on anatomy too. 3) Hero allows up to 3 attempts per shot; the kept take is the best combined score (seam + QA), not just newer-vs-previous. 4) Price: clip spend roughly doubles on hero, so tierMultiplier.hero (billing config, PostHog/admin, not code) must go above 1. Assumption: you set the number; I will propose one from measured cost, and the estimate's floor/ceiling for hero must reflect 2x clips. 5) Model: hero keeps omni. The catalog already lets policy.tiers.hero['render.clip'] name a different model with no code change; nothing stronger on Google is onboarded today and Seedance 2.5 is BytePlus/preview, so that switch is out of scope here. 6) Hero only; demo and standard unchanged. Needs a decision record (cost/quality tradeoff, new hero definition). Depends on JET-515.

## Plan

1. Decision record: what hero buys, its cost multiple, why best-of-2 over retake-only.
2. RENDER_TIERS_V1.hero: add takesPerShot: 2, strictCheck: true, maxAttempts: 3 (demo/standard keep 1/false/2).
3. renderClipsV1: for takesPerShot > 1 render takes in parallel under the existing video slot; pickBetterTakeV1(a, b) = one pairwise vision call on both QA frame sets, seam as tie-break; store the loser in takes.
4. checkClipV1 on strictCheck: two reads, fail only on agreement; include anatomy in worthRerenderingV1 for hero.
5. Keep-or-revert across up to maxAttempts by best combined score.
6. renderCostV1/estimateCostV1: hero floor counts 2x clips; reservation (reserveRenderV1) holds enough credits.
7. Tests: pair picker parsing + fallback (vision fails -> keep the take with the better seam), strict-agreement rule, budget/attempt caps, hero estimate.
8. Blind A/B: same 3-4 songs on standard and hero; compare clipCheck fail rates in the admin render view and watch them side by side.

## Reason

After JET-515 hero differs from standard only in retake budget. Retakes repair a bad shot after the fact with one noisy yes/no vision read deciding keep-or-revert (anatomy ignored because it fired on 2 of 4 good clips; frame gate has invented 'wrong people'), and MAX_CLIP_ATTEMPTS = 2. Choosing between two takes is far more reliable than judging one in isolation, and avoids correction prompts entirely.

## Related files

src/config/videoModelsV1.ts, src/services/render/renderOrchestratorV1.ts, src/services/render/clipCheckV1.ts, src/services/render/frameGateV1.ts, src/services/render/takesV1.ts, src/services/render/renderCostV1.ts, src/modules/billing/chargingV1.ts

## Acceptance criteria

On the same 3-4 songs, hero has measurably fewer QA fails per clip than standard and is preferred in a blind side-by-side; hero estimate and charge reflect the extra takes; standard and demo renders are byte-for-byte the same pipeline as after JET-515; a vision failure never blocks a render (falls back to seam).

## Test steps

1. `POST /api/music-videos/estimate`: hero's floor is about twice standard's on the clip line (both takes are billed).
2. Render one short song on hero. The backend log shows a `filmed twice, kept take A|B (vision|seam|default)` line for every shot, and the `re-render budget:` line ends with `N shot(s) filmed twice and the better take kept`.
3. In `GET /api/admin/renders/<jobId>`, every `plan.clips[i]` has `pairPick` set (`by`, `kept`, `other` = the losing take's URL). Open a couple of `other` URLs next to the kept clip and check the kept one is no worse.
4. Render the same song on standard: no `filmed twice` lines and no `pairPick`. The pipeline is exactly as after JET-515.
5. Blind A/B: 3–4 songs, standard and hero each, shuffled. Watch them without knowing which is which and note which you prefer. Hero should win most of them and show fewer `drifted:` lines per clip.

—

## Thread
2026-12-07T17:06:29+05:30 aquib N: created ticket, status: - -> open
2026-12-07T17:10:34+05:30 aquib N: status: open -> approved
2026-12-07T17:14:41+05:30 aquib N: linked decision D-124 (Hero tier = best of 2 takes per shot, stricter clip QA, up to 3 attempts; tiers own their retake budget again)
2026-12-07T17:21:04+05:30 aquib N: Built, with one change from the plan: the losing take is kept as clip.pairPick.other, not as a takesV1 take, because takes are edit/undo history and would show up as an undoable edit. Hero's retakes are also kept or reverted by the same side-by-side picker, falling back to the fail count. Take B is filmed on plan.seed+1 when a seed is pinned (every clip shares plan.seed). Not done in code, still yours: tierMultiplier.hero in the billing config is still 1. With freeReshoots on, the losing take is billed as a reshoot and so is free to the user, which means hero currently costs the user what standard does while costing us about 2x on clips.
2026-12-07T17:21:09+05:30 aquib N: status: approved -> in_progress
2026-12-07T17:21:09+05:30 aquib N: status: in_progress -> review — Code done, tests pass; needs the blind A/B and a tierMultiplier.hero decision
