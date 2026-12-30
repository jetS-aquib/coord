---
id: JET-667
title: Tell the apps when lip sync can be used: per model, per song, and the price with it on
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-30T16:42:16+05:30
updated: 2026-12-30T17:12:03+05:30
decisions: D-176
---

## Request

Give web and mobile everything they need to show the Lip sync switch honestly, without naming a model in the app.

## Understanding

Both apps already have the switch (JET-606, 608) and already send lipSync: true. They wait for one field that the server does not send. Three things are missing. (1) Which models can: no lipSync on GET /models. (2) Which songs can: an instrumental, typed lyrics or a song with no separated voice is refused only when the film starts. (3) The price: POST /estimate ignores lip sync, but singing shots are shorter and each also sends a voice video, which BytePlus is reported to bill for as well. All fields are optional and only added, so the installed app is unchanged. The field for models is data in the live catalog, so publishing it is what turns lip sync on, and that waits for JET-568 to pass. This request can be released before that with nothing visible. A person needs Advanced and Seedance switched on for them to see the switch; that stays as it is. Assumption: whether the singer has a photo is still settled on the call sheet, as today.

## Plan

1. Contracts first: api-models.md and api-music-videos.md.
2. GET /models: lipSync: true on a clip option whose catalog row has the new capability 'video.lip_sync'. Left out if this server cannot do it (face registration not set up).
3. The start of a film checks the same capability, so the switch and the film cannot disagree. Publishing it on a model whose adapter cannot take a voice is refused.
4. GET song-read: optional lipSync: { ready, reason?, message? }. reason is no_words, typed_lyrics or no_vocals; message is ready to show. Also echoChoice: true once a person's echo choice moves lips (after the echo rules), so the apps can hide a choice that does nothing. One function gives this answer and the 400 at the start of a film, which gains code lip_sync_unavailable.
5. POST /estimate: optional lipSync: true. The prices then count singing shots with their voice video. 400 with the same code on a model that cannot.
6. The clip cost log and the credits held at the start use the same price.
7. Do not publish the catalog change here. It is the last step of JET-568, on its own yes.

## Reason

The switch is built in both apps and stays hidden until the server says who can use it. Without the song and price answers, people would turn it on and be refused, or see a price that is too low.

## Related files

src/services/models/userModelsV1.ts, stepsV1.ts, catalogV1.ts, src/pipeline/direction/directV1.ts, src/modules/musicVideo/v1/songReadReplyV1.ts, choicesRoutesV1.ts, src/utils/tokenLogger.ts, .coord/contracts/api-models.md, api-music-videos.md

## Acceptance criteria

With today's catalog every answer is the same as before. With the capability on Seedance in a local catalog, both apps show the switch, a song without words says why it cannot, and the estimate with lip sync on is within 15% of what a planned film reserves. The installed-app test passes unchanged.

## Test steps

1. Open a song with words in Iris. In the browser's network tab, `song-read` has `lipSync: { ready: true }`.
2. Open an instrumental: `ready: false`, a reason and a message.
3. Go to the Story step: no Lip sync switch, and prices as before.

## Thread
2026-12-30T16:42:16+05:30 aquib N: created ticket, status: - -> open
2026-12-30T16:49:49+05:30 aquib N: status: open -> approved
2026-12-30T16:58:53+05:30 aquib N: linked decision D-176 (Echoes never move lips in the first lip-sync release)
2026-12-30T16:58:53+05:30 aquib N: Echo choice decided: off for the first release. So do not send echoChoice now; the field is only described in the contract for later. Price: BytePlus bills the seconds of the voice video as well as the clip, at 6.40 USD per million tokens and 21,600 tokens a second at 720p (checked 2026-12-24). A 7 s shot is about 1.94 USD against 1.62 today. Third-party pages also report a minimum charge for short shots.
2026-12-30T17:10:07+05:30 aquib N: Built, not committed. The clip price: a singing second counts as 1.196 plain ones at every size, because BytePlus bills the voice video too but at the lower with-video rate (checked again 2026-12-30 on outside pages; its own page would not load). On 12 saved songs the quoted ceiling is within 8% of what a film would hold.
2026-12-30T17:12:03+05:30 aquib N: status: approved -> in_progress
2026-12-30T17:12:03+05:30 aquib N: status: in_progress -> review — Committed 52c9607, not pushed. The switch stays hidden until the catalog change at the end of JET-568.
