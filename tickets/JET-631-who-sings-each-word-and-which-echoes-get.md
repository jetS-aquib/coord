---
id: JET-631
title: Who sings each word, and which echoes get lips
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-28T00:47:26+05:30
updated: 2026-12-30T16:58:53+05:30
decisions: D-176
---

## Request

Know which singer sings each word, mark every echo, and decide lips for each echo on its own.

## Understanding

voicesV1 asks Gemini once, on the full mix, for one voice per line. Lines have no word times, an echo inside a lead line is lost, and every backing line is always silent. Change: listen to the vocal track, label by word where a line is shared, mark echoes as their own entries (whose voice, which words, when), and store for each one lips yes or no with the reason. Rule that stays: a voice moves only its own person's lips. The dev will settle which echoes get lips later, so every echo starts as no lips and the rule sits in one small function. Old saved plans keep working. Nothing changes when lip sync is off, and no film is made here. Assumptions: works with the plain vocal track, and better with the lead/backing split if that trial passes; costs one or two Google calls per song, logged with a reason.

## Plan

1. Tests first: duet, shared line, echo under a lead line, echo in a gap, crowd, unsure voice.
2. Use word times from the alignment; without them, label by line as today.
3. voicesV1: listen to the vocal track, return words and echoes; unsure stays unsure and is never lip-synced.
4. echoLipsV1.ts: one pure function that decides; starts as always no.
5. Hand lip sync (JET-568) the stretches to silence for each shot.
6. Script that scores singer and echo choices against the checked songs of JET-270, before and after.
7. After the dev's echo rules: change that one function, record the decision, then revise JET-568, which still says echoes are silenced.

## Reason

Batch 6 goal: singer and echo choices match a person's 9 times in 10. On the Bhojpuri test the man mouthed the woman's line.

## Related files

src/pipeline/song/voicesV1.ts,src/pipeline/song/echoLipsV1.ts,src/models/SongReadV1.ts,src/pipeline/direction/directV1.ts,scripts/rnd/

## Acceptance criteria

On the checked songs, singer choices match the person's 9 times in 10. The echo score is reported too, and counts once the echo rules are agreed. Plans without lip sync are identical.

## Test steps

—

## Thread
2026-12-28T00:47:26+05:30 aquib N: created ticket, status: - -> open
2026-12-28T00:51:50+05:30 aquib N: status: open -> approved
2026-12-29T17:13:48+05:30 aquib N: Checked 2026-12-29. Still needed. Changed since: word times are stored on newer reads (JET-640) and on given lyrics (JET-629), so step 2 has its input. Added: keep the voices with a person's own lyrics; today that song is listened to again on every plan. Lines marked doubtful on given lyrics are never lip-synced. JET-630 is parked, so this works on the plain vocal track. All 20 songs of JET-270 are reviewed, with singers and echoes, so step 6 can run.
2026-12-29T17:38:08+05:30 aquib N: Built, not committed. Correction to the note of 17:13: the 20 checked songs have no singer or echo marks. Every word is singer A with no echo, in every commit. So the 9 in 10 goal cannot be measured until a person marks them on the checking page. The scoring script is ready (scripts/rnd/voicesEval.ts). Repeat listens: singers mostly the same, echoes not.
2026-12-29T17:52:21+05:30 aquib N: Committed as e1c363f, not pushed. The dev chose on 2026-12-29 to rely on it as built and improve it later in JET-653 (parked). The 9 in 10 goal stays unmeasured until the checked songs carry singer marks.
2026-12-30T16:58:53+05:30 aquib N: linked decision D-176 (Echoes never move lips in the first lip-sync release)
