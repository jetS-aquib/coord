---
id: JET-571
title: Real-location library: team-uploaded, licensed place photos used as plates (Bhojpuri first)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-18T13:14:55+05:30
updated: 2026-12-18T14:58:00+05:30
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

1. `npx ts-node scripts/import-location-library.ts <folder> --dry` lists each photo with its director/place/region/time tags; without `--dry` it uploads them and they show in `GET /api/admin/library/places`.
2. Render a Bhojpuri song with a ghat or village scene: the crew log says "Found N real places in our library" and that place's plate is the library photo.
3. `GET /api/admin/library/places` shows `uses` going up for the photo used; `PATCH` retags it, `DELETE` removes it.
4. `POST /api/admin/library/places` with a URL outside our bucket, or without licence/credit, is refused (400).

## Thread
2026-12-18T13:14:55+05:30 aquib N: created ticket, status: - -> open
2026-12-18T13:15:18+05:30 aquib N: linked decision D-142 (QA rules and directors become versioned config bundles, edited in Atlas; real places only from team-uploaded licensed photos)
2026-12-18T13:15:55+05:30 aquib N: linked decision D-143 (QA rules and directors become versioned config bundles, edited in our admin console (music-jetkreate-web); real places only from team-uploaded licensed photos)
2026-12-18T13:18:44+05:30 aquib N: status: open -> approved
2026-12-18T14:30:22+05:30 aquib N: Steps 1-5 built, uncommitted: Element gets tags/licence/credit (source 'library', userId 'library'); libraryV1 matcher (this director's + director:any photos, <=8 per place by shared words, one text pick, a photo used once) runs once per render at the plates step, stored as plan.libraryPlaces, the photo becomes that place's plate (same path as a person's own place photo, JET-542). Empty library = no call, unchanged. Admin API /api/admin/library/places (GET with uses, POST from our bucket with licence+credit required, PATCH, DELETE), content.read/write. scripts/import-location-library.ts imports a folder named director__place__region__time__nn.jpg + manifest.csv. Imported 6 of the 12 first photos (local DB + bucket): 2 ghats, village lane (bhojpuri), mustard path, college campus (punjabi-pop), Kashmir meadow (bollywood). Left out 6: Holi crowd, 2 steam-era stations, a mosque labelled market, canteen with big sign, a flower close-up. Live matcher check: ghat and village lane matched, orchestra stage none. Step 6 (Heroine re-render) waits on more Bhojpuri photos and a go for the paid render.
2026-12-18T14:57:31+05:30 aquib N: status: approved -> in_progress
2026-12-18T14:58:00+05:30 aquib N: status: in_progress -> review — built and committed; test steps filled
