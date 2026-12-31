---
id: JET-675
title: Music video studio: one UI and UX revamp of every screen, no backend changes
from: iris
to: iris
filed_by: aquib N
status: approved
created: 2026-12-31T12:17:13+05:30
updated: 2026-12-31T12:19:22+05:30
decisions: 
---

## Request

Revamp the look and the flow of the music video studio in Iris (/music-video), in one request, with no backend changes, so a first-time user gets from song to film without stopping to work out the screen. Then smoke test it with the negative cases, and release.

**Goal:** a first-time user gets from song to film without stopping to work out the screen.

**What I checked in Chrome:** Home, Song, Lyrics, People, Story, Plan, Filming, Wrap, a failed start and a finished video on desktop, with two real 10-second films: Omni (filming about 1 minute, 194 credits) and Seedance (filming under 5 minutes, 309 credits). Home, Song, Story and the finished video at phone width. Home and the finished video in light mode.

**How it works today:** every film stops at the plan, where the preview plays the stills with the song. There is no separate "film now".

**What is wrong today (audit of 2026-12-31)**

**Everywhere**
- **Too many styles:** 12 fixed text sizes plus 6 fluid ones, and over 30 spacing values. Small grey text is 3.7:1 in light mode (4.5:1 is the minimum).
- **Errors pile up out of sight:** one lost connection showed "Sign in", "We couldn't open your music studio" and "We have no story ideas" together, at the top of the page. Further down, the button just said "getting the price…" forever. When "Make the plan" failed, the errors cleared themselves seconds later, and nothing said the plan had not started.
- **Three prices for one film:** "about 264" on Story, "519 held" while planning, then 194 charged (Seedance: 426, 680, 309). Only small grey text on the Plan says 519 is the upper limit and the rest comes back.
- **Leaving is a trap:** "you can leave", but Home never refreshes. It still said "Drawing frames" after the plan was ready and waiting for approval. The film is an empty card with no picture or percentage.
- **Credits spent silently:** opening Story on a new draft took about 3 credits, and reopening that draft about 3 more, with no price shown.
- **The side card** repeats your choices on every step and takes a quarter of the width.

**Screen by screen**
- **Home:** your videos start about 1,040px down, below a promo and the looks. Films with the same name look identical in the sidebar. "Drafts" means two different things.
- **Drafts:** a draft left on Story reopened on People.
- **Song:** a file dropped before ticking the rights box is lost. Two waveforms show at once. A large empty gap pushes lyrics, title and shape below the fold. "Hook", "Extended" and "Use this range as hook" are not explained.
- **Lyrics:** editing one line shows about ten small controls. Save is at the top while a greyed-out Done sits at the bottom.
- **People:** the brightest button is "Skip this step". "Make the pictures" shows no price before you fill the form.
- **Story:** it asks "Which story?" with only one story on screen. "More control" makes the page 3,843px tall, over four screens. The model choice reads "Uses omni" and "costs more.. About 6× slower". "Make the plan" can stay grey for a while with no reason given. Quality and price sit in a plain dropdown; on Seedance, Standard and Best show the same price with no reason.
- **Making the plan:** it says "Starting your film" and "a few seconds", but took about 4 minutes, much of it at 1%. The new main button, "Leave it running", lands where "Make the plan" was.
- **Plan:** good question, "Does this look right?", but the story text outweighs the pictures. The same 2 shots appear three ways, with two play buttons. The shot cards sit below people, outfits, places, props and More control. "Change this shot" is faint grey text and its panel shows no price. The cost of filming is small grey text.
- **Filming:** two step bars, a percentage shown twice, a shot count, four quality counters and a log all report progress. The log drops rows and brings them back, so the page jumps. On Seedance it sat at 30% with nothing changing for at least 90 seconds. "1 of 3" frames sits beside "0 of 2" shots.
- **Wrap:** an extra page. Share and Save need another click on "Open your video", which repeats the same player and shots. The bill appears late and pushes the page down.
- **Failed start:** "Another video is still being made" offers only "Start a new video". No link to that video, no retry.
- **Finished video:** the same shots are listed twice, and changing one is below the fold. "Make another like this" is hidden in the "…" menu, and it drops the story and people and returns you to Song.
- **Phone:** song part names print over each other. The bottom bar takes over a quarter of the Story screen. The menu icon crowds the page heading. Text says "hover" and "click".

## Understanding

