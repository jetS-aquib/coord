---
id: JET-686
title: Music video: cast check before shots, the director presents the plan in a chat, and a livelier filming screen, like Iris
from: iris
to: music-jetkreate-mobile
filed_by: aquib N
status: review
created: 2027-01-02T18:02:22+05:30
updated: 2027-01-02T23:35:19+05:30
decisions: 
---

## Request

Bring JET-685 (iris) to the phone, so a film started on either app behaves the same:

1. **Cast check:** before shots are planned from the drawn pictures, show each person, outfit, place and prop once, with its angles, name, role and shots. "Looks right" or "Change" on each, and one button that confirms everything.
2. **Plan as a conversation:** the director presents the story, then each part of the song with its shots, then the price, with reply buttons such as "Seems fine" and "Change this". Each change is answered in the chat with what it touches and its price before it happens.
3. **Film and drawing screens:** the shot being worked on and what the crew is doing now are visible without scrolling, frames being drawn, filmed or checked visibly move, every picture says who or what it is, and the shot count never goes backwards.

## Understanding

Same flow and rules as JET-685, laid out for a phone; not a copy of the web layout. It should start after the iris version has been looked at and accepted, so the design is settled once.

The phone starts films with review: true and preview: true today ((create)/working/[id].tsx), and plan.tsx already calls acceptPlan with 'preview' or 'film'. The two stops need no backend change as far as the backend code shows; JET-685 proves it first, and this waits for that.

One thing matters as soon as iris ships: a film started on iris can be opened on the phone while it waits at the cast check. It is at 'review' with no shots drawn. I have not checked what the phone shows then. It must not offer to film past the check without saying so.

The pieces exist here already: film-items, picture-sheet, writers-room, who-sings, edit-bar and drawn-pictures (JET-683). I assume they are reused, and that the five step names stay. I read only parts of the mobile code, so the plan below is a proposal.

## Plan

1. First, and on its own if needed: open a film waiting at the iris cast check and make the phone show it correctly.
2. Start films with preview: false, show the cast check at the first stop, then acceptPlan(jobId, 'preview').
3. Turn plan.tsx into the director's conversation, reusing the writers' room, edit and singer parts. Use the same rules as JET-685 for what each change affects.
4. Working screen: crew line by the big picture, motion on busy frames, captions, and a count that says "1 being filmed again".
5. Check iPhone and Android, small screens, reduced motion, leaving and coming back, and plans made before this.

## Reason

Both apps open the same films, so a film that waits for the cast on one must make sense on the other. The design is in JET-685.

## Related files

src/app/(create)/plan.tsx, src/app/(create)/working/[id].tsx, src/lib/generation.ts, src/features/create/film-items.tsx, writers-room.tsx, drawn-pictures.tsx, shot-strip.tsx, narration.ts

## Acceptance criteria

A film waiting at the cast check opens correctly on the phone whichever app started it. No shot is drawn before the cast is confirmed. Every change shows what it touches, and its price when the backend gives one, before it happens. While filming, the current shot and crew line are visible without scrolling and busy frames move. Plans made before this still open and can be filmed.

## Test steps

1. Start a new music video on the phone. It stops with "Is this who and what you pictured?": every person, outfit, place and prop with its sides, and no shot drawn yet. Press "Looks right" on one; the line above the button counts it.
2. Press "Use all of these". The shots are drawn, then the director presents the story. Press "Seems fine", then "Closer" on the first part. The answer says which shots change and the credits, and nothing changes until "Make the change".
3. Press "Undo" under that change. Only that part asks for a yes again. Close the film and open it again: the talk is still there.
4. Press "Everything seems fine", then "Film N shots". The shot being filmed and the line beside the director are in view, busy frames move, and the number never goes down when a shot is filmed again.
5. Open a film in Iris that waits at the cast check, then the same film on the phone: it opens at the cast check. Open an older plan: it opens in the chat and can be filmed.

## Thread
2027-01-02T18:02:22+05:30 aquib N: created ticket, status: - -> open
2027-01-02T23:17:19+05:30 aquib N: status: open -> approved
2027-01-02T23:18:38+05:30 aquib N: status: approved -> in_progress
2027-01-02T23:24:52+05:30 aquib N: Please do not build part 2 (plan as a conversation, step 3 of the plan) from this text: the design changed today. The director chat now comes from the backend as blocks with tags, a changes list and one plan update, see JET-687. Parts 1 (cast check) and 3 (film and drawing screens) still stand and can go ahead. Part 2 gets rewritten once JET-687 has its contract.
2027-01-02T23:30:49+05:30 aquib N: Part 2 (plan as a conversation, step 3 of the plan) has moved to JET-689, which replaces it. What is left here: the cast check, the filming and drawing screens, and the checks.
2027-01-02T23:35:19+05:30 aquib N: status: in_progress -> review
2027-01-02T23:35:19+05:30 aquib N: Built on the phone, not committed yet. The plan's instant Shorter and Longer buttons are gone, as in Iris: the chat cannot change a shot's length.
