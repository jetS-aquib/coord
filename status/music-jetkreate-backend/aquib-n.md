# music-jetkreate-backend — aquib N

- **Current task:** JET-687 step 5 (reply price, 0 for now) built, not committed; waiting for a look before step 6, the outfit and prop test. Steps 2 to 4 committed (777ecc7, 0d60287, ee1169f), not pushed.
- **Status:** waiting on human
- **Blockers:** JET-262 is waiting on you: `coord done` once a flag-on vs flag-off render of the same song has been compared (its Test steps). D-075 was recorded empty by mistake and is superseded by D-076. JET-250 needs `coord done` after a blocked render is fixed through …/clips/fix end to end. JET-251 (mobile fix screen) needs `coord approve`, and is now unblocked. JET-249 needs `coord done` once a pause-then-instant-resume has been watched end to end. THE BOARD IS NOT SYNCING FROM THIS MACHINE — `.coord` push fails with `remote: error: inflate: data stream error (invalid distance too far back)`, 4 times since 23:10 on 2026-11-03. Nothing filed here reaches anyone until it is fixed, and that includes JET-242's review and D-067. `coord sync --resolve`, or the manual push in `coord fix`; it looks like a corrupt object on the remote, so do not force it. JET-242 needs `coord done` once a render is paused and resumed end to end. JET-243 needs `coord done` once demo, standard and hero have each rendered the same song — and read its thread first: the tiers do NOT differ in model, which half of its "done when" asked for. JET-244 stays OPEN after today — attestation is still unbuilt and the flag must be deleted, not just unset, before public launch (D-065). JET-246 needs `coord approve` — it is theirs to fix and the render that found it is still stitching. JET-245 needs `coord approve` — it is the seam threshold, and it should not start until two or three more 16:9 renders exist. JET-241 is mine to report and yours to close — `coord no 241`, the provider refuses 1:1 (D-064). JET-240 needs `coord done` once a gemini render is watched end to end. JET-232 is only now testable end to end: re-check a short portrait render before closing it. Two commits unpushed. JET-241/242/243 from mobile need `coord approve`. JET-232/233 need `coord done` (their halves landed; ours is now built too). JET-234 is mobile's to start — one line unblocks every render. 9.2 is the next real gap: generation still draws 16:9 clips whatever the frame says, so a portrait master is padded rather than composed. JET-225/226/227/231 need `coord done`. JET-228/229 need `coord approve`. Git hooks still not installed — `coord devsetup --hooks`.
- **Last updated:** 2027-01-03T00:22:19+05:30

## Handoff notes

