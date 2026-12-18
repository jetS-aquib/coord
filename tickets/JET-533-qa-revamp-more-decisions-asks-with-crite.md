---
id: JET-533
title: QA revamp: more Decisions asks with criteria, cross-shot continuity, per-tier cuts and budgets, QA/reshoot cost measured with a charge switch
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-11T17:55:03+05:30
updated: 2026-12-18T13:15:55+05:30
decisions: D-134, D-142, D-143
---

## Request

Stricter QA so finished renders stop shipping AI-slop defects: wrong character scale, continuity breaks between shots, background changing mid-shot, head turning 180/360, bad hand/object contact, and the rest of a 65-mode taxonomy from community complaints and benchmarks. Measure QA and reshoot cost; charging stays configurable.

## Understanding

Phases 0,1,2,4,5,6 of the approved plan (~/.claude/plans/the-quality-checks-that-vast-emerson.md). Assumptions: (a) Decisions stays the default reader; flash prompt is rendered from the same registry. (b) QA checks stay charged by default (chargeQaChecks=true) and reshoots stay free (existing freeReshoots=true) — both live billing settings, frozen per render. (c) Reshoot budget/attempts/takes per tier move into billing settings with today's values as defaults, so nothing changes until someone publishes new values. (d) Cross-shot check only compares adjacent clips in the same location; intended location/wardrobe changes are skipped. (e) Continuity fails reshoot the later clip; when budget is spent the clip is kept (a jump beats a hole). (f) New asks/cuts ship behind flags and are tuned against a hand-labelled set before default-on. (g) Pixel checks (freeze, motion, faces, head yaw) are a separate request to video-processing-backend.

## Plan

1. docs/strategic-audit/17-qa-hallucination-taxonomy.md: 65 failure modes -> detector, severity, preventable.
2. scripts/rnd/qaEval.ts: old vs new question set on recent clips, CSV for labelling, per-kind precision/recall; QaVerdict collection (one row per check, TTL 90d).
3. qaRegistryV1: kinds become data {ask, criteria, severity, cut per tier}; asksOfV1/DECISION_CRITERIA_V1/flash prompt read from it; fill 5 missing criteria.
4. New clip asks: headTwisted always, backgroundChanges, objectsAppear, gripWrong, structureWarps, faceBroken, unrequestedCut; stills gain faceBroken + scale anchor. 8 frames + first/last; location plate shown to clip QA. Behind render-qa-v2.
5. continuityV1.checkNeighboursV1: adjacent same-scene pairs, one Decisions call, samePeople/Wardrobe/Place/scale/lighting; reshoot later clip via positiveCorrectionV1. Step render.continuity. Behind render-continuity.
6. Severity drives action (severe reshoot/drop, major reshoot-if-budget, minor record). qa.tiers.{demo,standard,hero} budgets in settingsSchemaV1, frozen at reserve. Persist qaSummary on the plan.
7. GenerationLog metadata clipIndex/attempt/reason; chargeQaChecks in settings + renderChargeV1 (qaCredits, no double multiplier); settle writes qaCostUsd/reshootCostUsd/reshootsByReason; admin render detail + /costs groupBy=reason; renderCostV1 qa line.
8. Preventive shot-prompt clauses behind render-shot-craft.
9. Tests + decision record.

## Reason

Today clip QA sees 6 mid-clip frames only, never compares neighbouring clips, asks head-twist only on spin shots, never asks background change / objects appearing / grip / warping, 5 asks have no Decisions criteria, one global 0.5 cut, hero lost its two-read agreement, and reshoot cost can't be joined to a clip or reason.

## Related files

src/services/render/{qaRegistryV1,clipQaV1,clipCheckV1,frameGateV1,continuityV1,renderOrchestratorV1,renderCostV1}.ts, src/modules/billing/{billingConfigV1,chargingV1,seedBillingV1,costsV1}.ts, src/config/{flags,videoModelsV1}.ts, src/models/{QaVerdict,RenderPlanV1}.ts, src/routes/admin.ts, scripts/rnd/qaEval.ts, docs/strategic-audit/17-*.md

## Acceptance criteria

Labelled eval: new set catches >= old per kind, false reshoots on clean clips <= 10%. Flag-on render of the same song visibly fewer of the five reported defects. Render detail shows QA and reshoot cost by reason. chargeQaChecks and tier budgets change the next render without a deploy.

## Test steps

—

## Thread
2026-12-11T17:55:03+05:30 aquib N: created ticket, status: - -> open
2026-12-15T13:21:47+05:30 aquib N: Revision from Director v2 (Phase E), plus the dev's new rule: flags only for user-facing availability. So: drop render-qa-v2 / render-continuity as flags - new checks just run. Add: (1) keep rejected takes: clip.rejectedTakes[] {url, stillUrl, reason, rule, severity, at} and the same for stills, in the project's GCS folder, removed with the project; (2) GET /render/:jobId/quality: catches with before/after URLs and a plain sentence per reason ('her arm bent the wrong way, so we filmed it again'), no scores; one availability flag qaShowcase for exposing it; (3) new checks: face vs uploaded reference (JET-534 note), same person across shots, cliche/repetition check on the treatment; (4) a golden set of ~20 labelled renders, one per configured hallucination; a check counts as working at >= 90% caught on its own set. I will rewrite Understanding and Plan in place once you confirm this belongs in JET-533 rather than a new request.
2026-12-15T13:22:00+05:30 aquib N: linked decision D-134 (Feature flags only gate user-facing availability; quality and prompt fixes ship directly)
2026-12-15T17:27:25+05:30 aquib N: status: open -> approved
2026-12-15T17:42:25+05:30 aquib N: Not picked up in this round: its overlap with Director v2 (cliche check on the treatment) shipped as JET-541's self-review. Keeping rejected takes + quality endpoint is next if wanted; the registry/billing phases are independent.
2026-12-18T13:14:51+05:30 aquib N: Revised scope proposed 2026-12-18 (dev's direction: a QA tuning panel in admin with test cases). 1. QaVerdict: one row per check (jobId, target, step, model, rules version, answer, failures, asset, prompt), TTL 90d, written by frameGateV1/clipCheckV1/seamCheckV1. 2. QaCase: test cases (asset copied to our bucket, context, expected answer per failure kind, note, source). 3. qaRegistryV1 kinds become a versioned config bundle qaRules (ask, criteria, severity, redraw, cut per tier); publish/activate/rollback like configBundlesV1; TS stays seed and fallback. 4. Runs: POST /api/admin/qa/runs re-asks cases with a rules version via checkClipV1/gate code, stores precision/recall per kind, cost, time, vs active. 5. Admin API qa/verdicts (+label -> case), qa/cases, qa/rules, qa/runs; additive, requireAdmin + auditAdmin. 6. New checks (face broken, background change, objects appear, neighbour continuity) only once >=90% on their own cases. Split out: rejected takes + quality endpoint, and QA billing, as their own requests. Atlas screens filed to iris separately. Confirm and I rewrite Understanding/Plan.
2026-12-18T13:15:18+05:30 aquib N: linked decision D-142 (QA rules and directors become versioned config bundles, edited in Atlas; real places only from team-uploaded licensed photos)
2026-12-18T13:15:55+05:30 aquib N: linked decision D-143 (QA rules and directors become versioned config bundles, edited in our admin console (music-jetkreate-web); real places only from team-uploaded licensed photos)
