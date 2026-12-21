# music-jetkreate-web — aquib N

- **Current task:** JET-586 (music admin: money moved to Iris/Atlas) built, uncommitted, on branch iris-billing off main (575..584 merged to main via PR #1).
- **Status:** waiting on human
- **Blockers:** Test steps need putting on JET-459..472 (no coord command for it) before review; commit go-ahead; backend GET /ops/api 500 (buckets stored as object).
- **Last updated:** 2026-12-22T12:00:00+05:30

## Handoff notes

### 2026-12-22T12:00+05:30
JET-586 on branch iris-billing: AccountPanel is a read-only Iris wallet with AtlasLink (env ATLAS_URL); grant-dialog deleted; Money drops Plans tab, liability and cost-by-plan. Rate card form untouched (backend schema still has credit fields). Next: commit go-ahead, then user tests.

### 2026-12-21T14:00+05:30
UX pass on Tuning after user feedback: Steps component (components/ui.tsx) replaces tabs in QA lab and Directors; QA fix flow is a 3-step panel with progress bar and wrong-share verdict (lib/qa.ts verdict); Directors propose split to /tuning/directors/propose; Places intro. Uncommitted with JET-584. Not browser-checked (Chrome can't reach localhost:3100).

### 2026-12-21T13:10+05:30
Committed 575..583 as one commit fa511c0 on new branch tuning-console (files overlap across tickets). Built JET-584: SuggestFix in components/qa.tsx, fix banner on tuning/qa/problems. Not browser-checked (Chrome can't reach localhost). Next: commit go-ahead for 584.

### 2026-12-21T01:58:42+05:30

Session ended while on JET-575. Touched: apps/admin/app/(console)/tuning/places/page.tsx. Nothing committed. (written automatically — no one said what is next)

### 2026-12-21T12:40+05:30
Built JET-583: bulk select on Places (BulkPlaces/Tick/BulkWhy in components/tuning.tsx, POST /library/places/bulk). 582 and 583 not yet seen in a browser (Chrome extension down). Next: look in Chrome, commit go-ahead for 575..583.

### 2026-12-21T01:33:44+05:30

Session ended while on JET-575. Touched: apps/admin/app/(console)/tuning/places/page.tsx. Nothing committed. (written automatically — no one said what is next)

### 2026-12-21T12:00+05:30
Built JET-582: /tuning/places is Needs a look / In use / Add a place over location sheets (SheetForm, EditSheet in components/tuning.tsx). Not seen in a browser yet (Chrome extension was down); no writes run. Next: look at it in Chrome, commit go-ahead for 575/580/581/582.

### 2026-12-18T19:10+05:30
Built JET-581: QA lab reworked into Review (one at a time, keys, undo) and Problems we look for (switch per problem with accuracy, save+use with re-sign-in, undo, accuracy check). lib/qa.ts holds the plain words and the switch->acts logic (tested). Old URLs redirect. Next: commit go-ahead for 575/580/581; real answering/saving/accuracy run not tried yet.

<!-- newest first: add a new "### <timestamp>" block on top; what was done, what's next -->

### 2026-12-18T17:50:00+05:30
Built JET-580 on top of uncommitted JET-575: avatars + names from GET /directors on Places chips/badges and director cards; reference links (videoUrls, up to 10) with a report card per video; Propose shows takeaways as a checklist and saves exactly the ticked ones (lib/takeaways.ts + test). Typecheck + 30 tests green; pages checked in Chrome, paid calls (links, proposals) not run. Test steps in a note on 580. Next: commit 575 then 580 (go-ahead), run test steps, coord review.

### 2026-12-18T15:30:00+05:30
Built JET-575: Tuning nav group. /tuning/qa (inbox of checks with picture/clip previews, label by tapping chips -> case; cases; rules chips + score + make live/roll back; runs scoreboard), /tuning/places (photo grid, add/edit/delete, tags built from plain fields), /tuning/directors (versions, test-render, make live; reference videos + propose -> save; test renders + score). Uploads via server route app/api/upload (signed presign + PUT). Typecheck + tests green; every screen loads against local backend; writes not clicked through. Test steps in a note on JET-575 (no coord command to set them). Next: run them, commit go-ahead, then coord review 575.

### 2026-12-02T18:40:00+05:30
Built JET-506: user Credits shows plan name + source, timezone, credits enforced; weekly render allowance collapses (no override buttons) when quota.applies is false; Plans tab lists live plans in words (~700 credits per 60s video hint) and warns when no enabled 'trusted' plan; Settings tab shows credits enforced on/off. Typecheck + 28 tests green; not clicked through live. Next: run test steps, commit go-ahead, coord review 485/506.

### 2026-12-01T13:30:00+05:30
Built JET-485 (batch 4): /system/models (versions, validation vs this build, diff vs live, Make live / Roll back C2 with re-auth, smoke Test with per-(step,model) results, SchemaForm editor -> POST /models) and /system/models/usage (by model/step/version, CSV). Nav: System > Models (models.read). catalog_invalid errors shown inline. Typecheck + 28 tests green; NOT clicked through against a live backend. Usage shows avg time, not p95 (API has none). Next: run the test steps on JET-485 against local backend, commit go-ahead, then coord review 485.

### 2026-11-27T17:00:00+05:30
Built JET-462..472 (console v2): confirm levels + re-auth retry, table, logged CSV, grouped role nav from /me, ⌘K, /meta lists, billing->money and control->system (redirects), Home attention strip, users/admins/audit, renders/content queue, money costs/credits/ledger, pricing + config SchemaForm, finance inputs/runway/scenarios, growth analytics + Explore, system health/controls/flags. Typecheck, 25 tests, admin + www builds green; every page 200 live against local backend; no sideways scroll at 390px. Backend bug found: GET /ops/api 500 (adminOps.ts:94, buckets stored as object by $inc upsert). Next: commit go-ahead; file or fix the backend bug.

