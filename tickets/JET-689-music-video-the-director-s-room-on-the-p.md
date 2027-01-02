---
id: JET-689
title: Music video: the director's room on the phone, a chat built from blocks with tags, a changes list and one plan update
from: iris
to: music-jetkreate-mobile
filed_by: aquib N
status: open
created: 2027-01-02T23:30:49+05:30
updated: 2027-01-02T23:30:49+05:30
decisions: 
---

## Request

Bring the new director chat (JET-687 backend, JET-688 web) to the phone, so a talk started on either app continues on the other:

1. The phone's own set of chat blocks, drawn from the shared block list.
2. Tags for any shot, person, outfit, place, prop, part of the song or lyric line.
3. The changes list and one 'Update the plan' button with one price and one undo.
4. The price of a reply before sending, hidden when it is 0.
5. 'How this film was made' on the finished film, and taking an idea to another film.

This replaces part 2 (plan as a conversation) of JET-686. Its cast check and filming screen stay there.

## Understanding

Same behaviour as the web, laid out for a phone, not a copy of it. The director, tags, changes, prices and saved talk live in the music backend; the phone draws them and sends back actions. The web components cannot be reused, because this app is React Native. Only the block list in api-music-videos.md is shared.

With every request the phone says which blocks it can draw, so an installed older version never gets one it cannot act on. New mixes of known blocks need no app release; a new kind of block does.

It starts after the JET-687 contract is written and aquib N has accepted the web version, so the design is settled once. Assumed, not checked in the mobile code: the changes list fits best as a sheet that slides up, and the parts JET-686 names (writers-room, edit-bar, film-items, picture-sheet) can be reused. The live build keeps using today's endpoints.

## Plan

1. Read the contract and the finished web version, then correct this plan.
2. Block set with one test screen: loading, failed, answered, long text, and an unknown block.
3. The chat: opening, replies, questions with buttons, reply price, out of credits, and 'Try again' beside a failed message.
4. Tags: press a picture, or type @ and choose from a list.
5. Changes list, 'Update the plan' with progress, before and after, and one undo.
6. 'How this film was made', the whole talk, and idea cards.
7. Check iPhone and Android, small screens, the keyboard open, reduced motion, leaving and coming back midway, and a talk moved between web and phone.

## Reason

Both apps open the same films, so a talk, its changes and its prices must match on both. JET-686 still describes the older chat design.

## Related files

src/app/(create)/plan.tsx, src/features/create (writers-room.tsx, film-items.tsx and a new blocks folder), src/lib/generation.ts, and the finished film screen

## Acceptance criteria

A talk started on the web continues on the phone with the same messages, changes and prices, and the other way round. Every block in the list can be read and acted on, or is replaced by a simpler one. Ten mixed messages, one update and one undo work on iPhone and Android. The price is always seen before sending or updating. Leaving the app midway loses nothing. Older films and plans still open.

## Test steps

—

## Thread
2027-01-02T23:30:49+05:30 aquib N: created ticket, status: - -> open
