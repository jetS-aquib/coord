---
id: JET-409
title: Starter library and 'Make another like this'
from: music-jetkreate-mobile
to: music-jetkreate-mobile
filed_by: aquib N
status: done
created: 2026-11-23T15:50:09+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: 
closed: 2026-12-07
---

## Request

Depends on: JET-396, JET-412, JET-413, JET-389, JET-403.

SCREEN_REDESIGN.md §2b: a 'Start with a look' row on Home (and on first-run Pick a track) from GET /starters; a preview sheet with the example video; 'Use this look with my song' seeds the create draft (director, picks, place, mood, style, aspect, tier) and goes to Pick a track. On the video page ⋯ menu, 'Make another like this' seeds the draft from detail.recipe.

Design: docs/ux-revamp-v2 (SCREEN_REDESIGN.md, DESIGN_SYSTEM.md) and https://claude.ai/artifact/7JdVEQRYBCeC5G1VveG3fM; UX findings: docs/ux-revamp/UX_AUDIT.md.

## Understanding

Every recipe choice stays editable. Recipes bring the person's own song in phase A (catalogue is preview-only and off); demo tracks come later. Hidden when the starters kill switch is off. REVISED 2026-11-23: recipes come from the 'starters' bundle via useConfig and render through the content-block renderer's starterRow block (JET-413); no /starters endpoint.

## Plan

1. starter-row.tsx, starter-sheet.tsx.
2. startFromRecipe() in create-context.
3. Make another like this.

## Reason

New users start from a finished-looking idea instead of a blank form.

## Related files

src/features/create/starter-row.tsx, starter-sheet.tsx, create-context.tsx, src/app/(app)/index.tsx, src/features/video/video-about.tsx

## Acceptance criteria

A new account sees recipes; choosing one and uploading a song reaches Ready with the recipe's director and look preselected; 'Make another like this' does the same from a finished video.

## Test steps

1. New account: Home shows the hero, a 'Start with a look' row of 10 covers and the banner above 'Start from a song'.
2. Tap Sangeet night: the sheet shows cover, hook and recipe line; 'Use this look with your song' opens Pick a track saying 'Using the Sangeet night look…'.
3. Pick a song and continue: Director keeps the recipe's director; Direction shows its picks, place, special request and Vibrant; Ready shows Tall and Golden script on the Vibrant still.
4. Open a finished video, tap 'Make another like this': Pick a track opens seeded with that video's director, picks and look.

## Thread
2026-11-23T15:50:09+05:30 aquib N: created ticket, status: - -> open
2026-11-23T16:06:32+05:30 aquib N: Revised in place 2026-11-23 (unapproved): see the REVISED note in Understanding and the updated Depends on line. Reason: remote-config design (JET-411..413) and the person's reprioritisation (auth backend later with Google sign-in, auth UI now, push last).
2026-11-23T18:49:07+05:30 aquib N: status: open -> approved
2026-11-23T18:51:29+05:30 aquib N: status: approved -> in_progress — Working on it
2026-11-23T19:05:16+05:30 aquib N: Built, not committed. StarterRow + StarterSheet (cover or muted looping example video; 'Use this look with your song'); startFromRecipe seeds director, picks, where, special, style, aspect, tier, captionStyle, captionPosition, showLyrics, coldOpen, all editable; recipe director survives the auto-pick and the place survives upload/brief. Row on Home (starterRow block) and on Pick a track before a song is chosen. 'Make another like this' chip on the video page from detail.recipe. No hidden-starters kill switch exists; per-starter enabled and dates are honoured. Known gap: Ready's 'Start on chorus' switch hides when the recipe's director comes from the bundle (coldOpen still sent).
2026-11-24T12:12:11+05:30 aquib N: status: in_progress -> review — Built and committed (5e8a66c); Test steps filled
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
