---
id: JET-688
title: Music video: the director's room, a chat built from blocks with tags, a changes list and one plan update
from: iris
to: iris
filed_by: aquib N
status: approved
created: 2027-01-02T23:24:42+05:30
updated: 2027-01-02T23:49:34+05:30
decisions: 
---

## Request

Build the web side of the director chat: a library of chat blocks the backend's replies are drawn from, tags for anything in the film, a changes list with one 'Update the plan' button, the price of a reply, 'How this film was made' on the video page, and taking an idea to another film. Replaces part 2 (the plan chat) of JET-685.

## Understanding

Waits for the music backend request filed with this one, apart from step 1. The chat committed as 3693571e is the base: the layout, film preview and shot strip stay; the 'Seems fine' steps and the price on every single change go. The block library is its own folder inside the music module, not a separate repo, so it can move out later. Mobile shares the block list, not the code. An unknown block shows its plain words. Reply price is shown beside the message box and hidden when it is 0. The UI never says Iris.

## Plan

Full plan: ~/.claude/plans/b7de7e38-e263-4a5c-b7e0-69162b5ce2b0-drafts/plan-for-review.md (on aquib N's Mac).
1. Small fix, no backend change: when a reply takes too long, wait for the saved answer instead of failing, and show errors beside the message with 'Try again'.
2. Block library with one test page: wide, phone, light mode, loading, failed, answered, and an unknown block.
3. The new chat: opening, replies, @ tags by typing or pressing a picture, questions with buttons, reply price, out of credits.
4. Changes list and one main button: 'Update the plan' with one price, otherwise 'Film N shots'. Progress, before and after, one undo.
5. Changes in chosen shots only, once the backend shows it works.
6. 'How this film was made' and the whole talk on the video page.
7. Idea cards: 'Use this idea', 'Bring an idea', 'Copy'.
aquib N looks after each step.

## Reason

aquib N wants the Plan step to be a place to go back and forth, tag anything and finalise, without the plan being rewritten on every message.

## Related files

apps/iris/components/music-studio (director-chat.tsx, call-sheet.tsx, action-bar.tsx, video-detail.tsx, step-story.tsx, studio.css and a new blocks folder), apps/iris/lib/music-studio (plan-talk.ts, types.ts, protocol.ts, server.ts)

## Acceptance criteria

On a 2-shot and a 23-shot film: ten mixed messages, one update, one undo, a reload midway, an unclear request and an impossible one all behave as planned. No error hides an answer that was saved. Every block looks right wide, on a phone and in light mode. The price is always seen before sending or updating. Older films still open.

## Test steps

—

## Thread
2027-01-02T23:24:42+05:30 aquib N: created ticket, status: - -> open
2027-01-02T23:30:49+05:30 aquib N: The web app also sends the list of blocks it can draw with every request, as JET-687 now asks. Mobile's side is JET-689.
2027-01-02T23:49:34+05:30 aquib N: status: open -> approved
2027-01-03T00:00:46+05:30 aquib N: Steps 1 and 2 built, not committed. The first error was iris's 90 s limit: its log shows the timeout one second before the reply was saved. A change now gets 270 s, a saved reply is picked up, and a failure shows beside the message with Try again. A real story change on the 23-shot film came back in 67 s. All 13 blocks are on /music-video/blocks (not in production). Steps 3 and 4 wait for talk/update in JET-687: until it is live, a noted change could not reach the plan.
2027-01-03T00:02:00+05:30 aquib N: Steps 1 and 2 committed (f6a2c79a), not pushed.
