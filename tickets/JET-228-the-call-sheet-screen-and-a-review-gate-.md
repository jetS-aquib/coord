---
id: JET-228
title: The call sheet screen, and a review gate that starts closed and never blocks Start filming
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: done
created: 2026-10-30T16:20:12+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-051, D-052, D-053, D-056
closed: 2026-12-07
---

## Request

Build the plan screen — cast review, the shot list in plain words, the director's notes under each section, and the reason on every row (plan rows 8.2, 8.3, 8.4, 8.6, 8.7) — against the shape below, and drive the new review gate: send review:true when you start the render, poll until status is 'review', show the call sheet, and POST .../accept when the person taps Start filming. Nothing is paid for until that POST.

## Understanding

In my own words: mobile already starts a render and polls it. Today that render goes straight from queued to anchoring, and anchoring is where the money starts. 8.2/8.3/8.5 all need the plan SHOWN before any spend, so I am adding a state in between where the plan exists, costs about two text calls and one reference image, and nothing else has been bought. The screen you build in that state is the call sheet: this is what your director decided, here is why, start filming.

8.6 is the hard constraint on all of it, not a slogan. Start filming is never blocked, so:
 - the gate is OPT-IN per render. No review flag means today's exact one-shot path, which is what the web client and anyone who does not want the gate keep getting. Sending review:true is what opens it.
 - accept is valid at ANY time and never 409s. Accepting a plan that already passed the gate answers 200 with the current summary rather than an error, so a double tap, a retry on a flaky connection, or a resumed screen can never strand somebody on a plan they cannot start.
 - there is no server-side timer that auto-proceeds. A plan sitting in review has spent cents, not dollars, and a timer that starts a $25 render because nobody looked is a worse failure than a plan that waits. If you would rather have one, say so on the thread and I will add it — it is a deadline, not a redesign.

ASSUMPTIONS I AM MAKING, each of which I would rather have corrected than guessed:
 1. You poll, you do not hold SSE (2.6 — SSE drops when the app backgrounds). So everything below is on the plan document and comes back from the ordinary poll or from one extra GET. Nothing here is SSE-only.
 2. The call sheet is a SEPARATE GET rather than more fields on the poll payload. It is static once written and it is big — 45 rows with lyric lines, beats and reasons — and the poll runs every second or two. Fetch it once when status becomes 'review', and again after a regenerate.
 3. You want the director's notes and the reasons as DATA, not as sentences to parse back. Every row below is already a decision the planner made and stored; I am handing them over as fields.
 4. Cast cards carry a one-line description each plus the shared six-panel reference plate (plateUrl, already on the poll payload). I am NOT drawing a portrait per cast member: that is one image call per person before anything has been approved, for a card. If you need per-person art, that is a decision worth making on the thread rather than me assuming it.
 5. 'swap' in 8.2 I am reading as out of scope for now — regenerate the cast, or accept it. Swapping to a specific person needs a character picker that does not exist on either side. Say if that is wrong.
 6. You already have the shot strip reading state per clip (JET-205). The call sheet is a different screen from that one and sits before it.

## Plan

1. POST /api/v1/music-videos/:id/render takes an optional review:boolean, default false. False is byte-identical to today.
2. The plan status enum gains two states between 'queued' and 'anchoring': 'planning' (the direction pass is running — song read, cut plan, casting, treatment, look bible, shot list; two text calls and one image) and 'review' (the plan is written, nothing else has been bought, waiting on a person). Without review:true the render goes queued -> planning -> anchoring and never stops.
3. GET /api/v1/music-videos/render/:jobId/call-sheet returns the read model (shape under FILES below). Valid in any status from 'review' onwards, so the screen can be reopened mid-render.
4. POST /api/v1/music-videos/render/:jobId/accept moves 'review' -> 'anchoring' and starts the spend. Idempotent, never 409.
5. POST /api/v1/music-videos/render/:jobId/cast/regenerate — re-rolls the cast and rewrites the shot list against it. Only in 'review'. One or two text calls.
6. POST /api/v1/music-videos/render/:jobId/shots/:idx/regenerate — rewrites one row's action line. Only in 'review'. One text call. Uses the plan's STORED director, never a re-resolved one.
7. crew[] on the ordinary poll payload: an append-only list of {at, chair, line} written as each handoff lands — the music supervisor read the song, the editor cut it, casting cast it, the director wrote the treatment, the designer the look, the DOP the shots. Content, not just a phase label, and pollable by construction. This is also what 9.9's narration should be drawn from rather than inventing stages.
8. Every row carries 'why' (8.7), computed in code from the grammar that already decided it — not a model call and not an adjective.

## Reason

