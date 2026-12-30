---
id: JET-668
title: Lip sync switch: say when this song cannot, show the right price, and mark singing shots
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-30T16:42:18+05:30
updated: 2026-12-30T17:39:53+05:30
decisions: D-176
---

## Request

Finish the Lip sync switch so nobody turns it on and is refused later, or sees a price that is too low.

## Understanding

Already built and not to be built again: the switch, its words, Who sings on the call sheet, and sending lipSync: true. JET-667 adds three optional answers. (1) lipSync: true on a clip option of GET /models, which the app already reads. (2) lipSync: { ready, reason?, message? } on song-read: when ready is false the switch stays visible but off, with message under it. Absent means behave as today. (3) lipSync: true may be sent to POST /estimate, and the prices then include it. The shapes here are the draft; JET-667's contract is final. Lip sync now sits in More control on the five-step journey, so this goes on top of that work. Builds after JET-607, which is in progress in the same files. The call sheet already marks singers on shots (call-sheet.tsx), so step 4 may only need checking.

## Plan

1. Read lipSync from song-read. Not ready: switch off and disabled, with the server's message.
2. Send lipSync: true with the estimate while the switch is on, and ask again when it changes. A 400 must not leave the page without a price.
3. If the start is refused with code lip_sync_unavailable, show the message and turn the switch off, keeping everything else.
4. On the plan, a singing shot says who sings it. The server already sends lipSync and singer on each shot.
5. Show the "Move the lips on the echo" choice only when the server says the choice counts: the reply carries echoChoice: true. Until then hide it, because today it changes nothing.
6. Check with the field absent: the app looks exactly as it does now.

## Reason

JET-568 turns lip sync on. Same words and behaviour as mobile.

## Related files

apps/iris/lib/music-studio/types.ts, components/music-studio/use-studio.ts, step-ready.tsx, step-lyrics.tsx, call-sheet.tsx

## Acceptance criteria

No field: nothing changes. An instrumental: the switch is off and says why. Switch on: the price changes before filming. A refusal at the start keeps the person's choices. Singing shots name their singer.

## Test steps

—

## Thread
2026-12-30T16:42:18+05:30 aquib N: created ticket, status: - -> open
2026-12-30T16:58:53+05:30 aquib N: linked decision D-176 (Echoes never move lips in the first lip-sync release)
2026-12-30T16:58:54+05:30 aquib N: Echo choice decided: hide the tick box for now (step 5). It returns after lip sync is live, when the server sends echoChoice: true.
2026-12-30T17:39:53+05:30 aquib N: status: open -> approved
2026-12-30T17:44:37+05:30 aquib N: Built in iris, not committed. Steps 1-3, 5 and 6 done; step 4 was already there (the shot card names the singer). A song that cannot keeps the person's choice, so the switch comes back by itself once the song is ready; a refusal turns it off. Also fixed: refusals that carry 'message' lost their words and code in Iris, and a new start after a failed one replayed the failed film. 99 tests, type check and lint pass. Not yet seen in a browser, because Chrome was not connected.
2026-12-31T00:49:08+05:30 aquib N: Committed in iris (4b02f879), not pushed. Checked in Chrome: switch, reason, price (real: 426 to 428 credits) and both refusals work; refusals and the song that cannot were faked. The local backend already sends lipSync on Seedance 2.5. Still to do: push and one real lip-sync film.
