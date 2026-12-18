---
id: JET-571
title: Real-location library: team-uploaded, licensed place photos used as plates (Bhojpuri first)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-18T13:14:55+05:30
updated: 2026-12-18T13:18:44+05:30
decisions: D-142, D-143
---

## Request

Bhojpuri renders draw fake-looking places. Let the team upload real place photos, tagged by region and director, and film from them.

## Understanding

Reuse Element role place (JET-542). Library items are admin-owned, source 'library', with optional tags (region, director id, place kind), licence and credit. Only photos the team owns or has licensed (dev's decision). When the treatment names its places, a matcher filters library photos by tags then one Gemini pick among at most 8; the chosen photo is that place's plate through the existing reference-plate path in stillsV1. No match = drawn as today. Assumes Atlas screen comes via a separate iris request; until then admin uses the API.

## Plan

1. Element: optional tags, licence, credit; source 'library' (additive).
2. Admin API: upload/tag/list/delete library places, usage count per photo.
3. Matcher in casting: tag filter + Gemini pick (<=8), result on the plan's place.
4. stillsV1 uses the matched photo as plate via the JET-542 path; fallback unchanged.
5. Tests: no library = identical plan; tagged match picked; untagged region skipped.
6. Seed ~30 Bhojpuri photos (dev supplies), re-render Heroine, compare.

## Reason

—

## Related files

src/models/Element.ts, src/pipeline/casting/stillsV1.ts, src/pipeline/casting/referencesV1.ts, src/routes/admin.ts

## Acceptance criteria

Heroine re-rendered: its places show the uploaded photos as plates; a render with an empty library is unchanged.

## Test steps

—

## Thread
2026-12-18T13:14:55+05:30 aquib N: created ticket, status: - -> open
2026-12-18T13:15:18+05:30 aquib N: linked decision D-142 (QA rules and directors become versioned config bundles, edited in Atlas; real places only from team-uploaded licensed photos)
2026-12-18T13:15:55+05:30 aquib N: linked decision D-143 (QA rules and directors become versioned config bundles, edited in our admin console (music-jetkreate-web); real places only from team-uploaded licensed photos)
2026-12-18T13:18:44+05:30 aquib N: status: open -> approved