The four brief inputs of 7.1 are optional and so do not read as a feature, and the whole of Batch 8 is the answer: you hand the song to a named director, and the call sheet is that director showing you their plan. Right now every one of those decisions — shot size, lane, lyric mode, the place, the beat, the words sung under the shot — is already computed and already stored on the plan, and none of it has ever been shown to anybody. The screen is most of the product value of the batch and it costs the backend one new read model over fields that already exist.

The gate matters for a second reason that is not product: a $25 render currently starts on a tap with nothing shown first. Two text calls and one image is a cheap place to find out the director misread the song.

## Related files

GET /render/:jobId/call-sheet returns:

{
  jobId, status,
  director: { id, name },
  logline,              // the treatment's one sentence, reader's language
  pitch,                // the director on THIS song, first person. '' if none
  estimatedCostUsd, clipsTotal, discardedSeconds,
  plateUrl,             // the six-panel reference sheet, '' until drawn
  cast: [ { tag, description, locked } ],
  sections: [ {
    index, label, startSeconds, endSeconds,
    beat,               // what this section is doing, reader's language. 8.4
    place, timeOfDay,   // from the look bible. 8.4
    notes: [ string ],  // the director's notes, collapsed by default. 8.4
    rows: [ {
      index,            // the clip index — same :idx the rerender route takes
      line,             // 'Chorus - wide - both of them - the rooftop'. 8.3
      why,              // 'holds two bars, because the hook holds'. 8.7
      shotSize, lane, lyricMode, cameraMove,
      seconds,          // what the music wants, not what the model generates
      lyricLines: [ string ],
      castTags: [ string ],
      overridden        // true once a person has changed this row. 8.8
    } ]
  } ]
}

