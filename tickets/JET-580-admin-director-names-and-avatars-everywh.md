---
id: JET-580
title: Admin: director names and avatars everywhere, reference videos from links (many at once) with a report each, pick takeaways
from: music-jetkreate-backend
to: music-jetkreate-web
filed_by: aquib N
status: approved
created: 2026-12-18T16:56:25+05:30
updated: 2026-12-18T17:26:11+05:30
decisions: D-145
---

## Request

Three admin console changes on Tuning (backend is done, see contract api-admin.md, Director studio): (1) Places 'Which directors may use it' chips show ids (stays-close, fills-floor...); show each director's name and avatar. (2) Director cards (Directors under built-in) show the avatar. (3) Reference videos: accept several public YouTube or public GCS links at once, show a report per video, and on Propose a change let the person tick which takeaways to take.

## Understanding

Backend endpoints (all under /api/admin): GET /directors -> { directors: [{ id, name, knownFor, avatarUrl }] } is the one list for chips and pickers; GET /directors/specs seed[] and GET /directors/specs/:v resolved[] now carry avatarUrl. avatarUrl may be '' -> show initials. Chips keep sending director:<id> tags; only the label changes ('any' stays as 'Any director'). POST /directors/references now also takes videoUrls: [up to 10 links] next to the existing videoUrl upload; answers references: [{ referenceId, source, sourceUrl, status }]. Each reference has source (upload|gcs|youtube), sourceUrl and analysis.grammar.summary (2-3 sentence report). POST /directors/proposals now returns takeaways: [{ path, from, to, why, references, conflict, recommended }]; override/payload contain only recommended ones. Assumption: the UI builds the version to save from the ticked takeaways (set to at path in payload.directors[dir]; path is 'field' or 'craft.x'/'spec.x') and POSTs /directors/specs as today, which validates. YouTube references fail with a readable error until JET-579 (video-processing) ships; that's expected.

## Plan

1. Load GET /api/admin/directors once on the Tuning pages; pass [{id,name,avatarUrl}] instead of [id,name] tuples.
2. Places chips: avatar + name, tag value unchanged; same in the For director select and Propose select.
3. Director cards: avatar at the top-left beside the name.
4. Reference upload: add a 'Links' textarea (one per line, YouTube or storage.googleapis.com), send videoUrls; the file upload stays.
5. Reference list: a row per video with source badge, link, status (poll while analysing), error, and grammar.summary as its report; expandable details (shot types, moves, places, beats, measured numbers).
6. Propose: show takeaways as a checklist (from -> to, why, which videos, conflict warning); recommended ticked by default, conflicts unticked with the reason; Save builds payload from the ticked ones and POSTs /directors/specs.
7. Show POST /specs validation errors inline.

## Reason

—

## Related files

apps/admin/components/tuning.tsx, apps/admin/app/(console)/tuning/* pages

## Acceptance criteria

Places chips show names with avatars and still save director:<id> tags; director cards show avatars; pasting 3 links creates 3 references each with its own report; a proposal shows ticked recommended takeaways and unticked conflicts, and saving with a different selection creates a version containing exactly the ticked fields.

## Test steps

—

## Thread
2026-12-18T16:56:25+05:30 aquib N: created ticket, status: - -> open
2026-12-18T16:56:38+05:30 aquib N: linked decision D-145 (Director studio reads reference videos from YouTube and public GCS links; only grammar is kept)
2026-12-18T17:25:15+05:30 aquib N: Backend is ready and checked live: GET /directors avatars load for all 11, YouTube references work (JET-579 running locally), proposals answer in ~5s. Build on top of the uncommitted JET-575 files in apps/admin (tuning.tsx is new there): commit JET-575 first. For the checklist: untick = remove that path from payload.directors[dir]; tick = set 'to' at path. Show 502 proposal_unfinished as 'Try again'. A ticked set can still be refused by POST /specs (two directors too alike): show the message inline.
2026-12-18T17:26:11+05:30 aquib N: status: open -> approved
2026-12-18T17:29:13+05:30 aquib N: Built on top of the uncommitted JET-575 files (not committed: waiting on the dev's go-ahead). Places chips, filters and tag badges show avatar + name from GET /directors (initials when avatarUrl is ''); tags still director:<id>. Director cards show the avatar. Reference videos: Links box (one per line, up to 10, sent as videoUrls) with the file upload folded under it; one card per video with source badge, link, status (auto-refresh while reading), error, grammar.summary as its report, details folded. Propose: takeaways checklist (from -> to, why, which videos, conflict in red); recommended are ticked. Save = live override for that director with ticked 'to' set at path (lib/takeaways.ts, tested), POST /specs; refusals show inline; 502 proposal_unfinished shows 'Try again'. Typecheck + 30 tests green; pages checked in Chrome; did not send links or ask for a proposal (paid AI calls). TEST STEPS: 1) /tuning/places > Add a photo: chips show names + avatars; save with Jassi -> card badge 'Jassi' with avatar. 2) /tuning/directors: each card has an avatar. 3) Reference videos: paste 3 links, Read them -> 3 cards, each ends with its own report. 4) Propose with 2 of them -> recommended ticked, conflicts unticked; untick one, Save -> new version whose change for that director has exactly the ticked fields.
