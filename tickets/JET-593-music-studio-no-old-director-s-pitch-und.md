---
id: JET-593
title: Music studio: no old director's pitch under a new name, and a new video shows in the sidebar at once
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-22T16:06:02+05:30
updated: 2026-12-22T16:07:01+05:30
decisions: 
---

## Request

1. While a new director is thinking, show the loading state instead of the previous director's pitch; 'Choose myself instead' must not keep that old pitch. 2. A video that has just started appears in the sidebar without visiting the home page.

## Understanding

1. loadBrief clears draft.pitch only for 'I'll direct myself'; for any other director the old pitch stays until the new one arrives, and step-direction shows the skeleton only when there is no pitch. The wrong name on screen was seen in the browser; that chooseMyself keeps the pitch is read from the code, not tested. 2. The effect that follows a render only updates a row already in projects, and startRender does not add one. 3. Assumptions: clearing the pitch on a director change is fine because the brief always writes a new one; reopening the same director's finished brief must keep its pitch. No backend change needed.

## Plan

1. In loadBrief, clear draft.pitch for every director, not only the self-directed one (chooseMyself then has nothing old to keep). 2. After create-and-render succeeds, reload the first page of projects. 3. Check that retrying the same director after a failed brief still works.

## Reason

Found in the localhost browser test on 2026-12-22. The old pitch reads as the new director's words, and after 'Choose myself instead' it would also be sent with the render.

## Related files

apps/iris/components/music-studio/use-studio.ts (loadBrief, startRender)

## Acceptance criteria

Change director: the pitch area shows loading until the new pitch arrives, never the old text. Press 'Choose myself instead' while it loads: no pitch is shown or sent. Start a video: it is in the sidebar straight away, without opening the home page.

## Test steps

—

## Thread
2026-12-22T16:06:02+05:30 aquib N: created ticket, status: - -> open
2026-12-22T16:07:01+05:30 aquib N: status: open -> approved