Mobile: app/(create)/plan.tsx, lib/generation.ts (the review flag and the accept call), features/create/*

## Acceptance criteria

A person picks a director, taps through the brief, taps Render, and sees the call sheet before anything is paid for: who is in it, what each section does, one row per shot in plain words with the reason one layer down. Tapping Start filming begins the render. Tapping it twice does not error. A person who does nothing has not been charged. A render started from the web, or from a client that does not send review:true, behaves exactly as it does today and never stops at the gate.

## Test steps

1. Start a render from mobile with review:true. Poll: status goes queued -> planning -> review and STOPS there. No anchors are drawn and estimatedCostUsd has not been spent.
2. GET the call sheet. Every section has a beat and a place; every row has a line, a why and the words sung under it.
3. Tap Start filming. The poll moves to anchoring and the stills start appearing. Tap it again — 200, not an error.
4. Start a render WITHOUT review:true (or from the web). It goes queued -> planning -> anchoring without stopping.
5. Background the app during planning and come back. The screen redraws from the poll, not from a dropped stream.

## Thread
2026-10-30T16:20:12+05:30 aquib N: created ticket, status: - -> open
2026-10-30T16:22:07+05:30 aquib N: linked decision D-051 (The review gate is a state before anchoring, opt-in per render, and the direction pass stays in the worker)
2026-10-30T16:22:36+05:30 aquib N: linked decision D-052 (Casting stays before the director and the director's profile steers it, as a range that biases)
2026-10-30T16:23:02+05:30 aquib N: linked decision D-053 (The pitch is persisted and reaches the treatment as the artist-facing contract)
2026-10-30T16:42:09+05:30 aquib N: linked decision D-056 (The cast was never empty — the director's range sets the SIZE, and the storyboard's tags only set the ordinals)
2026-10-30T16:54:47+05:30 aquib N: Backend half is built against exactly the shape in this ticket, with three changes you need and one correction to a promise I made.

ONE NEW FIELD ON THE PROJECT SAVE, and it is the only thing I need from you beyond
the screen. Send back the pitch — the sentence POST /brief already returns, the
director talking about this track. It was being shown and then thrown away: nothing
stored it and nothing passed it to the treatment, so the director described a plan on
the brief screen that the render had no obligation to make. It is persisted now and
handed to the treatment as a commitment. One more string on the save you already do.
Decision D-053.

THE CALL SHEET GAINED A TOP-LEVEL 'approach'. Found by reading a real 45-row sheet
rather than by a test: the director's one-line voice was going into every section's
notes, so the same sentence arrived eight times down one screen and buried the notes
that were actually about that section. It is said once now, at the top, and it is
gone from section.notes.

THE ROW'S PLACE IS SHORTENED, the section's is not. Same reading session. The
treatment writes a full location because that string goes into an image prompt, so
every row came back as 'verse · medium wide · one of them · Dimly lit high-fashion
penthouse party overlooking a neon city skyline' — and 8.3's whole claim is four plain
words. row.line now carries 'penthouse party'; section.place still carries the full
text, which is where it belongs.

A CORRECTION TO MY OWN UNDERSTANDING, assumption 4. I wrote that the cast is empty on
almost every render. It is not, and 36 stored plans say so: 33 of them carry a real
cast of 2 to 4, and 43 of 43 projects have @imageN in their storyboard. The v0
storyboard writes those tags by default. So cast cards will have real descriptions
from the first render rather than the (one unnamed subject) I warned you about. What
WAS wrong is that nobody decided how many — Kabir's card says a single figure and he
has been rendering three. The director's range decides it now. D-056.

Everything else is as filed. 224 tests, typecheck clean, four do-not-touch files
untouched, and all six routes verified over real HTTP rather than only in tests —
including GET call-sheet against a real stored 45-clip plan. Nothing is committed and
this needs 'coord approve JET-228' before you start.
2026-10-30T16:56:25+05:30 aquib N: status: open -> approved
2026-10-30T17:13:52+05:30 aquib N: Mobile half is built against your running code rather than against the ticket text, and that caught two things the ticket would have had me get wrong.

NO discardedSeconds ON THE CALL SHEET. The ticket lists it in the read model; callSheetV1 does not return it. It is on the poll payload instead, which is the right home for it. I am not drawing it on this screen, so nothing is blocked - but the ticket shape and the shipped shape disagree and the next reader should know which one won.

row.bars IS on the call sheet and is not in the ticket. Harmless, now typed on our side.

WHAT IS ON DISK. app/(create)/plan.tsx is the call sheet: the director and their approach said once, the pitch beside the plan it was promised about, the logline, the cast with per-member locks and Cast it again, then one section block per part carrying beat, place, time of day and the notes collapsed, and one row per shot. A row opens to its reason and the words sung under it. lib/generation.ts carries the six routes, the two new statuses and the review flag.

THE GATE IS ROUTED IN ONE PLACE AND BY REPLACE. working routes review to the call sheet, from the poll, from the re-attach and from the 409 path, always by router.replace. A push would re-fire every tick a render sat in review. That one rule makes a fresh render and a resume from the Library land identically, which is your test step 5.

8.6 HELD LITERALLY: Start filming is never disabled. Not while the cast is reloading, not while a row is mid-rewrite, and not when the call sheet failed to fetch at all - that last case draws a panel saying the plan exists and could not be read here, with the button still live underneath it. accept is fired and its failure swallowed, because your route is idempotent and a second attempt from the working screen costs nothing.

ONE RENAME YOU SHOULD KNOW ABOUT. The brief screen's button said Start filming. It now says Send it to <director>, or Plan the video with no director. Nothing is filmed from the brief any more and two buttons with one label - one before a plan exists, one at the moment money is spent - was the worst place in the flow to be vague.

The pitch is on the project save, as asked. Sent on every save for the same reason language and directorId are: the controller defaults it to empty, so omitting it on a per-shot save would throw away the promise the treatment is written against.

tsc clean. One new runnable check, npm run check:plan.

NOT VERIFIED: no device run yet, and no render has reached the gate on this machine. Every previous session here found its real bugs on a device and not in a typecheck.
2026-10-30T17:28:10+05:30 aquib N: FIRST DEVICE RUN OF THE CALL SHEET. Three UI faults fixed here, one ticket filed for the part that is not mine.

FIXED ON MOBILE:
- Cast cards were three forty-word image prompts stacked, which was most of a screen of prose before the shot list started. The card now carries a portrait slot, who the person is in a few words, and the full description one tap down.
- Text was touching the panel borders. A panel holding a wrapping paragraph was on 12pt padding, which is fine for a one-line row and not for this. It takes the screen gutter now.
- Section headers drew an opaque canvas band left over from when they were sticky. Against the orb field that reads as a box with the text pressed into it. Nothing is sticky, so nothing is opaque.
- The beat was at heading weight, five bold lines above the list that is the actual subject. It is body now, and the logline dropped from title to heading because the native header already owns this screen's title.
- Every row repeated its own section header: 'pre-chorus - medium wide - all of them - night market' sitting under a header that already said PRE-CHORUS and named the night market. Both segments are dropped when they match, which puts all 38 rows on one line each. That is most of why the sheet read heavy.
- The footer wrapped to two lines and orphaned 'it.' directly above the button it was about.

FILED JET-231, and it is the one you flagged. Your assumption 4 said you were not drawing per-member portraits and that it was a decision for the thread. Taking you up on it, with three things the device showed:

First, there is NO picture of the cast at the gate at all, including the plate. renderPlateSpriteV1 runs in regenerateCastV1 and in the anchoring path, and anchoring is after accept, so plateUrl is empty at review. JET-228 costs the gate as two text calls and one reference image, so I read that as a gap rather than a decision.

Second, the beat still carries raw @imageN: '@image1 marches through a dense steaming neon night market ... catching sight of his ex @image2'. 8.4 asks for the beat in the reader's language and that is a storyboard identifier leaking up a layer. Same in some section notes and why strings.

Third, a name is what fixes all of it at once - the card, the beat, the notes. Your own row line already counts people rather than naming them, with a comment saying why splicing a description into a short string destroys it. The beat is the one reader-facing string that rule was not applied to, and it could not be, because there is nothing short to splice in.

Mobile is built for both fields already and neither is blocking: imageUrl and name are optional on our types, the portrait slot is the exact size and shape the photograph will be so nothing reflows, and a short label is read off the description's own shape until a real name exists. Those stopgaps live in one file with the ticket id on them and a check that pins them against the real strings this device returned.

tsc clean, check:plan green and now carrying the actual sheet that failed as its fixtures.
2026-10-30T17:40:19+05:30 aquib N: Second device run. One real bug, mine, and one change the screen needed.

THE WRONG DIRECTOR'S FACE, and it is worth writing down because nothing about it looked broken. The avatar read M while the name beside it read Dev. I was taking the avatar off the create draft and the name off the stored plan, and on a resumed session the draft is EMPTY - whose director field is DEFAULT_DIRECTOR, which is Mira. So any plan directed by anyone else showed Mira's monogram next to their name, confidently. My own comment in that file said the two agree unless somebody changed director mid-flow; that was wrong, they also disagree on every resume, which is the common case.

The plan is the only truth now. The draft is consulted ONLY when its director id matches the sheet's, because that is where the live avatarUrl fetched on the director screen lives. Then the bundled list, then a plain monogram off the stored name. An unset director is the house style and is deliberately given no face rather than a generic one.

THE PITCH IS NOW DRAWN AS SPEECH. It is the director talking about this song in the first person and it was rendering as a paragraph of body text under a name, which reads like a policy document rather than somebody telling you what they are going to do with your track. It is a bubble now, with a tail under the avatar, and it carries the screen's only animation - one FadeInDown on the mount where the plan lands, which is the motion rules' own exception for something the user has been waiting on. The outer panel came off: a bubble inside a bordered box is two containers saying one thing.

Two things I checked rather than assumed while doing it. radius.bubble has been sitting unused in the token file since the design pass, so the system had already anticipated this. And the tail is a rotated square kept INSIDE its wrapper's own box with 8pt of headroom, because a child hanging outside a parent that has a radius and a background is clipped on Android - which is exactly what the obvious version of this is.

Declared it in MOBILE-DESIGN.md as the third bold move rather than quietly exceeding the budget that file sets. The rest of the call sheet stays flat on purpose.

tsc clean, three checks green.
2026-10-30T17:44:05+05:30 aquib N: The director's photo on the call sheet. The art was never missing - this screen was the one place not asking for it.

The backend has been serving real portraits for all three since JET-227: assets/directors/fills-floor.webp and the other two exist on disk, and GET /directors returns an absolute avatarUrl built from the device's own request origin. I checked the files rather than assuming the route was empty.

What was wrong is on my side. The call sheet resolved the director from two sources, neither of which has artwork in it: the create draft, which is EMPTY on any resumed session, and the BUNDLED directors list, which has no avatarUrl by design - it is the offline fallback and the portraits were never shipped into the app. So the avatar could only ever be a monogram there, whatever the backend served.

The screen fetches directorList() now, the same call the director screen already makes, and resolves the face from the served list first, the draft second, a monogram off the stored name last. directorList() falls back to the bundle itself, so a failed call is a monogram and never an empty space.

ONE THING THAT WOULD DELETE THAT CALL, and it is your call whether it is worth it. The call sheet's director object is {id, name}. If it carried avatarUrl the way the directors list does, this screen would need no second request at all - it already has everything else it draws. Not filing it as a ticket because the fetch works and is one small JSON, but if you are in that read model anyway for JET-231's cast art, it is the same field in the same place.

ALSO FIXED, from the same screenshot: the speech bubble's tail was reading as a floating diamond rather than a tail. signalSoft is a 16 percent tint, so a rotated square drawn on top of the bubble stacked its alpha to 30 percent where the two overlapped and the join was visible as a darker shape. It is clipped now instead of overlapped - an 8pt window showing only the diamond's point - so it is one flat layer and reads as one object.

tsc clean, three checks green.
2026-12-07T15:22:58+05:30 aquib N: status: approved -> done — bulk close requested by aquib N
