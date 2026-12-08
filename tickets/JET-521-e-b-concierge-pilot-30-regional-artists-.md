---
id: JET-521
title: E-B concierge pilot: 30 regional artists, free chorus video, Rs 1,999 full song paid by UPI and granted via admin
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-08T11:48:14+05:30
updated: 2026-12-08T11:48:14+05:30
decisions: 
---

## Request

Run a hand-sold paid pilot with no checkout code. 30 independent artists (10 Punjabi, 10 Bhojpuri/Haryanvi, 10 Telugu/Tamil) get a free 30s chorus video. Then they are offered the full song at Rs 1,999 (Rs 1,499 founding price for the first 10), paid by UPI link outside the app. Credits are granted with the existing POST /api/v1/billing/admin/users/:id/grant (reason concierge:<upi-ref>). Details: docs/strategic-audit/15 §4 E-B.

## Understanding

Mostly founder and ops work. The engineering part is verifying the admin grant path end to end and writing the runbook. Assumptions: (1) the grant endpoint (billing.routes.ts:18, JET-422) is idempotent on key and visible in the admin ledger. (2) The app never links or steers to outside payment; payment happens only in DMs or on the website. Play payments policy and GST treatment of UPI sales are to be checked by a person before the first sale; I can't confirm either. (3) The Seedance preview stays paused for pilot users so every render runs on Google credits. (4) Refunds are by UPI, and the credits are zeroed with the existing zero endpoint.

## Plan

1. Verify grant and zero on staging with an idempotency key, and confirm the ledger shows reason and key. 2. Write docs/runbooks/concierge-sales.md: shortlist criteria, DM script, UPI link, grant command, refund steps, and the PostHog query for this cohort's funnel (free video, paid, posted, repeat). 3. Tag pilot users with a person property concierge=true for analysis. 4. Founder runs outreach. 5. Read results at 3 and 30 days.

## Reason

Nothing in the app can be bought. Prove musicians will pay before spending about 1.5 weeks plus store review on in-app purchases. UPI also avoids Play's 15% fee during the pilot.

## Related files

docs/runbooks/concierge-sales.md (new); no product code

## Acceptance criteria

Go (build in-app purchases): at least 8 of 30 pay, at least 50% of payers post publicly, at least 3 buy a second song within 30 days, at most 2 refunds. No-go: fewer than 3 pay, so test Rs 999 with 20 more before any checkout work. Exposure at most about Rs 18k.

## Test steps

—

## Thread
2026-12-08T11:48:14+05:30 aquib N: created ticket, status: - -> open
2026-12-08T11:48:25+05:30 aquib N: Correction to the Request: the grant route is POST /api/admin/billing/users/:id/grant (admin mount, audited by auditAdmin; billing.routes.ts:8-18), not /api/v1/billing/admin/...
