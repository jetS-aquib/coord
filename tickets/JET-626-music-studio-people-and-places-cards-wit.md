---
id: JET-626
title: Music studio: people and places cards, with a side panel to make or clean up each picture
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-27T21:39:21+05:30
updated: 2026-12-27T21:55:26+05:30
decisions: 
---

## Request

Show every person, outfit, place, prop and crowd as a card. Clicking one opens a side panel to upload a photo, describe it, add from Iris, change it or approve it, without leaving the film.

## Understanding

The dev suggested a side sheet or modal for making reference pictures easily, whether or not people have photos. A side panel fits better than a modal: the other cards stay in view, and on a phone it fills the screen. It offers actions in plain words, such as 'Clean up this photo', 'New outfit' or 'Make it night', and never sends anyone to Kreate's model settings. The full Kreate tools stay one link away, and what is made there comes back through 'Use in music video'.
Assumptions: (a) waits for the backend's list and picture maker, and the copy from Iris; (b) it is optional: the app fills every card itself and 'Looks good' continues; (c) it is built as its own component, placed in today's screens first and moved into the People and Plan steps of JET-607; (d) only /music-video changes.

## Plan

1. Cards by kind, each with its picture, name and state: ours, yours, being made, needs a look.
2. Side panel: Photo, Describe, From Iris. Then the clean pictures side by side, with Use these, Change something and Try again.
3. The price is shown before anything paid; progress and errors are in words.
4. A real face keeps the person's own photo, and says so. Consent is asked once per face.
5. Show which shots use a card. If a picture changes after stills are drawn, say which stills will be redrawn and the price.
6. Works with keyboard and at phone width. Older films without a list show the cards they have.

## Reason

People should not need to know image tools to get faces, clothes and places that hold. Batch 5.

## Related files

apps/iris/components/music-studio/references.tsx, apps/iris/components/music-studio/call-sheet.tsx, apps/iris/components/music-studio/api.ts, apps/iris/lib/music-studio

## Acceptance criteria

Someone with no photos, and someone with one rough photo, each get approved cards without leaving the studio. Skipping it all still makes a film. Prices shown match the wallet.

## Test steps

—

## Thread
2026-12-27T21:39:21+05:30 aquib N: created ticket, status: - -> open
2026-12-27T21:55:26+05:30 aquib N: status: open -> approved
