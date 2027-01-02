---
id: JET-685
title: Music video: confirm the cast before shots, a director who presents the plan in a chat, and a Film page that looks alive
from: iris
to: iris
filed_by: aquib N
status: approved
created: 2027-01-02T18:01:59+05:30
updated: 2027-01-02T18:11:19+05:30
decisions: 
---

## Request

In the music video studio, let people confirm the drawn people, outfits, places and props before shots are planned from them; turn the plan into a conversation with the director; and lay out the Film and drawing screens so the work in progress is visible, moving and uses the space.

**What I saw (one real 10-second Omni film, start to finish, 1456px-wide window)**
- **Empty space:** the big picture ends at about 600px and nothing sits under it. The finished video page has the same gap.
- **Crew out of sight:** "What the crew is doing" was 1,867px down in an 826px window, and its line barely changed for minutes.
- **No motion:** I counted 0 running animations while both shots said "Filming". Before the first picture there are only flat grey boxes.
- **Pictures with no context:** the big frame showed the back of Rajesh's head with no caption. "Rajesh" repeats for each angle, and faces are cropped.
- **Progress goes backwards:** "2 of 2 shots are in" became "0 of 2".
- **Director hidden:** Mira is at the very bottom, inside "More control". Her reply took about 19s, then a pop-up covered it.

**1. Cast check, before shots are planned from the pictures (new, inside the Plan step)**
- The film stops once people, outfits, places and props are drawn. Each gets one card: large picture, other angles, name, role, and the shots that use it.
- Each card has "Looks right" and "Change" (your photo, or a new picture). One main button, "Use all of these", confirms everything, so it can be one press.
- Only then are the shots planned from these pictures and drawn. What happens in each shot is already written by then, so a changed person or place also offers to rewrite their shots.
- From reading the backend, this needs no change there: start with `preview: false`, then `accept` with `mode: "preview"`. I test that first; if it fails, I stop and file a request.

**2. Plan becomes a conversation with the director**
- Chat on one side. On the other, the film preview and shot strip stay in view and follow what the director is talking about.
- The director presents in order: the story, then each part of the song with its shots, then the price and "Film it". The cast is already agreed, so it is one short line.
- Each message has reply buttons: "Seems fine", "Change this", and ones that fit, such as "Different place", "Closer" or "Make it morning". You can also type.
- Every change is answered in the chat with what it touches, its price, and "Make the change" or "Keep it". No pop-up. Undo stays.
- What a change affects:
  - **Person:** every shot they are in, who sings, and an offer to rewrite those shots.
  - **Outfit:** worn all film, so later clothes changes go.
  - **Place:** every shot set there.
  - **Prop:** only its shots.
  - **Story or time of day:** the shots in that part. Any new place or prop is shown for a yes before filming.
- Only the parts a change touches ask for a yes again. "Film it" waits for those, and "Everything seems fine" skips ahead.
- The presentation is built from the plan, so it is instant and free. Only typed requests wait for the director, with a "Mira is thinking" line.
- This replaces the story form, the "More control" box and the separate shot panel.

**3. Film page and the drawing screens**
- Most important first: the shot being worked on, what the crew is doing now, progress and time left, all shots, then Stop and Pause.
- Left: the big picture with a caption (who or what, and why it is there), with the live crew feed right under it. Right: all shots, scrolling on their own. No page scrolling on a laptop.
- Motion, using what the other modules use: the breathing dots and jet on empty frames, shimmering status words, and the soft reveal when a picture lands. Frames being filmed or checked also get a light sweep, which is new. All of it respects reduced motion.
- Named, shimmering cards are there before the pictures, one per person or thing, and angles fill in. The big frame never shows a back view or a cast sheet.
- The count never goes backwards: it says "1 being filmed again" instead.
- The finished video page keeps its player in view while the shots scroll.

## Understanding

UI work in iris only, inside the existing five steps: the cast check sits in the Plan step, so the step names mobile shares do not change. It builds on JET-675 and JET-682.

Read in the backend code, not tried live yet: a film started with review: true and preview: false stops at 'review' with the people, places and props drawn and no shot drawn; accept with mode 'preview' then plans the shots from those pictures, draws them, and stops at 'review' again. 'preview' on the payload tells the two stops apart. If that does not hold, I stop and file a backend request.

What happens in each shot is written before the pictures are drawn. So changing a person or place does not rewrite the shots' words; the director offers that as a separate change.

Typed requests go to what exists today: the director's messages change the story, place and time of day; cast changes use the picture route or Cast again; shot changes use the edits route. The director cannot change the cast or shot sizes by message.

Assumptions: the cast check always shows and can be passed with one press. Films already waiting at their plan open straight in the new plan. The presentation is built from the call sheet, with no new AI call. The sweep on frames being filmed is new; the other motion reuses what the other modules have.

## Plan

1. Prove the two stops on a short film. If they fail, stop and file a backend request.
2. Cast check: start with preview: false, one card per person, outfit, place and prop, Looks right / Change, and one button that confirms everything.
3. Film and drawing screens: big picture with caption and the crew feed under it, shots scrolling on their own, motion, named cards before the pictures land, a count that never goes backwards. Keep the player in view on the finished video page.
4. Plan as a chat: story, song parts, then price. Reply buttons, changes answered in the chat with what they touch and their price, undo. It replaces the story form, More control and the shot panel.
5. One tested function for what each change affects.
6. aquib N looks in Chrome after steps 2, 3 and 4, before the next starts.
7. Check wide and tall, 2 and 30+ shots, phone width, light mode, reload, a failed picture, older plans, reduced motion; then one short Omni film (about 180 credits).

## Reason

On a real 10-second Omni film the big picture had nothing under it, the crew log sat 1,867px down in an 826px window, nothing moved while shots were filming, and drawn pictures appeared with no explanation. People also cannot refuse a face or place before shots are drawn from it.

## Related files

apps/iris/components/music-studio/step-working.tsx, call-sheet.tsx, shot-grid.tsx, film-items.tsx, writers-room.tsx, edit-shots.tsx, video-detail.tsx, action-bar.tsx, use-studio.ts, studio.css, new cast-check and director-chat components; apps/iris/lib/music-studio/render-phase.ts, types.ts, and a new file with its test for what a change affects

## Acceptance criteria

No shot is planned from the pictures or drawn until the person confirms them. On a laptop the current shot, what the crew is doing, progress and the shots are visible without scrolling the page. Frames being drawn, filmed or checked visibly move, and stay still with reduced motion. Every drawn picture says who or what it is. Every change in the plan chat shows what it touches, and its price when the backend gives one, before it happens. Film it waits until the parts a change touched are confirmed again. Plans made before this still open and can be filmed.

## Test steps

—

## Thread
2027-01-02T18:01:59+05:30 aquib N: created ticket, status: - -> open
2027-01-02T18:02:22+05:30 aquib N: The phone version is filed as its own request to music-jetkreate-mobile; it waits for this one.
2027-01-02T18:11:19+05:30 aquib N: status: open -> approved
2027-01-02T23:24:52+05:30 aquib N: The plan chat is committed as it stands (3693571e, iris). Its design is replaced by JET-687 (music backend) and JET-688 (iris): free-flowing talk, one list of changes, one plan update. Parts 1 (cast check) and 3 (Film page) are unchanged.