### 2027-01-03T00:22:19+05:30
**JET-687 step 5 built, not committed.** billing/replyPriceV1: one flat price, `directorReplyCents` in the billing settings, 0 for now (aquib N's call). Charged once, when the reply is kept. 454 real replies: 0.61 cents on average, 1.5 at most.
**Also:** POSTs under /talk no longer need the minimum balance (`shownPriceGuardV1`); still rate limited, and refused for a locked account.
**Next:** step 6, one outfit and one prop in two shots only, on a short film. Stop and report if it does not hold.

### 2027-01-03T00:13:25+05:30
**JET-687 step 4 built, not committed.** talk/updateV1 (run, follow, undo), readChangesV1 (one model call for the whole list), applyChangesV1, billing/updatePriceV1; POST talk/update. The plan is the truth (`updating`, and an edit of kind `update`); the talk follows it. The update's AI calls carry no jobId, so they are off the film's bill; two rows charge it when done.
**Seen on real copies** (scripts/rnd/directorUpdate.ts, copies deleted): 2 shots 45 s + pictures 106 s; 23 shots 107 s + pictures 58 s. 3 of 4 changes in, "add two shots" back on the list with why, undo exact.
**Old chat:** director/messages is now plain words from the talk, `edit` always null. The mobile build in TestFlight and Iris use it: there a wish is noted but cannot be put in the plan until their new screens ship.
**Next:** step 5, the reply price. Also aiGuardV1 asks a minimum balance on free talk buttons and the opening.

### 2027-01-02T23:59:18+05:30
**JET-687 step 3 built, not committed.** pipeline/talk/pressV1.ts: POST talk/actions (add, remove, answer, approve), PATCH and DELETE talk/changes/:id. A pressed button is its own key, so the contract no longer asks for one. `said` added to the actions answer.
**Corrected from step 2:** the language fix did not hold (English messages still got Hinglish). The answer now names its language first: 0 wrong of 72. Also fixed: vague choices noted as changes (one left in 29 presses), and "dropped" said without dropping.
**Measured:** last 72 replies on six copies, none failed, 2.2 s middle, 7.0 s slowest, $0.0068 each.
**Checked:** tsc; whole suite; only the known 2 adminConsole and drawingV1 "lowers the total" fail.
**Next:** step 4. In the update the words of a change win over its shotIds and kind, since PATCH changes only the words. Step 5: aiGuardV1 still asks for a minimum balance on every POST under talk, free buttons and the opening too.

### 2027-01-02T23:48:36+05:30
**JET-687 step 2 built, not committed.** New src/pipeline/talk, models/DirectorTalkV1, v1/talkRoutesV1: GET talk, POST talk/messages, POST talk/open. Contract agreed by aquib N; the old director/messages chat is legacy and becomes a plain-text door into the talk at step 4.
**Measured** on copies of a 23-shot and a 2-shot film (scripts/rnd/directorTalk.ts, copies deleted): last 144 replies, none failed, about 2 s usual, 8.7 s slowest. About $0.006 a reply on gemini-3.6-flash, for the price in step 5.
**Learned:** a film's bill charges every call logged under its jobId, even `priced` ones, so replies are logged without a jobId. Names in the answer are enums; as free text the model rambled until the call timed out.
**Checked:** tsc; whole suite. Fails: 2 known adminConsole, and drawingV1 "lowers the total", which times out on a clean 59d3470 too.
**Next:** step 3: talk/actions (add, remove, answer), PATCH and DELETE talk/changes. Buttons show already but nothing answers them yet.

### 2027-01-02T23:34:11+05:30
**JET-687 step 1 written, no code.** The contract is 'The talk with the director (JET-687)' in contracts/api-music-videos.md, with its decision record. Next, once aquib N agrees: step 2, the quick reply (new talk routes beside director/messages; one model call, no shot list; measure it against 8 s), then steps 3 to 5, each shown first.

### 2027-01-02T18:55:00+05:30

**JET-684 steps 1 to 6 committed (59d3470), not pushed.** The film was made again from the same story: ~/Documents/jetkreate-rnd/directed-scenes-2027-01/film-2-directed.mp4 (job mvr_1798892635536_jet684, local database, $34.83) next to film-1-before.mp4. Decision D-177. The person accepted the new film for now and will come back to its faults: 1:22 she walks behind him instead of out of the gate; 3:42 the wall turns into a tree; 3:18 the passport is in two places; 3:21 the courier vanishes; the envelope changes design (2:23 to 2:51); day and night jump (3:23 to 3:33); table then charpai (0:00, 3:39); 1:40 he only stands, with an unplanned cut. Steps 7 and 8 not started.

### 2027-01-02T17:28:16+05:30
**JET-684 filed, no code changed.** Reviewed mvr_1798885182463_855a8e39 as a creative director. The story is lost between the script and filming: our shot rules ban handing objects over and two people in a close shot, and the camera is picked before the action. Plan, test clips and the film's data: ~/Documents/jetkreate-rnd/directed-scenes-2027-01 (plan.md first).
**Tested on Omni:** 12 clips and 5 stills, about 7 USD of Google credits. All six moments came through in both takes, judged from one frame per second. Faults: a scarf flew by itself, one unplanned cut, the passport changed colour.
**Next:** after approval, steps 1 to 6 of the request, plans only first, then the same story filmed on Omni at 720p.

### 2027-01-02T17:22:46+05:30

Session ended while on JET-667. Touched: plan-for-review.md. Nothing committed. (written automatically — no one said what is next)

### 2027-01-02T16:38:30+05:30
**JET-681 committed (9dfd56a), not pushed; seen on a real film** (mvr_1798885182463_855a8e39, 33 shots). All 33 reference pictures recorded with names and links. Shot list to first shot picture: 178 s, was 212 s on the 38-shot film. Reference pictures 95 s, was 166 s; scene planning 83 s, was 46 s. Different songs, so a guide only. tsc and the 459 casting, direction and run tests pass. Next: JET-682 (Iris) needs approval.

### 2026-12-31T14:53:48+05:30
**JET-681 built, not committed.** New `drawing` field on the film state and stream (casting/drawingV1.ts writes it, drawingOfV1 sends it); existing counts unchanged; contract updated. The library lookup now runs while the shot list is written, and each place's extra views start when that place is ready. Not timed on a real film yet. Iris has its own request to show it.
**Tried and dropped:** low thinking for the library lookup. 1 to 19 s, but 2 of 8 films got a different answer from the saved one.
**Checked:** tsc, both shards, only the 2 known adminConsole failures. storyIdeasV1.test.ts was unsteady (the last test's charge row landed late) and now waits.

### 2026-12-31T14:04:45+05:30
**JET-676 (6617265) and JET-679 (3c516cd) committed, not pushed.** JET-678 (video service, e4080e1) needs no change here: our code never names a transition. 676: `POST /music-videos/price/story-ideas` (free, never starts a song read, 0 when the ideas are kept); story ideas now cost one flat price from a usual call (billing/storyPriceV1.ts, shared with made pictures through shownPriceV1.ts), and nothing when none could be written. `credits` on `/story-ideas` is optional. Contract updated. Iris still has to show it.
**679:** the scene plan names background things without colour or material; the retake wording is written looking at the opening still; the clip check asks separately whether vehicles, buildings and big objects are the still's own (kind `scenery`: one retake, never dropped).
**Measured:** shot 2 of mvr_1798703787191_f876b4bf refilmed on Omni: old plan words 2 of 2 turned silver, new 6 of 6 stayed blue. The check flagged both known bad takes and none of 34 other clips. A "keep its look" line in the filming prompt did nothing, so it is not in. One of the 6 opened on the reference portrait, which the existing photo check covers.
**Left out of 679:** step 5, comparing the takes again after a retake; the new check already runs on both.

### 2026-12-31T13:50:24+05:30
**JET-677 committed (c572f9f), not pushed.** New casting/filmPicturesV1.ts starts each reference picture as soon as what it is matched to is drawn: cast sheet, portraits, people; places and their views; props and crowd; the scene plan waits for the last two only. directV1 and stillsV1 both call it. filmSetsV1 is split into people, things and places. The still after the last shot is no longer made (motionPins has pinned shots at their start only since JET-557); films that have one keep it, and quotes count one still less.
**Measured** on copies of mvr_1798703787191_f876b4bf, run at the same time: old 123 + 52 = 175 s, new 111 + 21 = 132 s and 94 + 17 = 110 s. All stills passed the frame gate. About 1.84 USD of Google credits before the stills. The copies are deleted.
**Not done from the plan:** step 3, drawing only the views the shots use. The scene plan picks the view after seeing all of them, and saved films use all four.
**Checked:** tsc; both shards, the 2 known adminConsole failures, plus one audit-log test there that failed once and passed twice alone. 36 prompt snapshots changed only by losing the last still. Not tried from Iris.

### 2026-12-31T02:43:35+05:30
**Committed, not pushed (45292f5, a683d06, 38cf1f5):** JET-672 (people with their own photo are left out of the drawn sheet and portraits; clips are checked against the real pictures), JET-673 (scene plan is told the hour; Seedance shots without a still get size, opening position and light), JET-674 (picture checks on gemini-decision-2).
**Checked:** tsc; both shards, only the 2 known adminConsole failures. 37 marked cases: version 1 wrong 9 of 139, version 2 wrong 4. 33 saved clips: continuity flagged 15 with the sheet, 5 with the real pictures. Local catalog v9 is live; put v7 back after the tests. Staging needs the same catalog change after the release.
**Fourth film: mvr_1798664579215_280a7531** (GmjHindi 0:12-0:36, 5 shots, Seedance, lip sync, uploaded man). 5 of 5 on the first take, about 10 minutes, 7.02 USD of Seedance and about 1.16 USD of Google by our log. Four stills were refused as real people and filmed from pictures.
**Wrong in the film:** in shot 5 the man has longer hair than in the rest; the uploaded sheet has a "Made with jetkreate" badge over the top of his head and its description says buzz cut and long hair. The clip check caught it, but continuity never earns a retake. He takes his lanyard off in shot 4, onto the table and not the sill, and wears it again in shot 5, because the outfit line names it in every shot. Lyrics cross his face in shots 2 and 5.
**Not tested:** the uploaded person singing (the director gave the song to the woman); lip lateness was not measured.

### 2026-12-31T01:50:05+05:30
**JET-671 committed** (27f8d0d), not pushed.
**Committed, not pushed (93691ff, JET-568):** in a lip-sync film on Seedance, every story shot with someone in it now says eyes off the camera and lips still, from the prompt builder. Before, only performance shots had a mouth line and only Omni had the eyes line; planScenesV1 rewrites a story shot and often drops "mouth closed". Files: promptBuildersV1.ts, clipsV1.ts, skillsV1.ts, skillsV1.test.ts.
**Checked:** prompts rebuilt for 250 saved films, 13 songs: all 5,256 story prompts have both lines, no singing shot has either, lip sync off is unchanged. tsc; both shards, only the 2 known adminConsole failures. Not yet tried in a paid film.
**Release facts, from local refs last fetched 23 December:** music 76 commits and video service 14 ahead of origin/staging, Iris 39 ahead of origin/main. A trial merge with staging shows no conflicts.
**The Pixel_9 emulator had used up this Mac's process limit;** it is closed now and the shell works again.

