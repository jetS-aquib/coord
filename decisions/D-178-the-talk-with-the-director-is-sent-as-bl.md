---
id: D-178
title: The talk with the director is sent as blocks, and never changes the film until one update
date: 2027-01-02
status: active
superseded_by: 
repos: music-jetkreate-backend, iris, music-jetkreate-mobile
tickets: JET-687
---

## Context

A story message to the director rewrites the whole shot list before it answers. On a 23-shot film Iris showed an error while the answer was saved here. Each request was also its own change, price and redraw.

## Options considered

1) Make director/messages faster and keep one edit per message. 2) New talk routes beside the old ones: replies as blocks, agreed changes in a list, one background update for the whole list. 3) Let each app build its own chat from plain text replies.

## Decision

Option 2. Blocks say what, never how it looks. Apps say which types they draw; any other type becomes a question when it has buttons, and words when it does not, with the same text and buttons. Buttons come from a fixed list. Every message has a key, so sending it again never repeats or charges twice. An update is saved as one edit, so the existing undo takes it back. No new render status. One flat price per reply, which can be 0 (decided by aquib N).

## Reason

Web and mobile get the same director from one place, and a new kind of reply needs no app release. One fallback rule is easier to keep right than a stand-in per type. The live mobile build uses the old routes, and an unknown render status breaks it.

## Consequences

Two chats exist until the apps move over; old lines show at the start of the new talk, but new ones do not show in the old chat. An update is never charged above the price shown, so we carry any difference. Undoing an update does not return what was paid. A person, outfit or prop in some shots only is not offered until tested.
