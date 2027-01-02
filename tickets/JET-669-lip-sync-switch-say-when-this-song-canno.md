---
id: JET-669
title: Lip sync switch: say when this song cannot, show the right price, and mark singing shots
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: review
created: 2026-12-30T16:42:21+05:30
updated: 2027-01-02T17:08:05+05:30
decisions: D-176
---

## Request

Finish the Lip sync switch so nobody turns it on and is refused later, or sees a price that is too low.

## Understanding

Already built and not to be built again: the switch, its words, Who sings on the call sheet, and sending lipSync: true. JET-667 adds three optional answers. (1) lipSync: true on a clip option of GET /models, which the app already reads. (2) lipSync: { ready, reason?, message? } on song-read: when ready is false the switch stays visible but off, with message under it. Absent means behave as today. (3) lipSync: true may be sent to POST /estimate, and the prices then include it. The shapes here are the draft; JET-667's contract is final. Lip sync now sits in More control on the five-step journey, so this goes on top of that work. The build in the stores sends no lipSync and is unchanged. Best built with or after JET-609.

## Plan

1. Read lipSync from song-read. Not ready: switch off and disabled, with the server's message.
2. Send lipSync: true with the estimate while the switch is on, and ask again when it changes. A 400 must not leave the page without a price.
3. If the start is refused with code lip_sync_unavailable, show the message and turn the switch off, keeping everything else.
4. On the plan, a singing shot says who sings it. The server already sends lipSync and singer on each shot.
5. Show the "Move the lips on the echo" choice only when the server says the choice counts: the reply carries echoChoice: true. Until then hide it, because today it changes nothing.
6. Check with the field absent: the app looks exactly as it does now.

## Reason

JET-568 turns lip sync on. Same words and behaviour as web.

## Related files

src/lib/models.ts, src/lib/generation.ts, src/features/create/clip-model.ts, src/app/(create)/ready.tsx, lyrics.tsx, plan.tsx

## Acceptance criteria

No field: nothing changes. An instrumental: the switch is off and says why. Switch on: the price changes before filming. A refusal at the start keeps the person's choices. Singing shots name their singer.

## Test steps

Needs a server with lip sync on, and a video model that can do it (Seedance 2.5 today).

1. Pick a song with no words. On "Which story?", open More control: Lip sync is off, cannot be turned on, and says why.
2. Pick a song with words and turn Lip sync on. The credits beside "Make the plan" change before anything is filmed.
3. Make the plan. Under each singing shot it says who sings ("Arjun sings"); open the shot and it says so again.
4. Change who sings under "Who sings". The names under the shots follow.
5. If the server refuses lip sync at the start, the screen says why and that we turned it off. Try again starts the film with every other choice kept.
6. Open Lyrics and correct a line: there is no "Move the lips on the echo" choice (D-176).

## Thread
2026-12-30T16:42:21+05:30 aquib N: created ticket, status: - -> open
2026-12-30T16:58:53+05:30 aquib N: linked decision D-176 (Echoes never move lips in the first lip-sync release)
2026-12-30T16:58:54+05:30 aquib N: Echo choice decided: hide the tick box for now (step 5). It returns after lip sync is live, when the server sends echoChoice: true.
2027-01-02T16:35:12+05:30 aquib N: status: open -> approved
2027-01-02T16:43:35+05:30 aquib N: status: approved -> in_progress
2027-01-02T16:43:35+05:30 aquib N: Built on mobile, not committed yet, same as web's JET-668. Test steps are filled in. The singer comes from the render's shots, not the call sheet, as on web.
2027-01-02T17:08:05+05:30 aquib N: Committed on mobile as 86a502c, not pushed.
2027-01-02T17:08:05+05:30 aquib N: status: in_progress -> review
