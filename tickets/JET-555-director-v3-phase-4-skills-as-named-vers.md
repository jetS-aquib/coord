---
id: JET-555
title: Director v3 phase 4: skills as named, versioned modules, and every prompt line traceable
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-16T18:08:43+05:30
updated: 2026-12-16T18:55:51+05:30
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
2026-12-16T18:55:51+05:30 aquib N: status: open -> approved
2026-12-16T19:03:27+05:30 aquib N: Built (uncommitted): src/services/render/skillsV1.ts names every clip-prompt part as skill@version (shot, shot-start-only, shot-seam-retake, director-craft, physicality, environment-motion, no-mouthing, qa-correction) and every writer (song-context, script, treatment@2, treatment-review, shot-list@3). Each clip stores promptParts [{skill,text}] next to sentPrompt (joined, they equal it exactly); the plan stores writerPrompts [{step,skill,text}], recorded by generateV1 inside the render's context. Call-sheet rows gain promptParts (additive; contract api-music-videos.md updated). skillsV1.test.ts pins each skill's output hash to its version, so changing a skill's text fails until its version is bumped. Kept skills in place rather than moving them into a folder of modules (ponytail: move one when two versions must run side by side). Golden-set old-vs-new is the fresh render the user is planning. TestFlight: no route or field removed; mobile/src reads none of the new fields.
