---
id: JET-623
title: One list of people, outfits, places, props and crowds for each film
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-27T21:39:15+05:30
updated: 2026-12-27T22:08:34+05:30
decisions: 
---

## Request

Give each film one list of everything that must stay the same on screen, and say which items each shot uses. Add props and crowds, which do not exist today.

## Understanding

Today these live in different places on a film: people and outfits in the cast, places in locationPlates, the user's photos in references, and one shared cast sheet. Props and crowds have nothing, so they change from shot to shot. The user's saved photos are Elements, with roles face, wardrobe and place. This request gives them one list and one way to ask what a shot needs.
Assumptions: (a) old films are read into the list when opened, with no migration, as JET-603 did for names; (b) the list is a view over what is stored where that is enough, not a second copy that can disagree; (c) the story and shot list already name places and people; props and crowds that matter are picked by the planner, at most 3 props and 1 crowd a film to start; (d) the fields the installed app reads stay exactly as they are; (e) drawing the pictures is the next request, not this one.

## Plan

1. Each item: permanent name, kind (person, outfit, place, prop, crowd), words, pictures by view, where it came from (user, us, library), consent for a real face, approved or not.
2. Old films: build the list when they are read.
3. The planner names key props and a crowd, and each shot lists the items it uses.
4. One function picks a shot's pictures from the list, for stills and clips; JET-622's order and limits move into it.
5. Record any picture left out of a shot, with the reason.
6. Optional new fields on the plan answer, written in api-music-videos.md. Element roles gain prop and crowd.
7. Tests first; compare every local film before and after.

## Reason

Batch 5, Right pictures in every shot. The cards on web and mobile, and the picture maker, all need one list to read.

## Related files

src/models/RenderPlanV1.ts, src/models/renderPlan, src/models/Element.ts, src/pipeline/casting, src/pipeline/planning/shotListV1.ts, src/pipeline/run/planViewV1.ts

## Acceptance criteria

A film with two people, an outfit, two places, a car and a crowd lists each once, and every shot names what it uses. Local films show the same people, places and prices as before. The installed app's test passes.

## Test steps

1. Start a new film and stop at the plan screen.
2. In the browser's network tab open the `call-sheet` response: `items` lists each person, outfit and place once, plus any props and a crowd the story named.
3. Edit a shot so its words mention one of the props, reload: that shot's `itemIds` now has the prop. Take the word out again: it is gone.
4. Open an old film: it has a list too, with no props or crowd.

## Thread
2026-12-27T21:39:15+05:30 aquib N: created ticket, status: - -> open
2026-12-27T21:43:13+05:30 aquib N: status: open -> approved
2026-12-27T22:05:48+05:30 aquib N: status: approved -> in_progress
2026-12-27T22:05:48+05:30 aquib N: Built, waiting for the commit yes. Two choices: a shot's props and crowd are read off its words (so an edit updates them), not stored; and POST /api/elements/read never answers prop or crowd by itself, so older apps see no new value.
2026-12-27T22:08:33+05:30 aquib N: Committed as 1ce57ac, not pushed.
2026-12-27T22:08:34+05:30 aquib N: status: in_progress -> review
