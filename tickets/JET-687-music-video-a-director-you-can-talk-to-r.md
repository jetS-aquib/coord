---
id: JET-687
title: Music video: a director you can talk to, replies sent as blocks, and one plan update for all changes
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2027-01-02T23:24:40+05:30
updated: 2027-01-02T23:34:10+05:30
decisions: D-178
---

## Request

The Plan step becomes a place to brainstorm with the director. Talking never touches the film: agreed changes collect in a list, and the plan is rewritten once, when the person says so.

1. Quick replies, sent as a list of blocks the apps draw from their own components.
2. Tags: a message can point at shots, people, outfits, places, props, crowd, parts of the song and lyric lines.
3. A list of noted changes, kept with the film, that can be edited and removed.
4. One price, one update and one undo for the whole list, run in the background.
5. A flat price per reply, which we can set to 0 later.
6. Changes to a person, outfit or prop in chosen shots only.
7. Directors who talk like themselves.
8. The whole talk kept, a summary of the decisions after filming, and idea cards to take to another film.

## Understanding

Found on a real film (mvr_1798905293676_4e950091, 23 shots): sendDirectorMessageV1 runs proposeTreatmentEditV1, which writes the shot list for the whole song, before it answers. 'Give the story a stronger ending' ended in an error in Iris, whose proxy stops waiting at 90 s, yet the reply and edit_870dae50 were saved here. I read this as the time limit; I did not time the call or see the server log.

Blocks say what, never how it looks: no sizes, colours or code. First set: words, question with choices, picture with actions, pick one of several pictures, shots, before and after, item card (person, outfit, place, prop, crowd), suggestion, noted change, price with update, progress, idea card, problem with try again. Every block has a type, an id and plain words, so an app that does not know a type shows the words. Plain words are not enough for a block a person must act on (approve a picture, answer a question), so each app says with every request which block types it can draw. The server only sends those, and swaps an unsupported one for a simpler block with the same actions. An app that sends no list gets words and a question with choices only. Actions come from a fixed list (approve, change, try another, add, remove, answer, update, undo) and are checked again on the server. The model chooses blocks and names shots or items by id; the server fills in pictures and prices, and drops ids that are not in this film.

Charging, decided by aquib N: one flat price per reply asked for, shown before sending, built like storyPriceV1. Free: the opening, the walk through the plan, button presses that need no new answer, and failed replies. A retry never charges twice. Price 0 means free. New pictures and the update keep their own price.

Assumptions: the talk belongs here so web and mobile get the same director. Existing endpoints keep working as they are, because the live mobile build and Iris use them; this is added beside them. Ideas are shared only between a person's own films, without people or photos. The talk is private and never in a shared link.

Not known: whether an outfit or prop can differ in some shots only. Today an outfit picture is worn all film (setFilmPictureV1). Also what one reply really costs us.

## Plan

Full plan: ~/.claude/plans/b7de7e38-e263-4a5c-b7e0-69162b5ce2b0-drafts/plan-for-review.md (on aquib N's Mac).
Each step is shown to aquib N before the next.
0. Settle JET-684 first: it is uncommitted and changes shotListV1 and editStoryV1, which this uses.
1. Write the contract in api-music-videos.md: message with tags, the block types an app can draw, reply with blocks, actions, which simpler block stands in for each one, changes list, price, update, undo. Record the decision.
2. Quick reply: one model call, no shot list. Returns blocks and any noted change. Target under 8 s, measured. The message is saved before the call, and sending it again with the same key neither repeats nor charges twice.
3. Changes list kept on the plan: add, edit, remove; a newer wish replaces one that clashes, and the reply says so.
4. Price for the whole list, then one update in the background with progress: story changes in one shot-list call, shot changes merged, one redraw, one undo. A failed update leaves the plan as it was.
5. Reply price: measure the real cost over 20 or more replies, then aquib N sets the number. The price is readable before sending, and out of credits refuses the message without losing it.
6. Test one outfit and one prop in two shots only, on a short film. Stop and report if it does not hold.
7. Director characters: way of talking, opinions, what they avoid, how they disagree, in the director catalogue.
8. Keep the whole talk (today the newest 40 lines), decision summary on the finished film, idea cards, and starting a film from one.
Steps 1 to 5 are the first release; 6 to 8 follow.

## Reason

On a longer film a simple story request ends in an error while the answer sits unseen on the server. Each change also has its own price and redraw, which makes trying ideas slow. Mobile needs the same director, so the behaviour belongs in the backend.

## Related files

src/pipeline/direction/coDirectV1.ts, src/pipeline/direction/directorCatalogueV1.ts, src/pipeline/direction/directorProfileV1.ts, src/pipeline/run/editStoryV1.ts, src/pipeline/run/editFilmV1.ts, src/pipeline/planning/editsV1.ts, src/models/RenderPlanV1.ts, src/modules/musicVideo/v1/changeRoutesV1.ts, src/modules/billing (a reply price beside storyPriceV1.ts), .coord/contracts/api-music-videos.md

## Acceptance criteria

On the 23-shot film, ten mixed messages are answered without rewriting a shot, and the reply times are reported. Two clashing wishes leave one change. One update applies the whole list with one redraw, and one undo takes it all back. A reload or closed tab midway loses nothing. An impossible request gets a plain answer and the nearest thing. One reply charges once, a failed one nothing, a retry not twice, and price 0 charges nothing. Every picture and price in a block comes from the server. An app that lists only some blocks never gets one it cannot draw, and can still finish every step. The live mobile build and today's endpoints still work. The contract is updated.

## Test steps

—

## Thread
2027-01-02T23:24:40+05:30 aquib N: created ticket, status: - -> open
2027-01-02T23:30:49+05:30 aquib N: Changed before approval: each app now says which blocks it can draw, and the server swaps an unsupported one for a simpler block with the same actions. Added to the understanding, step 1 and the acceptance. Mobile's side is JET-689.
2027-01-02T23:31:33+05:30 aquib N: status: open -> approved
2027-01-02T23:34:10+05:30 aquib N: linked decision D-178 (The talk with the director is sent as blocks, and never changes the film until one update)
2027-01-02T23:34:10+05:30 aquib N: Step 1 written: 'The talk with the director (JET-687)' in contracts/api-music-videos.md, marked not live yet. No code yet. Waiting for aquib N to look before step 2.
2027-01-02T23:48:36+05:30 aquib N: aquib N agreed the contract and the five choices. The old director/messages chat needs no care beyond answering gracefully: it is left alone until step 4, then becomes a plain-text door into the new talk. Step 2 (quick reply) is built, not committed: last 144 replies on copies of a 23-shot and a 2-shot film, none failed, about 2 s usual, 8.7 s slowest, about 0.006 USD each.
2027-01-02T23:59:18+05:30 aquib N: Step 3 (buttons and the changes list) built, not committed. Contract: a button needs no key; the actions answer also has 'said'; PATCH changes only the words, and the words win at the update. Last 72 real replies: none failed, 2.2 s middle, 7.0 s slowest, about 0.007 USD each.
2027-01-03T00:13:26+05:30 aquib N: Step 4 (one price, one update, one undo) built, not committed. Real copies: 23 shots written in about 1 min 40 s, pictures about 1 min; undo put the plan back exactly. The old director/messages chat is now a plain-text door: edit is always null.
2027-01-03T00:22:19+05:30 aquib N: Step 5 (reply price) built, not committed. One setting, directorReplyCents, 0 for now as decided by aquib N. 454 real replies cost 0.61 cents on average, so 1 credit would pay for about 1.6.
