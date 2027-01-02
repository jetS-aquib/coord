# iris — aquib N

- **Current task:** JET-688, the director's room: steps 1 and 2 built, not committed
- **Status:** waiting on human
- **Blockers:** —
- **Last updated:** 2027-01-03T00:00:59+05:30

## Handoff notes

### 2027-01-03T00:00:59+05:30
JET-688 steps 1 (slow or failed answers) and 2 (block library, test page /music-video/blocks) built, NOT committed. Types, lint and 116 tests pass; a real story change on the 23-shot film came back in 67 s and was not applied. Next: aquib N looks and says commit. Step 3 (new chat) needs talk/update from JET-687 step 4, or a noted change can never reach the plan.

### 2027-01-02T23:31:04+05:30
JET-689 filed for mobile; it takes over the chat part of JET-686. JET-687 now has each app say which blocks it can draw. Next: aquib N approves, settles JET-684, and says where the backend work happens.

### 2027-01-02T23:24:53+05:30
JET-685: plan chat committed (3693571e), not pushed; types, lint and 113 tests pass. New design for the chat agreed: JET-687 (music backend, first) and JET-688 (iris). Noted on JET-686 that mobile should not build the old chat. Next: aquib N approves both and settles JET-684, which is uncommitted in the music backend and touches the same files. JET-685 still needs Test steps, then coord review.

### 2027-01-02T23:15:30+05:30

Session ended while on JET-598. Touched: plan-for-review.md. Nothing committed. (written automatically — no one said what is next)

### 2027-01-02T19:22:25+05:30
JET-685: Film page committed (057d1a42), not pushed. Plan chat written, NOT committed (director-chat.tsx, plan-talk.ts and its test, use-plan-talk.ts, call-sheet.tsx and others; writers-room.tsx removed). "Cast check test" went from the plan chat to a finished film: a change made and undone, a reload midway, a typed request, filming. Type check, lint and 113 tests pass. Not tried on a real film: changing a picture from the chat and its rewrite, cast again, who sings; reduced motion not looked at. Next: aquib N looks, commit on a yes, Test steps, then coord review.

### 2027-01-02T18:56:16+05:30
JET-685: cast check committed (26b3c3f2), not pushed. Film page and drawing screens written, NOT committed (step-working.tsx, film-live.tsx, film-watch.ts and its test, shot-grid.tsx, studio.css, quality.ts). Type check, lint and 110 tests pass. Seen in Chrome with stand-in data only (wide, tall, phone, light, paused, refused shot), not during a real film. Next: aquib N looks, then the plan chat (check JET-684 first), then one short real film.
### 2027-01-02T18:43:15+05:30
JET-685 part 1 (cast check) written in iris on feat/music-video, NOT committed. Both stops work on a real film ("Cast check test", mv_1798895095382_btyf05): it waited on the cast check, then accept with mode preview went on to plan and draw the shots. Type check, lint and 107 tests pass. Not tried on a real film: changing a picture, rewriting its shots, casting again. Next: aquib N looks at the cast check, then the Film page, then the plan chat.
### 2027-01-02T18:02:22+05:30
Audited Plan and Film in Chrome with one real 10-second Omni film (mv_1798892479331_u73tot). Filed JET-685 (iris) and the same for mobile; both wait for aquib N. No code changed. Next, once JET-685 is approved: prove the two stops (preview: false, then accept mode preview) on a short film, then build cast check, Film page, plan chat, with a look from aquib N after each.

### 2027-01-02T17:58:38+05:30

Session ended while on JET-598. Touched: plan-for-review.md. Nothing committed. (written automatically — no one said what is next)

### 2027-01-02T17:42:42+05:30
JET-682 committed in iris (19504760) on feat/music-video, not pushed. Next: a real film (needs a yes, uses credits) checks JET-675, 676, 677 and 682 together; pushing needs its own yes. JET-683 (mobile) waits for aquib N.

### 2027-01-02T17:11:45+05:30
JET-682 written in iris on feat/music-video, NOT committed (step-working.tsx, render-phase.ts, types.ts, studio.css, two test files). Type check, lint and 102 tests pass; Chrome with made-up pictures only. Filed JET-683 for the same on mobile, waiting for aquib N. Next: aquib N says commit; then a real film (needs a yes, uses credits) checks JET-675, 676, 677 and 682 together.

### 2026-12-31T14:10:15+05:30
JET-676 committed in iris (1e28c840) on feat/music-video, not pushed. Next: one short real film (needs a yes, uses credits) to check JET-675, 676 and 677; pushing needs its own yes.

### 2026-12-31T14:08:57+05:30
JET-676 (backend 6617265): iris now shows the price of three story ideas on People and Story, sends it with the request, and sends 0 when a draft is reopened on Story, so nothing is charged before a press. Type check, lint and tests pass; Chrome with made-up answers only. NOT committed. Next: aquib N says commit; then one short real film (needs a yes) to check JET-675, 676 and 677.

### 2026-12-31T13:54:28+05:30
JET-675 committed in iris (ae4ab4fa) on feat/music-video, not pushed. Test steps filled in. JET-677 (backend c572f9f) needs no change here: iris never used the dropped last still, and the wait text "a few minutes" is still true. Next: one short real film (needs aquib N's yes, uses credits) to check both, then hand JET-675 back; then batch 9.

### 2026-12-31T13:47:05+05:30
JET-675: Plan screen rebuilt again after aquib N's second look (call-sheet.tsx, studio.css .ms-plan-read). Preview, short shot details and a one-row strip of every shot now fit one window with no scrolling; long text is under "Show more"; "People and places" and "Change the story" are links at the top. Checked in Chrome with made-up data, not on a real plan. NOT committed. JET-677 (slow plan pictures) is go in the music backend; aquib N will say when it is done. Next: aquib N looks, then commit.

### 2026-12-31T13:36:53+05:30
JET-675: Plan screen relaid after aquib N's look (call-sheet.tsx, studio.css .ms-plan-read, one line in step-working.tsx). Shot text beside the preview, shots under it, preview sticky. NOT committed. Filed a backend request about the 3-minute picture wait on a 2-shot film. Next: aquib N looks again, then commit.

