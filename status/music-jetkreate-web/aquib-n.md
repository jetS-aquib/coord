# music-jetkreate-web — aquib N

- **Current task:** JET-580 (director avatars, reference links + reports, takeaway checklist) built on top of JET-575, both uncommitted; JET-506 and JET-485 built, uncommitted.
- **Status:** waiting on human
- **Blockers:** Test steps need putting on JET-459..472 (no coord command for it) before review; commit go-ahead; backend GET /ops/api 500 (buckets stored as object).
- **Last updated:** 2026-12-18T17:50:00+05:30

## Handoff notes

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

### 2026-11-26T19:30:00+05:30
www audit + revamp under JET-432 (no new request, per the dev): hero 'cut' (_components/hero-cut.tsx + globals.css), pricing to D-110, FAQ, delete-account copy, current-page nav, badges, noindex placeholder legal pages, canonical, JSON-LD, OG image. www build green, detector down to brand-only findings. Note on JET-432. Placeholders left: domain, App Store link, company name, legal text.

### 2026-11-26T18:10:00+05:30
Built JET-459 (correctness: negative bars, minus sign, On/Off, one inclusive date range sent as exclusive to the backend, per-card errors), JET-460 (packages/ui/src/theme-console.css loaded by admin only; signal, states, kpi, page components; quiet badges; request id on errors; loading skeleton) and JET-461 (packages/ui/src/components/charts.tsx + lib/scale.ts + chart-tips.tsx; D-111: no chart library). Overview, Analytics, Billing and Control room use them. Typecheck, admin build, www build, admin and ui tests green; Impeccable detect clean; checked live in Chrome light and dark. Next: JET-462 (table, confirm levels, REAUTH_REQUIRED: the kill switch buttons now hit the C2 route and will get REAUTH_REQUIRED until 462 adds the sign-in-again flow).

