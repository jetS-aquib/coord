---
id: JET-569
title: Soul: a performance map from the vocal, story shots that act, cuts that breathe, Google-first routing
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-18T02:50:45+05:30
updated: 2026-12-30T16:11:13+05:30
decisions: D-174
---

## Request

Make videos feel human: read how the vocal is performed (intensity, breaths, held notes) and let that drive the acting and where the cuts fall.

## Understanding

Revised 2026-12-30 against today's code. Smaller than before.

Already there, so taken out: hard cuts on the beat, faster in loud parts (EDIT_V2); a feeling for every person in every shot, shown as small physical signs and matched to how loud the song is there (the shot list's FEEL IT rule); how each action starts and ends (JET-649); the photo lead in at least half the shots with people (withLeadsInShotsV1), so old step 5 is dropped. Dropped earlier: Veo (one model per film, D-157) and handheld by default.
Moved: 'what the person wants' in story shots belongs to the story writer (JET-663). Which camera moves are safe belongs to JET-662.

What is still missing: nothing listens to HOW a line is sung. Loudness is the only signal, so a whispered line in a loud bar and a shouted one get the same acting, and a cut can fall in the middle of a held note.

Limits. Cuts stay on the beat: a breath only chooses between beats that are already allowed, it never moves a cut off the beat (cutPlanV1's rule). The edit keeps the rules of JET-657 and 658: no accidental repeats, nothing past a clip's good part, and a singing shot never fills another shot's place. A film already cut keeps its cut. While lip sync is off, mouths stay closed in performance shots, so acting there means eyes, breath, shoulders and body. Batch 8 (JET-568) needs 'a feeling per line' and takes it from this same map.

The map is one listen to the vocal track, kept beside the voices (JET-631), and uses the person's own lyrics when given (JET-629). No flag, no API change.

## Plan

1. Measure today first: shot length and motion of the Heroine film with scripts/rnd/analyzeVideo.ts. The numbers under Reason are from before hard cuts.
2. performanceMapV1 (song/): per line how strongly it is sung, the feeling, breaths, held notes and one short acting note. Kept per song, logged with a reason.
3. The acting note goes on the shot's row in the shot list, beside its loudness. No new call for each shot.
4. Cuts: among the allowed beats prefer the one nearest a breath, and do not cut inside a held note, in cutPlanV1 and in the smaller pieces of subShotPlanV1.
5. Story shots: eyes away from the camera; only performance shots may look at it.
6. Compare on three songs, old and new, marked blind. Count jumps and repeats too.

## Reason

Stakeholders: every video feels robotic, AI humans performing. Scoreboard (docs/rnd/baseline.json): median shot 6.4 s vs 0.88 s in the reference, motion 7.6 vs 26.8, soft crossfades on every cut.

## Related files

src/pipeline/song/performanceMapV1.ts (new), src/pipeline/song/voicesV1.ts, src/pipeline/planning/shotListV1.ts, src/pipeline/planning/cutPlanV1.ts, src/pipeline/assembly/subShotV1.ts

## Acceptance criteria

On two songs, against the version before: no cut falls inside a held note the map found, cuts are still on the beat, nothing repeats, and in blind marks the new film feels performed, not posed. Films already cut do not change.

## Test steps

On the local server.
1. In Iris, start a new film on Omni with two people and a story, and film it.
2. Watch the story shots: people look at each other, at what they do or at where they are going, not at you.
3. Shots where someone performs the song may still look into the camera.
4. A film that is already finished looks the same as before.

## Thread
2026-12-18T02:50:45+05:30 aquib N: created ticket, status: - -> open
2026-12-29T17:13:48+05:30 aquib N: Revised before approval, 2026-12-29: Veo dropped (D-157), no handheld by default (JET-650 numbers), hard cuts and action planning taken out because they are built.
2026-12-30T12:33:40+05:30 aquib N: Revised before approval, 2026-12-30, against the code: feelings per shot, faster cuts and leads in most shots already exist; story wants moved to JET-663, camera moves to JET-662; breaths only choose between allowed beats.
2026-12-30T12:37:55+05:30 aquib N: status: open -> approved
2026-12-30T14:23:50+05:30 aquib N: status: approved -> in_progress
2026-12-30T14:44:39+05:30 aquib N: linked decision D-174 (Cuts and shot lists do not follow a listen to the voice; story clips keep eyes off the camera)
2026-12-30T14:45:26+05:30 aquib N: Built smaller than planned, see D-174. The voice listen was tried and left out: it could not place held notes or breaths, and did not improve the shot list. What people see as posed was people looking into the camera; story clips now avoid it (11 of 16 to 2 of 16). 'Done when' about cuts, two songs and blind marks by a person is not met as written.
2026-12-30T16:11:13+05:30 aquib N: status: in_progress -> review
