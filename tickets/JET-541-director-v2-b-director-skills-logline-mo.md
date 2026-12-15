---
id: JET-541
title: Director v2 B: director skills - logline, motif, song map, variety by length, self-review
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-15T13:21:24+05:30
updated: 2026-12-15T17:27:17+05:30
decisions: D-134
---

## Request

Increase creativity in story writing and shot planning, using how real music video directors and crews work.

## Understanding

Additive fields on the treatment (logline, motif, songMap[], continuity bible) - old clients ignore them. No flag: this is quality, not a new feature. Variety rules are targets for the planner, not hard failures: ~1 new place per 45s, a wardrobe change per act, hero shots on choruses, performance and narrative alternating. The self-review is one extra LLM pass over the treatment before stills; it rewrites what hits a cliche/repetition list. Depends on JET-540 casting reasons (the continuity bible carries identity).

## Plan

1. Treatment prompt asks for logline, one recurring visual motif, a song map (section -> beat -> place -> wardrobe), a continuity bible.
2. Planner enforces variety by song length; shot list reads the song map.
3. Self-review pass: check against cliche + repetition list, rewrite failing beats; log what changed.
4. Call sheet payload carries the new fields (additive); contract updated.
5. Tests: song-map shape, variety counts for 1, 3 and 5 min songs.

## Reason

Local render 'Rhythm is a prancer 4 Indian 2': 49 shots over 5 min, 2 places, one outfit each. The treatment has no concept (logline/motif) and nothing ties variety to song length.

## Related files

src/services/render/renderPromptsV1.ts, lookBibleV1.ts, cutPlanV1.ts, renderOrchestratorV1.ts, directorsV1.ts, contract music-videos

## Acceptance criteria

A 5-min song gets >= 5 places and >= 2 wardrobe looks per lead; the call sheet shows logline, motif and song map; old iris build still renders the call sheet.

## Test steps

—

## Thread
2026-12-15T13:21:24+05:30 aquib N: created ticket, status: - -> open
2026-12-15T13:22:00+05:30 aquib N: linked decision D-134 (Feature flags only gate user-facing availability; quality and prompt fixes ship directly)
2026-12-15T17:27:17+05:30 aquib N: status: open -> approved
2026-12-15T17:42:25+05:30 aquib N: Built, uncommitted. Treatment adds a motif and one outfit change per lead on songs >=150s (bible.wardrobeActs; stills, clips and the frame gate dress each section in its act's outfit). Places scale with length (>= 1/min, <= 1/45s, never below the director's range, never above section count): 5 min -> 5-7. A self-review pass (same model step) rewrites cliche/repeating sections and keeps reprises rhyming; fails soft. Call sheet/poll add motif; outfit changes appear as section notes. Tests: directorSkillsV1.test.ts. Not done: hero shots on choruses (cutPlan already holds the hook), continuity bible beyond the look bible.
