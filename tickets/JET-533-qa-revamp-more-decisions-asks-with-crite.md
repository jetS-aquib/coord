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

A QA lab in our admin console: the checks get ground truth (human-labelled cases) and versioned rules, so a QA change is scored before it is activated instead of judged by eye on one render. Revised 2026-12-18, confirmed by the dev. Assumptions: (a) every check (still gate, reference-image gate, clip check, seam) writes one QaVerdict row next to the verdict it already records; writing fails soft and never touches the render. (b) The rules version is 'seed' (qaRegistryV1 + frameGateV1 constants) until a qaRules bundle is activated; the TS stays seed and fallback, so a render with no bundle behaves exactly as today. (c) qaRules reuses configBundlesV1 publish/activate/rollback, server-only, not shipped to clients. (d) A run re-asks cases through the same checkClipV1/checkFrameV1 code with the chosen version; its own reads are not written to the verdicts inbox. (e) Admin API is additive under /api/admin/qa/* behind requireAdmin + auditAdmin; no mobile-facing response changes. (f) New checks (broken faces, background change, objects appearing, neighbour continuity) are added only once they score >= 90% on their own cases. Split out: rejected takes + quality endpoint (JET-573), QA billing (own request when wanted). Screens: JET-575 (music-jetkreate-web/apps/admin). No flags (D-134).

## Plan

1. QaVerdict model (jobId, target, step, model, rulesVersion, answer, failures, assetUrl, prompt; TTL 90d), written from frameGateV1, clipCheckV1, seamCheckV1; jobId from aiContext; fails soft.
2. QaCase model: asset copied to our bucket, context (prompt, plate/cast sheet), expected answer per failure kind (true/false/not judged), note, source (verdict/upload/render shot).
3. qaRules config bundle: kinds as data {ask, criteria, severity, redraw, cut per tier}; seed from qaRegistryV1/DECISION_CRITERIA_V1; renders read the active version, TS as fallback.
4. POST /api/admin/qa/runs {rulesVersion, caseIds?}: background job (runCappedV1) re-asks cases, stores precision/recall per kind, cost, time, and the diff vs the active version (pattern: scripts/rnd/decisionsQa.ts).
5. Admin API: GET qa/verdicts, POST qa/verdicts/:id/label (-> case); GET/POST/PATCH qa/cases; GET/POST qa/rules, POST qa/rules/:v/activate; GET/POST qa/runs.
6. New checks only after >= 90% on their own cases.
7. Tests (pure parts), tsc, vitest, mobile grep.

## Reason

Today clip QA sees 6 mid-clip frames only, never compares neighbouring clips, asks head-twist only on spin shots, never asks background change / objects appearing / grip / warping, 5 asks have no Decisions criteria, one global 0.5 cut, hero lost its two-read agreement, and reshoot cost can't be joined to a clip or reason.

## Related files

src/pipeline/qa/{qaRegistryV1,frameGateV1,clipCheckV1,seamCheckV1}.ts, src/models/{QaVerdict,QaCase}.ts, src/modules/config/configBundlesV1.ts, src/routes/admin.ts

## Acceptance criteria

A render writes one QaVerdict row per check. 20 verdicts labelled into cases; a run of the active rules shows precision/recall per kind; changing one criterion and re-running shows the difference; activating a version changes the next render's rulesVersion, rollback restores it. No bundle published = today's behaviour.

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
2026-12-18T13:34:07+05:30 aquib N: Dev confirmed the revised scope 2026-12-18. Understanding, Plan, files and acceptance rewritten in place to the QA lab (QaVerdict, QaCase, qaRules bundle, runs, admin API). Rejected takes + quality endpoint = JET-573; QA billing split out; screens = JET-575.
2026-12-18T13:45:43+05:30 aquib N: Steps 1-5 built. 1 committed 1c2983a (QaVerdict). 2-5 uncommitted: QaCase + QaRun models; qaRules config bundle (server-only; asks {ask, criteria, cut} + acts per asset; seed v1 = today's TS; renders pin the live version at run start); src/pipeline/qa/qaLabV1.ts (copy to qa-cases/, background run via runCappedV1, precision/recall per kind, delta vs newest run of the live rules); /api/admin/qa/* (verdicts, label, cases, rules, activate = C2 re-auth, runs). New permissions qa.read/qa.write/qa.activate (owner, ops; qa.read for all reads). Not done: severity and per-tier cuts (nothing consumes them yet; one cut per ask), criteria only reach Decisions readers, a run survives no restart (shown as stalled after 2h). Step 6 (new checks at >=90%) waits on labelled cases.
