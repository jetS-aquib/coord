---
id: JET-582
title: Admin: one simple Places screen for location sheets (review, use, add)
from: music-jetkreate-backend
to: music-jetkreate-web
filed_by: aquib N
status: approved
created: 2026-12-20T22:50:28+05:30
updated: 2026-12-21T01:29:47+05:30
decisions: D-146
---

## Request

Replace tuning/places with a Places screen built on location sheets. Real photos are now only inspiration; renders use approved sheets of four views (wide, reverse, spot, detail). Three tabs: Needs a look, In use, Add a place. No training needed: plain words, no tags/elements/plates on screen.

## Understanding

Backend is done on feat/director-rnd (uncommitted): GET /api/admin/library/places?status=drawing|review|live|failed returns sheets with views[{view,url}], status, and inspiration[{id,imageUrl,licence,credit}]. POST /places/sheets takes {place, directors[], region?, photos[1-3] | sheet[1-4] + layout?('2x2'|'4x1'|'1x4'), licence, credit}; photos -> 202 and status drawing (about 1-2 min, poll), sheet -> 201 in review. POST /places/:id/redraw {view?}, POST /places/:id/approve, POST /places/:id/retire, PATCH /places/:id (name, tags), DELETE /places/:id (also removes its photos). Uploads go through the existing presign first. Directors come from GET /api/admin/directors (name + avatar). Assumption: same console patterns as the QA lab screen (JET-581).

## Plan

1. Needs a look tab: a card per sheet in review/drawing/failed: four views in a 2x2 with plain captions (Whole place, Other way, Where people stand, Close-up), inspiration photos small beside them with credits; buttons Use it, Redraw (whole), Throw away; click a view to redraw just it. Drawing shows a spinner and polls every 5 s.
2. In use tab: live sheets, filter chips by director (avatar + name), card shows the wide view and name; Edit name/directors, Stop using (retire).
3. Add a place tab: one form with two big choices: 'I have photos, draw a sheet' (drop 1-3 photos) or 'I have a finished sheet' (drop 1 image with a layout picker drawn as little diagrams, Auto default; or up to 4 images). Then place name, directors (avatar picker), region (optional), licence (default 'Our own photo') and credit. Submit lands in Needs a look.
4. Empty states that say what to do next; counts on tabs.
5. Remove the old raw-photo list from tuning/places.

## Reason

Raw photos used as plates carried signs, crowds and odd angles into videos. Sheets drawn from them are clean and consistent, but a person must approve each one before renders use it, and the team needs one easy place to do that and to add new places.

## Related files

apps/admin/app/(console)/tuning/places/page.tsx

## Acceptance criteria

A new teammate can add a place from photos, watch it draw, approve it, and see it under In use without being told how. Redraw of one view changes only that view. A finished 2x2 sheet with Layout 2x2 shows four correct views. No raw photo appears under In use.

## Test steps

—

## Thread
2026-12-20T22:50:28+05:30 aquib N: created ticket, status: - -> open
2026-12-20T22:50:36+05:30 aquib N: linked decision D-146 (Library places: real photos are inspiration, renders use approved four-view sheets; credits kept on every sheet)
2026-12-21T01:29:47+05:30 aquib N: status: open -> approved
2026-12-21T01:33:34+05:30 aquib N: Built (uncommitted, on top of 575/580/581). /tuning/places is three tabs: Needs a look (drawing with spinner + 5 s refresh, failed, review: four views 2x2 captioned Whole place / Other way / Where people stand / Close-up, 'Redraw this' per view, Use it, Redraw all, Throw away; 'Drawn from' photos with credits beside), In use (live sheets, director filter with avatars, wide view + name, used in N videos, Edit name/directors, Stop using), Add a place (two big choices: photos 1-3 to draw, or a finished sheet with layout picker Auto/2x2/4x1/1x4 as diagrams or up to 4 pictures; name, directors, region, licence 'Our own photo', photographer, source link; lands on Needs a look). Old raw-photo list and PlaceForm removed. Redraw of the whole place / wide view is hidden for a finished sheet (backend refuses it). Typecheck + 33 tests green. NOT checked in a browser (Chrome extension not connected) and no writes run. TEST STEPS: 1) Add a place > I have photos: pick 2 photos, name, Any director, Draw the sheet; you land on Needs a look with a spinner, four views appear in ~2 min. 2) Redraw this on Close-up: only that view changes. 3) Use it: it moves to In use with only the whole-place view, no raw photo. 4) Add a place > finished sheet: one 2x2 picture, layout 2x2: four correct views.
