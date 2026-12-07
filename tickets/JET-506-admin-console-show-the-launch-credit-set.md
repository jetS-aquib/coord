---
id: JET-506
title: Admin console: show the launch credit setup (Team plan, plan source, user timezone, credits as the only allowance)
from: music-jetkreate-backend
to: music-jetkreate-web
filed_by: aquib N
status: done
created: 2026-12-02T18:09:11+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: 
closed: 2026-12-07
---

## Request

Update the admin console for the new launch limits (D-121, D-122, D-123): credits are enforced and are the one per-user allowance; a Free and a Team (id trusted) plan; company users get Team from the PostHog launch-limits.trusted list; each user's day/week runs in their own timezone.

## Understanding

Backend already sends (contract api-admin.md, GET /users/:id): billing.planSource ('admin'|'trusted'|'default'), billing.timezone (IANA or null), billing.enforced, quota.applies (false while credits are enforced). Plans are edited through the existing SchemaForm, which already handles more than one plan. Assumptions: no new backend endpoints; the PostHog trusted list itself stays edited in PostHog, not the console; 'about N videos' uses ~700 credits per 60s Standard video as a rough hint.

## Plan

1. User detail, Credits section: Plan shows its name and source (Team via company domain / set by admin / default), Timezone (or 'not sent yet, India time'), and 'Credits enforced: yes/no'.
2. User detail: when quota.applies is false, collapse the Weekly render allowance section with the note 'Not a limit while credits are enforced; change credits in Plans' and hide Set override.
3. Money > Config > Plans: under each plan a one-line summary: '<grant> on sign-up, tops up to <refill> each <period> (user's own time), at most <perDay> a day, about <refill/700> 60s videos a <period>'.
4. Plans: a warning when no enabled plan has id 'trusted' (company users then fall back to the default plan).
5. Settings: show billingEnforced as a clear on/off line at the top ('Credits enforced: users are refused when out of credits').

## Reason

Admins change limits in Money > Config > Plans now, and need to see why a user is on a plan and when their credits reset. The Weekly render allowance block on a user is no longer a limit while credits are enforced and would mislead.

## Related files

apps/admin/app/(console)/users/[id]/page.tsx, apps/admin/app/(console)/money/config/[kind]/page.tsx

## Acceptance criteria

A company user's page reads 'Team (company domain)' with their timezone; a public user's reads 'Free (default)'; the weekly seconds block says it is not a limit; the Plans page summarises each plan in words and warns when the trusted plan is missing.

## Test steps

—

## Thread
2026-12-02T18:09:11+05:30 aquib N: created ticket, status: - -> open
2026-12-02T18:09:50+05:30 aquib N: status: open -> approved
2026-12-02T18:11:03+05:30 aquib N: Built (uncommitted). User overview Credits: plan name (from live plans, finance roles; id otherwise) + source (company domain / set by admin / default), timezone or 'not sent yet, India time', credits enforced yes/no. Weekly render allowance collapses with 'not a limit...' and hides Set/Clear override when quota.applies is false. Money > Config > Plans: live plans in words + warning when no enabled 'trusted' plan; Settings: credits enforced on/off line. Summary describes the live version, not a draft. Test steps: 1) Open a @jetsynthesys.com verified user: Plan reads 'Team (company domain)' with timezone. 2) Open a public user: 'Free (default)'. 3) Same page: Weekly render allowance says it's not a limit, no override buttons. 4) Money > Config > Plans: one line per plan ('2,000 on sign-up, tops up 2,000 each week..., about 2 60s videos a week'); disable/remove trusted in a draft and make live -> warning appears. 5) Settings tab: 'Credits enforced: on'.
2026-12-07T15:22:58+05:30 aquib N: status: approved -> done — bulk close requested by aquib N
