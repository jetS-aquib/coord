---
id: JET-642
title: Picture maker: a real person's one photo becomes a full set, whole body from the front, side and back
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-29T12:52:14+05:30
updated: 2026-12-29T14:14:42+05:30
decisions: 
---

## Request

When someone uploads one photo of a real person, make a detailed set of that person, as we already do for a made-up person, and use it in stills and clips.

## Understanding

Today a real person's set is their own photo plus empty clothes, front and back. We never draw them, by our own rule (D-159). A made-up person gets face, front, side and back (JET-635).
This changes that rule in one way: their own photo stays the face picture and is never redrawn, but we also draw their whole body from three sides, matched to the photo. The person must approve the set before a film uses it, as today.
Assumptions: (a) approving this request approves the test and the rule change if the test passes; the decision that replaces that part of D-159 is written only then; (b) consent is still required, once per face; (c) one photo cannot show what is behind them, so the back and any clothes outside the photo are our guess, and the screen says so; (d) an outfit photo they bring still wins over the body pictures, as today; (e) sets made before stay as they are; (f) if the drawn body does not look like them, we keep today's empty clothes and tell the dev.

## Plan

1. Test first, on Google credits: 2 or 3 team photos chosen by the dev, with their consent. Draw front, side and back. The dev judges the likeness. Stop here if it fails.
2. Draw front from their photo, then side and back from front, with the photo sent each time.
3. Check each drawn face against the photo; draw once more if it differs, and do not keep or charge one that still differs.
4. Films use the photo for the face and the one body picture that fits the shot, on the path JET-635 built.
5. One real Omni film test: they appear once per shot and look like themselves. Any Seedance test needs its own yes with the amount.
6. Price is three drawn pictures instead of two. Update api-elements.md so older apps still work. New decision.

## Reason

This is the biggest gap in the rich pictures idea: the people who matter most, the users themselves, get the thinnest set.

## Related files

src/pipeline/casting/pictureMakerV1.ts, src/pipeline/prompts/makerPromptsV1.ts, src/pipeline/casting/referencesV1.ts, .coord/contracts/api-elements.md

## Acceptance criteria

The dev says the drawn front, side and back look like the person in 2 or 3 real photos. Their own photo is unchanged. In a test film they appear once per shot, in the same clothes. The price shown is the price charged. Older sets and made-up people work as before.

## Test steps

1. Start this backend, then use the picture maker with one photo of a real person (Iris people and places cards, or POST /api/elements/made with the photo and consent).
2. You get their own photo as the face, plus Front, Side and Back, whole body.
3. Front and Side look like them. A drawing that does not is left out, says so, and is not charged.
4. A made-up person from words still gets four drawn pictures.

## Thread
2026-12-29T12:52:14+05:30 aquib N: created ticket, status: - -> open
2026-12-29T13:06:42+05:30 aquib N: status: open -> approved
2026-12-29T13:30:52+05:30 aquib N: Built, not committed. Likeness test on 2 team photos: front, side, back drawn; check right 24 of 24 (12 right people, 12 wrong). 8 Omni test clips: once per shot, same clothes. Weakest: photo 1 in a full-length shot, small face. Waiting for the dev to judge likeness; the decision replacing part of D-159 is written only after that.
2026-12-29T14:14:42+05:30 aquib N: status: approved -> in_progress
2026-12-29T14:14:42+05:30 aquib N: status: in_progress -> review — Committed f90ebc0, not pushed. The dev looked at the drawn sets and said they look fine.