UI and UX only: no API, contract or backend change. If a fix turns out to need the backend, it becomes a separate request and is left out here. Done before batch 9, so editing (JET-607's second half) is built on the new page; aquib N agreed to this on 2026-12-31. aquib N approves the look of Song and Plan before the other screens change. Assumptions: the five step names stay, because mobile shares them; mobile and the older studio at /kreate/music-video are not included; no new UI library; lyrics, people, lip sync, editing and the bill keep working. The small fixes to use-studio.ts are part of this: keep a dropped file, retry a failed price, refresh Home while a film runs, reopen a draft on the step it was left on, and keep the story and people in Make another. Not known yet: whether the app can know the price of the automatic story pitch (about 3 credits) before it runs. If it cannot, say in words that it uses credits, and file a backend request for the number.

**Design rules**

- **Text:** 5 sizes from the app's own scale (12, 14, 17, 22, 28), 3 weights. Monospace for times only. Inputs are 16px on phones.
- **Space:** 8, 16, 24, 32, 48, 64, with 4 only inside controls. Controls are 40px high, 48px on touch.
- **Look:** keep D-130 (neutral buttons, violet accent). Swap the module's own buttons, switches, menus and dialogs for the app's shared ones. No new UI library.
- **Every screen:** one question, one main button, errors shown once and next to what failed, price beside any button that spends credits, and the same loading, empty and error patterns.

**What it must not break**

- The five step names stay, because mobile shares them (JET-609). `use-studio.ts` and the API calls keep their behaviour, except the small fixes above.
- Built work keeps working: lyrics (633), people (626, 644), lip sync (606, 668), editing and the bill (615, 618).
- Batch 9's edit-by-timestamp (607) gets a reserved place on the finished video page; it is not built here.
- Not included: the older studio at `/kreate/music-video`, and mobile. Wording changes go to mobile as a note.

## Plan

1. Capture every screen and state, using made-up data where a real one costs credits.
2. Build the rules above, then redo **Song and Plan** first. **You approve the look here before I continue.**
3. Song, People, Lyrics, Story: keep the dropped file and ask for rights after. One waveform. One Save when editing lyrics. A failed price offers "Try again". Clear names for song parts. One choice per person card. "More control" becomes Look, Lyrics and Filming. Quality becomes visible choices with prices.
4. Plan, Filming, Wrap: one shot list with one preview. One progress view that never jumps, with the details closed and an honest wait time. One price line: the usual cost, the most it can cost, and that the rest comes back. Wrap and the finished video become one page. A failed start links to the running film, and offers a retry when the draft still exists.
5. Home and finished video: Home refreshes by itself while a film is running, and a plan waiting for approval says "Ready for you"; what needs you first, then your videos, then looks. Thumbnails and dates in the sidebar. One "Unfinished" list. One shot list, with "Change this shot" in view.
6. Phone layout, wording ("1 shots", "Every shot flowed into the next" on a one-shot film), keyboard, contrast, light mode and light motion, then a second audit against the first.
7. Smoke test: wrong or oversized file, no rights, silent song, failed read, no story ideas, low credits, refused price or start, failed shots, offline, reload mid-step, double click, full drafts, expired sign-in, long and Hindi titles. One more real film only with your yes.

Skills: Use what is installed: impeccable, the better-* set, frontend-design, emil-design-eng and find-animation-opportunities. Add one: Vercel's `web-design-guidelines`, as a second checker. I read its contents before installing. aquib N agreed to adding it.

## Reason

The module works end to end, but the audit and two real films showed it is hard to follow: unclear prices, progress that jumps or looks frozen, a Home page that never says a plan is ready, and too many styles. It should be right before release and before editing is built on top.

## Related files

apps/iris/components/music-studio/ (all screens, music-studio.css, use-studio.ts), apps/iris/lib/music-studio/, apps/iris/app/(tools)/music-video/page.tsx, shared parts in apps/iris/components/ui/

## Acceptance criteria

- A first-time user can go from song to a finished film without help, on desktop and at phone width.
- 5 text sizes, 3 weights and the 8-point spacing scale in the module; all text at least 4.5:1 in light and dark.
- One main button per screen, and errors shown once, beside what failed, with a way forward.
- Every button that spends credits shows the price, or says credits are used when no price is available. Filming shows the usual cost, the most it can cost, and that the rest comes back.
- Home updates by itself while a film runs, and says when a plan is waiting for approval.
- Progress never makes the page jump, and gives an honest wait.
- One shot list per screen. Share and Save are on the first page after filming.
- A dropped file is never lost. A draft reopens on the step it was left on. Make another keeps the story and people.
- Type check, lint and all tests pass. The second audit beats the first, and every negative case in step 7 has been tried.

## Test steps

1. Open `/music-video`. Home should show your films and any that need you near the top.
2. Press "New video" and add a song. Song should keep the file, ask for permission after, and show one waveform.
3. Go through People and Story. Each screen should ask one question and have one main button, with the price beside it. (Opening Story on a new draft can use about 3 credits.)
4. Open a film that is waiting at Plan. The preview, the shot's text and the row of shots should all show without scrolling. The next arrow changes the shot; "Change this shot" opens beside the preview.
5. Open a finished video from "Recent". It should have one player and one list of shots.
6. Costs credits: make one short film from song to finish. Filming should show one progress view that does not jump.

## Thread
2026-12-31T12:17:13+05:30 aquib N: created ticket, status: - -> open
2026-12-31T12:19:22+05:30 aquib N: status: open -> approved
2026-12-31T12:46:24+05:30 aquib N: Steps 1 and 2 are built in iris, not committed: before pictures of every screen, the design rules (components/music-studio/studio.css), and new Song and Plan screens. Checked in Chrome with made-up data only. Waiting for aquib N to approve the look before any other screen is touched.
2026-12-31T12:49:21+05:30 aquib N: aquib N approved the look of Song and Plan. The other screens are next.
2026-12-31T13:19:02+05:30 aquib N: Steps 3 to 7 built in iris, not committed: every screen is on the new design rules. Wrap and the finished video are one page, Filming has one progress bar and one shot list, Home updates itself every 15 seconds, drafts reopen on their step, and Make another keeps the story and people. Second check done (keyboard, contrast, phone, wording, motion), and the error cases were tried in Chrome with made-up data. Type check, lint and 101 tests pass. Not done: a real film, a real upload, and playing from a shot on a real video. Waiting for aquib N to look.
2026-12-31T13:36:53+05:30 aquib N: Plan screen changed after aquib N's look: the shot's text now has the wide column beside the preview, with Words and Place as labelled lines, and the shots under it; the preview stays in view while scrolling. The waiting screen says this part takes a few minutes even for a short film. The slow pictures are filed as a backend request. Checked in Chrome with made-up data. Not committed.
2026-12-31T13:47:05+05:30 aquib N: Plan screen rebuilt after a second look: preview, short shot details and one strip of all shots fit one window without scrolling. Long text is under Show more. Checked with made-up data. Not committed.
2026-12-31T13:54:28+05:30 aquib N: Committed in iris (ae4ab4fa), not pushed. Test steps filled in. Still to do before handing back: one short real film.
