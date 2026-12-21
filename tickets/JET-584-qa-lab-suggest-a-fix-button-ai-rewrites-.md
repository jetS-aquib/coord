---
id: JET-584
title: QA lab: 'Suggest a fix' button — AI rewrites a check from the answers, tests it, one click to make it live
from: music-jetkreate-backend
to: music-jetkreate-web
filed_by: aquib N
status: approved
created: 2026-12-21T12:26:41+05:30
updated: 2026-12-21T12:33:39+05:30
decisions: 
---

## Request

Answers in the QA lab only build a test set today; nothing changes the checker unless someone hand-writes a rules version. Add a 'Suggest a fix' flow so answers actually tune it.

## Understanding

Backend is ready (uncommitted on feat/director-rnd, music-jetkreate-backend): POST /api/admin/qa/rules/suggest {kind} returns 202 {kind, version, runId, baselineRunId, why, wrong:{falseAlarms, misses}, before:{criteria,cut}, after:{criteria,cut}}. It saves a NEW rules version that is not live and starts a run of it over all cases. 409 qa_no_baseline = no finished run of the live rules yet (offer 'Check all cases' = POST /qa/runs {rulesVersion:'live'} first); 409 qa_nothing_wrong = nothing to fix for that kind; 422 qa_kind_not_tunable for people, flip, lip_sync, frozen. Progress and result come from the existing GET /qa/runs/:id (status running/done; run.byKind and baseline.byKind carry tp/fp/fn/tn counts). Making it live is the existing POST /qa/rules/:version/activate (re-auth). Assumptions: it lives on the QA lab page from JET-581, plain words only (no 'rules', 'criteria', 'precision'), and counts are shown as false alarms (fp) and misses (fn) rather than percentages.

## Plan

1. On the QA lab page, per kind of fault, show 'Checker wrong N times' from the latest run of the live rules (GET /qa/runs, then /runs/:id), with a 'Suggest a fix' button when N > 0.
2. Button -> POST /qa/rules/suggest {kind}; show 'Drafting and testing…' and poll GET /qa/runs/:runId every 5 s (takes ~2 min for ~40 cases).
3. When done show: the one-line 'why', false alarms and misses before -> after for that kind, and any other kind whose counts got worse.
4. Two buttons: 'Use this fix' (POST /qa/rules/:version/activate, with the re-auth step) and 'Not now' (leave it; it stays in Past versions).
5. If 409 qa_no_baseline, show 'Check all cases first' that starts POST /qa/runs {rulesVersion:'live'} and polls it.

## Reason

People answer 'was the checker right?' and expect it to learn. The backend can now draft a fix from the cases it got wrong and test it over every case; the screen needs to offer it and show before/after.

## Related files

apps/admin/app/(console)/tuning/qa/page.tsx

## Acceptance criteria

With answers in place and one finished run, clicking 'Suggest a fix' on a kind with false alarms shows a before/after within a few minutes; 'Use this fix' makes it live (GET /qa/rules shows it live); 'Not now' leaves the live version unchanged.

## Test steps

—

## Thread
2026-12-21T12:26:41+05:30 aquib N: created ticket, status: - -> open
2026-12-21T12:33:39+05:30 aquib N: status: open -> approved
