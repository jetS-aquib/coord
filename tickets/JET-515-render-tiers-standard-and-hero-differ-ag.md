---
id: JET-515
title: Render tiers: standard and hero differ again; retake prompts say what should happen, not the defect
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-07T17:06:11+05:30
updated: 2026-12-07T17:21:09+05:30
decisions: D-124
---

## Request

Hero renders look no better than standard, sometimes worse. Make the tiers actually differ and stop retakes from bringing back the defect they were meant to fix.

## Understanding

1) clipQa should keep running on every tier (its checks are the useful part) but should no longer set the budget; the tier decides it again: demo 0, standard 1 in 5 (D-018/D-084), hero 1 in 2. Assumption: dropping standard back to a fifth is acceptable even though it currently gets half; that is a quality cut for standard in exchange for a real gap to hero and a correct estimate. 2) estimateCostV1 already prices from the tier's own budget, so once 1) lands the estimate shown to the user is correct again (today standard's ceiling is understated). 3) The drift retake's correction (renderOrchestratorV1.ts ~3616) should be rewritten into positive instructions describing the intended shot, via one cheap LLM call, falling back to today's text if that call fails. Assumption: the seam retake path's correction gets the same treatment if it also quotes failures. 4) No model, price or contract change here; the app sees nothing new.

## Plan

1. rerenderBudgetV1: drop the clipQa max(); return the tier's own budget.
2. Test: budget per tier with clipQa on and off (standard = ceil(n/5), hero = ceil(n/2), demo = 0).
3. Add positiveCorrectionV1(clip, failures): one LOW-thinking text call that rewrites failures into what the shot should show; fallback to the current sentence list.
4. Use it in checkInsideClipV1's retake (and the seam retake if it quotes failures).
5. Test: fallback path returns today's text when the call throws.
6. Render one song on standard and hero; check the logs show different budgets (re-render budget line) and the retake prompts carry no defect wording.

## Reason

With flags.render.clipQa on (the default), clipCheckOnV1 runs clip QA on every tier and rerenderBudgetV1 raises any tier with retakes to ceil(n/2), so standard and hero run the identical pipeline: same checks, same budget, same model (omni), same price (tierMultiplier 1/1/1). Separately, the retake prompt appends the QA failure sentences ('walks backwards', 'a hand with no owner'), and video models tend to draw what the prompt names.

## Related files

src/services/render/renderOrchestratorV1.ts, src/services/render/clipCheckV1.ts, src/services/render/renderCostV1.ts (verify only)

## Acceptance criteria

Standard and hero log different re-render caps on the same song; /estimate standard ceiling matches what a standard render can actually spend; no retake prompt contains a QA failure sentence verbatim; demo unchanged.

## Test steps

1. `POST /api/music-videos/estimate` with a 3-minute song: standard's ceiling is now clearly below hero's (standard prices a fifth of the shots as retakes, hero half).
2. Render the same short song on standard. In the backend log, the `re-render budget:` line shows a cap of ceil(shots/5), e.g. `…/7` for 31 shots, not `…/16`.
3. On that render, find a `re-rendering for drift` line, then read that clip's `sentPrompt` in `GET /api/admin/renders/<jobId>` (`plan.clips[i]`): the end says `KEEP THIS TAKE ON THE SHOT — it must show:` followed by positive instructions, and doesn't repeat the QA failure sentence from the `drifted:` log line.
4. Render on demo: no retakes, same as before.

## Thread
2026-12-07T17:06:11+05:30 aquib N: created ticket, status: - -> open
2026-12-07T17:10:31+05:30 aquib N: status: open -> approved
2026-12-07T17:14:41+05:30 aquib N: linked decision D-124 (Hero tier = best of 2 takes per shot, stricter clip QA, up to 3 attempts; tiers own their retake budget again)
2026-12-07T17:21:04+05:30 aquib N: Built. rerenderBudgetV1 returns the tier's own budget (clip QA still runs on all tiers). Drift retakes now go through positiveCorrectionV1 (render.edits step, LOW thinking), falling back to the old quoted text. The seam retake never quoted failures, so it is unchanged. Also fixed: revertTakeV1 now restores status 'done' when it puts back a good take, so a retake whose generation fails can no longer leave a finished shot blocking the render at the completeness gate. Standard's retake cap drops from half the song to a fifth, as planned.
2026-12-07T17:21:09+05:30 aquib N: status: approved -> in_progress
2026-12-07T17:21:09+05:30 aquib N: status: in_progress -> review — Code done, tests pass; ready for the test steps
