---
id: JET-452
title: Console v2: cost and unit-economics aggregates (AI cost by provider/feature/user/render, credit liability)
from: music-jetkreate-web
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-11-26T15:07:29+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-109, D-110
closed: 2026-12-07
---

## Request

GET /admin/billing/costs?from&to&groupBy=day|provider|model|feature|category|user|plan&filters (userId, model, provider, feature, planId): rows {key, calls, tokens, seconds, costUsd}. GET /admin/billing/unit-costs: cost per completed render, per render-second, per active user (WAU/MAU from PostHog or distinct userIds in GenerationLog), waste (cost on failed/cancelled renders by reason), estimate accuracy (renderCostV1 floor/ceiling vs measured). GET /admin/billing/liability: sum of balances, by plan, low-balance count, breakage (expired/issued 90d).

Full 15-field spec: music-jetkreate-web/planning/ui-ux-audit/09-backend-feasibility-tickets.md#b5. Suggested priority: P1.

## Understanding

GenerationLog stores costUsd, tokens, model, category, feature, jobId, userId, durationMs per AI call; /billing/reports only groups by day and model. Credit balances live in CreditAccountV1. Finance cannot see cost by provider or feature, cost per render or per active user, waste on failed renders, estimate accuracy, or total credit liability. Assumptions: this is a feasibility request from the console v2 audit; the backend team decides the approach and may split or reject parts. Data: GenerationLog + RenderPlanV1 + CreditAccountV1 + CreditLedgerV1 (all exist). Provider derivable from model (map) or a new field. Schema: Indexes on GenerationLog {createdAt, model}, {createdAt, feature}; maybe a provider field; optional daily rollup collection if queries are slow. Events: None. Security: Finance and owner (B1); user-level rows include email.

## Plan

1. Confirm feasibility and answer the open questions: How is "active user" defined for cost per active user (PostHog WAU vs had an AI call)? Should infra cost entered via B6 be allocated per user (proposal: no, show unallocated)?
2. Propose the API shape (As above; same filter vocabulary as list endpoints so the console can drill down.) and update the owned contract.
3. Build behind the existing admin guard; expected behaviour: Costs grouped by day for a range equal /billing/reports totals for the same range.
4. Fill Test steps.
Risks: Aggregation cost on large GenerationLog; rollups may be needed. Dependencies: None.

## Reason

Console v2 UI/UX audit (planning/ui-ux-audit). The web console will not start this work until these APIs are final.

## Related files

—

## Acceptance criteria

Totals reconcile with /billing/reports within $0.01; per-render cost for a jobId equals /renders/:jobId callsCostUsd; liability equals sum of balances; 92-day query < 2 s on current data.

## Test steps

1. `GET /api/admin/billing/costs?groupBy=day&from=<d>&to=<d>`: total.costUsd equals the sum of costUsd in `/billing/reports` byDayModel for the same range (within $0.01). 2. `?groupBy=provider`, `feature`, `user` (rows have userEmail), `plan` all answer. 3. `GET /api/admin/billing/unit-costs`: cost per completed render, per render-second, per active user, waste by reason, estimate accuracy. 4. `GET /api/admin/billing/liability`: credits equals `db.creditaccountv1s.aggregate([{$group:{_id:null,s:{$sum:'$balance'}}}])`.

## Thread
2026-11-26T15:07:29+05:30 aquib N: created ticket, status: - -> open
2026-11-26T15:12:03+05:30 aquib N: status: open -> approved
2026-11-26T15:35:33+05:30 aquib N: linked decision D-109 (Console v2 backend: admin roles, re-auth, audit hardening, metrics store, finance store and the business defaults behind them)
2026-11-26T15:38:09+05:30 aquib N: BUILT. Contract 'Billing'; D-109. GET /billing/costs (groupBy day|provider|model|feature|category|user|plan, the same filter names as the lists), /billing/unit-costs, /billing/liability. Defaults: active user = at least one AI call in the window (no PostHog dependency). Waste = measured cost of renders that ended failed or cancelled. Infra cost from JET-453 is NOT allocated per user; finance burn shows it unallocated. Totals use successful calls only, like /reports, so day totals reconcile; per-render cost counts every call, like /renders/:jobId callsCostUsd. callSeconds is time inside calls; GenerationLog has no video seconds. No new indexes or rollups yet (ponytail): add them when a 92-day query passes 2s.
2026-11-26T15:38:11+05:30 aquib N: status: approved -> in_progress
2026-11-26T15:38:11+05:30 aquib N: status: in_progress -> review — built; see the BUILT note and Test steps
2026-11-26T15:42:45+05:30 aquib N: linked decision D-110 (Go-to-market business defaults for the console: money, finance inputs, roles, retention, metric definitions, view-as, monitoring)
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
