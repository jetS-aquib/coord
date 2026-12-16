---
id: JET-555
title: Director v3 phase 4: skills as named, versioned modules, and every prompt line traceable
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-16T18:08:43+05:30
updated: 2026-12-16T18:08:43+05:30
decisions: 
---

## Request

Make every craft skill (story, shots, camera, light, physicality, environment, blocking, edit, VFX, wardrobe) a named, versioned module, and record which skill wrote which line.

## Understanding

Skills today are inline strings and regex tables across ~10 files toggled by flags; writer prompts are not saved; nobody can tell which rule produced a line of a sent prompt. Assumption: a plain folder of modules, no registry framework.

## Plan

1. src/services/render/skills/<name>.ts each exporting {id, version, text(input)}.
2. Clip prompts store promptParts[] (source tag + text) next to sentPrompt; writer prompts saved on the plan.
3. Golden set (Heroine + 2 GMJ songs), old vs new on the same seed per skill change; closes tracker b1-11/b1-12.

## Reason

—

## Related files

src/services/render/skills/*, renderPromptsV1.ts, src/models/RenderPlanV1.ts, callSheetV1.ts

## Acceptance criteria

Any sent prompt can be read back line by line with the skill@version that wrote it.

## Test steps

—

## Thread
2026-12-16T18:08:43+05:30 aquib N: created ticket, status: - -> open
2026-12-16T18:35:06+05:30 aquib N: Acceptance added by the user (2026-12-16): must not break the music-jetkreate-mobile build live in TestFlight. API changes additive only (no renamed/removed/retyped fields or routes); mobile/src grepped for every touched route and field before review.
