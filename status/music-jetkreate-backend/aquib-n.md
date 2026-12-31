# music-jetkreate-backend — aquib N

- **Current task:** JET-681 (live progress while reference pictures are drawn, two waits removed) built, not committed. After it: the release steps, each with its own yes, with lip sync hidden. Local catalog is v9.
- **Status:** waiting on human
- **Blockers:** JET-262 is waiting on you: `coord done` once a flag-on vs flag-off render of the same song has been compared (its Test steps). D-075 was recorded empty by mistake and is superseded by D-076. JET-250 needs `coord done` after a blocked render is fixed through …/clips/fix end to end. JET-251 (mobile fix screen) needs `coord approve`, and is now unblocked. JET-249 needs `coord done` once a pause-then-instant-resume has been watched end to end. THE BOARD IS NOT SYNCING FROM THIS MACHINE — `.coord` push fails with `remote: error: inflate: data stream error (invalid distance too far back)`, 4 times since 23:10 on 2026-11-03. Nothing filed here reaches anyone until it is fixed, and that includes JET-242's review and D-067. `coord sync --resolve`, or the manual push in `coord fix`; it looks like a corrupt object on the remote, so do not force it. JET-242 needs `coord done` once a render is paused and resumed end to end. JET-243 needs `coord done` once demo, standard and hero have each rendered the same song — and read its thread first: the tiers do NOT differ in model, which half of its "done when" asked for. JET-244 stays OPEN after today — attestation is still unbuilt and the flag must be deleted, not just unset, before public launch (D-065). JET-246 needs `coord approve` — it is theirs to fix and the render that found it is still stitching. JET-245 needs `coord approve` — it is the seam threshold, and it should not start until two or three more 16:9 renders exist. JET-241 is mine to report and yours to close — `coord no 241`, the provider refuses 1:1 (D-064). JET-240 needs `coord done` once a gemini render is watched end to end. JET-232 is only now testable end to end: re-check a short portrait render before closing it. Two commits unpushed. JET-241/242/243 from mobile need `coord approve`. JET-232/233 need `coord done` (their halves landed; ours is now built too). JET-234 is mobile's to start — one line unblocks every render. 9.2 is the next real gap: generation still draws 16:9 clips whatever the frame says, so a portrait master is padded rather than composed. JET-225/226/227/231 need `coord done`. JET-228/229 need `coord approve`. Git hooks still not installed — `coord devsetup --hooks`.
- **Last updated:** 2026-12-31T14:53:48+05:30

## Handoff notes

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

### 2026-12-31T01:50:00+05:30
**Third film: mvr_1798660498951_47cc48ae** (GmjHindi 0:15-0:53, "Cake After Closing Time", 7 shots, Seedance, lip sync). Finished in 15 minutes: 7 of 7 on the first try, no retakes, 1,189 credits, 12.04 USD of Seedance by our log.
**The fixes hold on real Seedance:** all 7 shots filmed from pictures, none from words alone, faces and clothes the same throughout. Cuts within 17 ms of plan. JET-670 seen in a full film.
**Lips (she sings 2, 4, 6):** as delivered 0.69, 0.65, 0.72 at +40, -40, +40 ms; in the finished film +80, 0, +40 ms (steps of 40; finer +78, -6, +40). Shot 2 is at the 80 ms limit. The high "wrong words" scores are December clips of the same lines.
**Wrong in the film:** the man opens his mouth for about 1.5 s in shot 5 while she sings; he looks into the lens in shots 3 and 5; a dark reflection of him appears in the door in shot 3; daylight in the window of shot 1, night after; no shot has both people, and the story's ending is not seen. Every automatic check passed all of it.

### 2026-12-31T00:41:00+05:30
**Committed, not pushed:** 6bbcdf1, the five fixes in the note below.
**JET-671 built, not committed** (frameGateV1.ts + test): the clothes question now says to judge only what can be seen, and has a description of yes and of no, which it never had. Same frames, old and new wording: correct clothes failed by mistake 34 of 48 -> 2 of 48; wrong outfits caught 11 of 11 and 26 of 26 both ways. Full shards: only the 2 known adminConsole failures.
**Third film not started:** Iris signed out while I was opening the GmjHindi-Song3 draft. The dev has said yes to the render (about 15 to 20 USD of Seedance). Don't edit backend code while it runs.

### 2026-12-31T00:30:00+05:30
**The duet finished** (mvr_1798636215883_db78dbab, 11 of 11; the dev went on from Iris). Hers, shots 2 and 4, are at 0 ms but with weak scores (0.31, and 0.43 where wrong words reach 0.40), so a person must watch them. His shot 6 is still the failing take.
**Correction to the 18:55 note:** shot 3 of the Hindi film was not left alone because the budget was spent. Seedance refused its still (it shows a face, a made-up one too), and salvageRefusedClipV1 filmed it from WORDS ALONE, using up both attempts. The same happened to 9 shots: Hindi 1, 3, 5, 7 and duet 1, 3, 7, 9, 10. Those people are strangers next to the singing shots.
**Built, not committed:** (1) a refused still on Seedance is filmed again from the face as a portrait asset, the outfit and the place, and costs no attempt (clipsV1.ts, fromPictures); (2) clips filmed from pictures are not scored against their still, nor left out of the cut for it (scoreClipV1, droppedClipsV1); (3) BytePlus asset calls wait and retry on the rate limit, up to about 2 minutes; (4) JET-670's music half: assembly/frameGridV1.ts, and old kept segments are not reused; (5) the one-section singing fix from before.
**Checked:** tsc; both shards, only the 2 known adminConsole failures; the real Hindi clips through the video service's trim_clip: every cut within 16 ms. Fix 1 has only been tried with a made-up Seedance: the next film is its first real test.
**Filed:** the wardrobe question that fails clothes out of frame.

### 2026-12-30T19:05:00+05:30
**Duet film stopped (blocked): mvr_1798636215883_db78dbab.** 9 of 11 shots filmed, 14.08 USD of Seedance by our log, 1,884 credits still held. Shots 2 and 4 (both of hers) never reached Seedance: registering her pictures hit BytePlus's rate limit and renderOneClipV1 retried at once. Do not stitch without them.
**His singing shot 6 fails:** score 0.11 (wrong words 0.09), and his mouth is shut from about 2.7 to 3.3 s while the voice sings to about 3.4 s. The prompt was right (sing 0-3.2 s, then closed), so it is Seedance's miss. The score was learned from one woman, so a person must watch it.
**Tally so far:** 2 of 3 filmed singing shots on time as delivered (Hindi 2 of 2, duet 0 of 1).
**Proposed, waiting for a yes:** wait and retry on the rate limit; no seam check on clips not pinned to a still; cuts on the 1/30 s grid (JET-670, our half). Then refilm shots 2, 4 and 6: about 4.15 USD.

### 2026-12-30T18:55:00+05:30
**First Seedance singing film: mvr_1798634850614_0631f654** (GmjHindi 0:15-0:53, 7 shots, the dev pressed Film). Charged 1,201 credits; our logged cost 17.32 USD, 15.27 of it Seedance. BytePlus's real bill not compared yet.
**Lips, scored with December's method** (its model file is gone, so mediapipe's own face mesh, calibrated on 17 December clips, 14 of 17 within 80 ms): shot 2 0.68 at 0 ms, shot 4 0.71 at 0 ms as delivered. In the FINISHED film about 80 and 120 ms late.
**Why late: JET-670 (filed, waiting for approve).** The video service rounds each trimmed clip up to a 24 fps frame, then up to a 30 fps frame: about 25 ms more per shot, never taken back. Our half: put the cuts on the 1/30 s grid of the whole film.
**Retakes wasted:** the seam check (threshold 9) compares a clip with the still it should open on, but Seedance clips filmed from reference pictures never open on it, so they score 45 to 60 every time. It spent both of the film's retakes on the two singing shots (3.59 USD, no gain) and left none for shot 3, where the tea-seller jumps out of the picture and the check had caught it. Not fixed yet.
**Fixed, not committed:** singingShotsV1.ts + test: a film whose only section is the story's turn section had no singing. 69 credits went on the plan that showed it. Full shards not run since.
**Duet:** mvr_1798636215883_db78dbab (Lahe Lahe 0:21-1:03), 11 shots, she sings 2 and 4, he sings 6; 1,884 credits held; filming waits for the dev's yes. One account can make only one video at a time.

### 2026-12-30T17:59:00+05:30
**Local catalog v8 is live**: v7 plus 'video.lip_sync' on seedance-2-5, for the JET-568 test only. After the test make v7 live again (admin /system/models, or activateBundleV1('models', 7)). Never on staging before the test passes and the dev says yes.
**The dev is back on their first Claude account:** the tracker is https://claude.ai/artifact/3fdmLJVVdUfGRbxAQhN7gL again, brought up to date from the other account's copy (JET-568 committed, JET-668 built). The 5BaLy4... and KLSPx... links in the note below belong to the other account.
**Ready in Iris (local), not planned or filmed:** GmjHindi 0:15-0:53, story The Unboarded Night Train, 1,228 credits; the duet Lahe Lahe 0:21-1:03 (she sings to 0:39, he from 0:40), story The Spotless White Suit, 1,362 credits. Both Standard, Seedance 2.5, lip sync on. Our cost for both: about 30 USD, 41 at most. "Make the plan" holds wallet credits, so it waits for the dev's yes.
**Found:** story and pitch do not know the singer's gender. A film with only a man on a woman's song would have no singing, and nothing warns the person.

### 2026-12-30T17:42:00+05:30
**JET-568, free part built, committed as 6c39202, not pushed.** Voice goes as a black-screen reference_video with generate_audio false (voiceVideoUrl replaces referenceAudioUrl; clip.lipSyncVideoUrl replaces lipSyncAudioUrl). performance/singingShotsV1.ts chooses the shots after the script: never the first, last or turn section, a story shot between singing ones, 7 s at most, at least 2 s and 40% sung. Only shots with singing in them are shortened. performanceMapV1.ts (December's) gives the feeling; lipsClosedV1 gives the closed-lip seconds. A singing shot refused after the picture retries is filmed as a story shot (words swapped, no AI rewrite).
**Checked:** tsc, both shards (only the 2 known adminConsole failures), a real black-screen video from the local video service (7 s), three full plans on Google credits: singing is 0.44, 0.32 and 0.10 of the film. Heroine is low because 15 of 36 lines are doubtful.
**Open:** the quote's top is 16 to 45% over what 12 saved songs hold (8 to 25% without lip sync); lower was unsafe at 110 and 128 BPM. A clip that drifts gets today's one retake only; the slide and the story-shot fallback wait for JET-566. Singer-change times come from the words timed to the voice, not from the listen, then move to a downbeat; no duet was planned.
**New artifact links (dev's current account):** tracker https://claude.ai/artifact/5BaLy4VcdsHEwD75eyexjW, December report https://claude.ai/artifact/KLSPxuzHbcoiAEEFTXV3jP. The old links do not open.
**Next:** commit on a yes; then ask for the paid test (10 singing shots, 720p, two songs, one a duet), scored with December's scripts and watched by the dev.

### 2026-12-30T17:10:07+05:30
**JET-667 committed** (52c9607, not pushed), on feat/batch-6-understand-song (the dev chose the same branch). Contracts written. New: performance/lipSyncReadyV1.ts (song reasons, 400 lip_sync_unavailable), canLipSyncV1 in catalogV1.ts, singingRate in videoModelsV1.ts (a singing second costs 1.196 plain ones: both videos billed at 6.40 against 10.70 USD per 1M tokens).
**Checked:** both shards, only the 2 known adminConsole failures; after that a pricing fix and route tests, with the folders they touch run again. On 12 saved songs the quoted ceiling is within 8% of what a film would hold; the floor is up to 18% low.
**For JET-568:** 'video.lip_sync' is not in the code seed or the local catalog, so a film with lipSync: true is refused until a catalog has it. The log prices a singing clip when referenceAudioUrl is sent: change that to the new voice-video field in clipGenerationV1.ts. SINGING_SHARE_V1 (renderCostV1.ts) must be checked once fewer shots sing.
**Next:** JET-568, in a fresh session.

### 2026-12-30T16:58:55+05:30
**JET-667 and JET-568 approved** by the dev; JET-568 must be built from the December report (Claude Doc E6hwe9g46akoDvcuQSXwwM). Echoes never move lips in the first release; the option comes later. JET-566 goes ahead, picture only.
**Saved for good:** ~/Documents/jetkreate-rnd/lipsync-method-2026-12 holds December's scripts, prompts and lip score, rebuilt from old session records and not run again. Read its README first.
**Next:** JET-667, then JET-568. Ask before making a branch, so batch 8 does not slip into the release. JET-607 is done, so the full test film of batch 7 can be made when the dev says yes (about 2,000 credits on Omni).

### 2026-12-30T16:42:45+05:30
**Batch 8 planned, nothing built.** JET-568 rewritten (black-screen voice video, sound off, singing shots stay inside JET-663's story). Filed JET-667 (backend: which models, which songs, the price), JET-668 (Iris), JET-669 (mobile). JET-566 needs the dev's yes to a picture-only method.
**Next:** the dev approves, and settles the echo rule. The dev wants no full film until JET-607 is finished. Then JET-667 first, then JET-568; about 20 USD of Seedance, asked for first. Publish 'video.lip_sync' in the catalog only after JET-568 passes: that is what shows the switch.

### 2026-12-30T16:32:51+05:30
**JET-569 committed** (364f96e, not pushed), sent to the dev's check.
**JET-663 and JET-664 committed** (c314810, not pushed; D-175 replaces D-082). scriptV1.ts is one call that writes one story, always on; no critic (6 to 6 with and without). Blind AI judge against the old way: 9 of 12, about 10 s more per plan. New POST /story-ideas (storyIdeasV1.ts, model StoryIdeasV1, kept 30 days), optional direction.trueStory, casting now reads the chosen idea. The contract is written.
**Not done:** the five-reader test; a full film with the new writer; the apps' screens (JET-607, 609). Who sings each line is not sent to the writer: it is only known for lip-sync films.
**Local catalog v7 is live** (v6 is the way back): render.script on Carbon. Staging needs the same change after the deploy, with JET-665's and JET-666's, each with its own yes. Script: /private/tmp/claude-504/s/780454330666/scratchpad/j663/cat663.ts (temp folder).
**Next:** the dev's checks; then one push and deploy for everything, each on its own yes, and the staging catalog changes after it.

### 2026-12-30T14:45:26+05:30
**JET-569 built, not committed, much smaller than asked** (D-174). Only one change: on Omni, story clips with people in them get a line that keeps eyes off the camera (EYES_OFF_CAMERA_V1). Same 16 stills: eyes on the camera for half the clip or more in 11 before, 2 after. Not tried on Seedance.
**Tried and left out:** a listen to how each line is sung. For cuts: 13 of 206 cuts fall in a held note, and neither word lengths nor Gemini can say where held notes are. For acting: no better than today's shot list (6 to 6), and worse with acting notes (1 to 11). A rule in the scene planner changed nothing.
**For batch 8:** the listen gave steady feelings per line. Its code: /private/tmp/claude-504/s/780454330666/scratchpad/j569/performanceMapV1.ts and voice-map.patch (temp folder).
**Next:** commit on a yes, then JET-663 with JET-664, contract first.

### 2026-12-30T14:23:50+05:30
**JET-662 committed**, not pushed, D-173, sent to the dev's check. The dev could not open the B clips (all six links answer 200 from here) and gave the call to Claude: use your judgement until their eyes are absolutely needed. **Now:** JET-569.

### 2026-12-30T14:18:46+05:30
**JET-662 built, not committed.** Counted all 1,183 saved Omni clips; only those after 17 December count (before it, clips were pinned at both ends and never got the move). Then about 150 refilmed clips on the same stills.
**Moves:** tracking with or beside a walker cut away in 8 of 24, "moving back ahead of them at their pace" in 1 of 24. "Handheld, close/following" on someone sitting in a wide shot 4 of 8, slow push in 0 of 8. Whip pan and quick push-in swaps gained nothing (left alone); asking it to keep its distance made it no better (7 of 18).
**Crowds:** a still copies its place picture, which is empty. New casting/crowdedPlacesV1.ts fills that picture once per place view and draws crowd shots from it. One picture more per crowded view.
**The dev decided:** one deploy at the end for everything built from the tracker, so no staging step per request.
**Blind pairs asked of the dev:** key in /private/tmp/claude-504/s/780454330666/scratchpad/j662/key.json. **Next:** commit on a yes, then JET-569.
### 2026-12-30T13:57:06+05:30
**JET-665 committed** (f9a385d, not pushed), D-172, sent to the dev's check. The dev left the choice between the pairs to Claude and said yes to Carbon for the pitch too.
**Local catalog v6 is live** (v5 is the way back). One real plan through it: 65 s, about 0.15 dollars, every call logged as the right model.
**Staging still plans on the old model.** It needs the deploy, then the catalog changes of JET-666 and JET-665, each with its own yes. Until its catalog changes, the new code logs a "no usable model for render.scenePlan" line and uses the everyday model.
**Next:** JET-662.

### 2026-12-30T13:51:39+05:30
**JET-665 built, not committed, not live.** Treatment and shot list on gemini-4-carbon, LOW. No answer, a cut-off answer or over 90 s: the everyday model writes it (tried for real). The scene plan has its own step, render.scenePlan, and stays on the everyday model. Key flash-3.5 now names gemini-3.6-flash. The live catalog decides, so the code alone switches nothing on.
**Measured after JET-661:** three songs, two runs, blind AI judge both ways: Carbon 12 of 12, 37.7 against 27.8 of 50, 0.16 dollars a plan against 0.05 (prices of 1 January). Heroine alone: 62 s against 21 s. Pitch on Carbon LOW: 12 of 12, about the same speed, 0.6 cents more; not moved, the dev is asked. Scene plan on Carbon LOW: 26-48 s against 19-23 s on small films, and the full film was not done in 100 s (84 s today); quality not judged.
**Waiting on the dev:** which of A or B for each song on https://claude.ai/artifact/7nAqzfmQKMK6rw9KAg6Zxe. Answer key: /private/tmp/claude-504/s/780454330666/scratchpad/ab665/key.json (don't tell before they choose). Then cat665.ts go (same folder) makes the local catalog live; staging needs its own yes.
**Test harness trap:** wrapping ai.models.generateContent takes a second gate slot per call; 8 at once lock up. Raise flags.gemini.concurrency.text in the script.
**The dev on voice:** think about retiring podcasts and voiceovers later.

### 2026-12-30T13:40:00+05:30
**JET-661 committed** (84a98e1, not pushed), sent to the dev's check. The dev chose to stay on feat/batch-6-understand-song.
**JET-666 committed, not pushed** (voice: Flash, the dev's pick). Every old key stays; only the model behind it changed: both voice keys -> gemini-3.8-flash-tts, pro-3 -> gemini-3.1-pro-preview (the old one already answered 404), flash-3.1 -> gemini-3.5-flash-lite, nano-banana -> gemini-3.1-flash-lite-image.
**Not a plain swap:** the 3.8 voices read our instructions aloud and refuse the old two-speaker request. New src/providers/google/speechV1.ts sends the script as words and the style beside it, one turn per speaker. The lite picture model refuses 2K, so image.service always asks 1K; 2K never gave more than 1344x768 anyway.
**Test for next time:** modelHygiene.test.ts holds Google's shutdown dates and fails 90 days ahead. Add new dates there.
**Local catalog v5 is live** (v4 is the way back). **Staging:** needs the deploy, then the same catalog change, each with its own yes, BEFORE 30 JANUARY 2027. Remind the dev.
**Next:** JET-665.


### 2026-12-30T13:17:16+05:30
**JET-661 built, not committed** (on feat/batch-6-understand-song; the dev is asked about a batch 7 branch). sectionWordsV1 (planning/songLinesV1.ts) gives the pitch and the treatment every line inside the filmed stretch, a word-for-word repeat as "(the same words as [2])", capped at 400 lines. Treatment is treatment@5; 24 prompt snapshots changed only for this.
**Measured:** 232 saved local songs: the treatment missed lines in 216, the pitch in 222; longest song 111 lines. Old against new, three songs, two runs each, no direction given, default model: 35.2 s against 36.9 s for pitch and treatment together, about 250 more tokens in. Read by Claude only: no worse, not clearly better.
**Tests:** tsc clean, both shards, only the 2 known adminConsole failures.
**All of batch 7's backend requests are go,** 663, 664, 665 and 666 included. **Next:** commit on a yes, coord review 661, then 666 (must be on staging before 30 January 2027), 665, 662, 569, 663 with 664.

### 2026-12-30T13:09:03+05:30
**Approved:** JET-661, 662, 569. **Filed, waiting:** JET-665 (plan on Gemini 4 Carbon), JET-666 (Google models being switched off; voiceovers stop 30 January 2027). **Rewritten, waiting:** JET-663.
**Order:** 661, 665, 662, 569, then 663 with 664. 666 can go any time but must be live before 30 January.
**Stories marked by Claude at the dev's request** (17 comments in the Heroine doc). Story 2 picked, with three changes. The rules are in JET-663. The five-reader test stays human.
**Models:** gemini-3.5-flash is answered by gemini-3.6-flash. Same treatment and shot list on three songs, twice each, blind AI judge: Carbon LOW won 11 of 12, 0.16 dollars a plan against 0.05, 62 s against 26 s on Heroine alone. On a story alone it tied. Scripts and answers: /private/tmp/claude-504/s/667392441626/scratchpad/ab (a temp folder): gen.ts, judge.js, story.js.
**The new Heroine cut was watched and is good; the dev keeps the saved film as it is.** So shot 5 is not refilmed.
**No code changed.** Working tree clean at cb51897.

### 2026-12-30T12:34:11+05:30
**Committed, not pushed:** JET-657 (aed6a4c), JET-658 (cb51897). Both sent for the dev's check. Working tree clean on feat/batch-6-understand-song. JET-659 (Iris) is built (a9c29c3e); JET-660 (mobile) is approved, for its own session.
**Batch 7 checked against the code; four requests filed, all waiting:** JET-661 (pitch and treatment read every word; today 12 lines and 6 a section), JET-662 (risky camera moves, thin crowds), JET-663 (story writer), JET-664 (three ideas and "What really happened?", which 607 and 609 need). Rewritten: JET-569. Updated: 606, 607, 608, 609, 613, 614. Tracker updated.
**Start order for the backend:** 661, then 662, then 569, each once approved. 663 must NOT start before the dev's story marks (https://claude.ai/artifact/XVKr5m8cZPNAF9oD35LPcg, none on 30 December) and rounds 2 and 3. 664 comes with or after 663; its contract can be written first.
**Numbers behind 662:** the 145 clips of JET-650 by cameraMove: "tracking beside them" 6 of 16 jumped, handheld 6 of 70, still 1 of 59. Push-in, whip pan, crane and circling were not in the set. Data: /private/tmp/claude-504/s/051291472883/scratchpad/j650/dense.json (a temp folder, may be cleared); script: /private/tmp/claude-504/s/667392441626/scratchpad/b7/m.js.
**Known broken:** scripts/rnd/recut.ts has a stale import. adminConsole.test.ts has 2 known failures.
**Open with the dev:** watch heroine-recut-no-repeats.mp4 and say if it replaces the saved film; refilm shot 5 or not (price first); the story marks.

### 2026-12-30T12:23:48+05:30
**JET-657 and JET-658 built, not committed.** 657: a far seam bans a clip only when the clip check also says the wrong place (not "continuity", as the plan said: by eye those are nearly all the right scene). Heroine repeats 0 s (was 37), all 33 shots shown; mvr_1798454210265_aab75593 also 0. 658: clipJumpV1 reads the whole clip and saves clipCheck.goodSeconds; shots 29 and 33 end at 5.75 and 7.5, no other kept Heroine clip flagged, 3 of 140 other clips with spare footage. In aab75593 the photo really was in the film just before 10.8 s, through a replay of clip 1.
**Saved cuts stay as they are:** an old film joined again on the same takes keeps its repeats; only a new pace or a new film gets the new rule. The new Heroine cut is a test file, not the saved film: ~/Downloads/heroine-film/heroine-recut-no-repeats.mp4.
**Committing:** the 657-only diff is in the session scratchpad 656/657.patch (git apply --cached), the rest is 658.
**Filed:** JET-659 (Iris) and JET-660 (mobile): the shot player stops at goodSeconds. Contract api-music-videos.md has the field.
**Tests:** tsc clean; full suite only the 2 known adminConsole failures. scripts/rnd/recut.ts has a stale import and does not run; not changed.
**Next:** the dev's yes to commit, coord review both, then batch 7. Shot 5 now shows its stranger; refilming it costs credits.

### 2026-12-30T12:01:22+05:30
**Committed, not pushed:** JET-655 (3b4054b), JET-656 (5a1beea). Both sent for the dev's check.
**The dev watched Heroine and saw two faults; both filed, nothing built.** JET-657: shots 2, 5, 7, 12, 18, 24 (index 1, 4, 6, 11, 17, 23) scored over dropSeamAbove 30, so they are unshowable and the neighbour is replayed: 37.2 of 212 s. All six are the right place and person, framed differently. JET-658: shots 29 and 33 (index 28, 32) turn into the reference photo at 5.83 of 6.0 s and 7.58 of 8.0 s; clipJumpV1 only looks up to musicalSeconds. The cut of shot 33 stops at 7.396.
**Correction to the note below:** the stranger in shot 5 is in its clip, not in the finished film, because shot 5 is one of the six left out.
**Next:** on approval, 657 then 658, then cut Heroine again from its existing clips. Then batch 7.

### 2026-12-29T19:28:52+05:30
**Heroine filmed.** 3:31, 33 shots, Omni Standard, 1992 credits charged (2963 held, 971 returned). Shot 22 came back empty twice; reworded and filmed through clips/fix, which is a real end-to-end run of JET-250. 10 shots filmed again by the checks.
**JET-656 built, not committed.** continuityV1 widens a close or medium close shot to medium when its line names two people and its singer is not in it; ShotV1.shotSize carries that to applyShotListV1. In saved local plans 30 shots in 11 of 262 plans had the fault. All seven Heroine stills redrawn from an in-memory copy show both people; no new plan was made. tsc clean; full suite: only the 2 known adminConsole failures. 13 prompt snapshots (duet and picks) changed for it.
**Committing:** 655 and 656 both touch those 13 snapshots. The 655-only versions are in the session scratchpad 656/old/src/pipeline/prompts/tests/__prompts__.
**Weak in the film:** strangers in 5 and 9 and a stranger's hand in 33 (fixed by 656 for new plans), serious faces early on, shot 22 in daylight between dusk shots, "ananas" misheard in the burnt captions.
**Next:** commits on the dev's yes, then coord review 655 and 656.

### 2026-12-29T19:10:33+05:30
**Heroine call sheet ready, nothing filmed.** 33 shots, 34 stills. Now estimated 1829 to 2133 credits; 2963 are held in the local wallet (365 left free), because the hold is taken before the plan exists and adds a 20% buffer. The earlier quote of 2613 did not include that buffer, so filming needs the dev's yes to the new number.
**Seen in the stills:** JET-655 holds (no fake wall in the close shots). 7 shots lose the partner to "someone in the background" (filed as JET-656, not started). Faces are mostly serious although the story is playful. Kavita's outfit has no picture. "ananas" is misheard for "na naina" in the lyrics.
**Next:** the dev's yes to commit JET-655, and to film now or fix JET-656 first.

### 2026-12-29T18:59:58+05:30
**JET-655 built, not committed.** Wide, looking-back and close-view words no longer name walls, windows or seats; the close view shows one thing already in the wide view. Valley close view: a stone house 3 of 3 before, its own tree 3 of 3 after, and right in the real app too. tsc clean; full suite: the 2 known adminConsole failures, 36 prompt snapshots updated (only the reworded lines). locationPlatePromptV1 (wide pictures of made-up places) still says "walls, furniture": a made beach and road came back with houses; not changed.
**Heroine film:** both sets accepted, heard lyrics kept, director Suraj, Standard, Omni, 9:16. Plan mv_1798550978349_0ll767 started with the stop before filming. Do not film without the dev's yes to the exact price.

### 2026-12-29T18:49:25+05:30
**Heroine test film: started in Iris on the local server, stopped by the dev after the People step.** The song is uploaded and read, and both photos are in (a new draft in Iris). The person set (made_71d12cdf) and the place set (made_c3e7862d) are drawn and wait in review; neither is accepted. 7 pictures, 4.79 credits each, about 34 in all: JET-654 works on a real run. No film was started.
**Found:** the place's close view shows a stone wall and window that are not in the photo. Filed as JET-655, not started.
**Next:** the dev's yes on JET-655, and whether the film goes on (lyrics, director, Stills first, then stop at the plan with the exact price) or waits for the fix.

### 2026-12-29T18:36:42+05:30
**JET-654 committed (46b2fa6), not pushed; sent for the dev's check.** Local model catalog v4 is live: gemini-nano-banana-3 has thinkingPer1M 7.5, saved with the admin's own save functions from a script, not the console (going back = make v3 live). A picture is now 5 credits.
**Film quote, Heroine 211.72 s, Omni, floor/typical/ceiling:** Draft 1649/1968/2287, Standard 1649/2131/2613, Hero 2375/2937/3498. Local wallet 3379.
**Story round 1:** three Heroine stories by hand, following section 5 of ~/.claude/plans/f9eec314-c7a4-49b1-b031-c7a51b210d9e-drafts/plan-for-review.md: https://claude.ai/artifact/XVKr5m8cZPNAF9oD35LPcg. Lyric meanings are not checked by a Bhojpuri speaker.
**Next:** the film on the dev's yes; the marks become the writer's rules for round 2 (GmjHindi, against today's writer, unlabelled).

### 2026-12-29T18:28:00+05:30
**JET-654 built, not committed.** picturePriceV1's row carries metadata.listUsd (pricePerImageV1), and meterRowV1 uses it only when the model has no price row and the row has no cost. Local price: 4 credits a picture. JET-652 is committed (270f041).
**Checked:** tsc clean; full suite 1510 pass, only the 2 known adminConsole failures. No real picture drawn.
**Next:** commit on the dev's yes, then `coord review 654`. Left in batches 5 and 6: JET-634, 645, 646 (mobile session), JET-633 corrections to commit (Iris session), the test film, and the dev's decisions on JET-638 and echoes.

### 2026-12-29T18:09:21+05:30
**JET-632 committed (fc26cf6), not pushed.** JET-639 needed nothing more here (JET-640 already uses it), nor JET-651 (its tokens are logged). For JET-652, SONG_READ_CACHE_V1 went 12 to 13, not committed. Staging is still on 11, so it reads each song again once either way; the video service must go out first.
**Next:** JET-633 and 644 in Iris, 634, 645 and 646 on mobile, in their own sessions. Here: the full Omni test film, on the dev's yes to its cost.

### 2026-12-29T18:05:43+05:30
**JET-632 built, not committed.** New: song/lyricFixesV1.ts (saves fixes by id, and the installed app's text-only save), song/lineTimesV1.ts (times only the fixed lines), run/planLyricsV1.ts (plans in review follow). lyricsEditV1.ts lays the fixes over the read; voicesV1.ts lays them over the singers and keeps voice names between listens (voicesBefore). A mouth closed by a fix opens again on undo (clip.singerWas).
**Checked:** tsc clean; full suite 1509 pass, only the 2 known adminConsole failures. Two real songs through the local video service: Heroine 3 of 3 lines found, GmjHindi 1 of 3 (the rest kept the heard times); 83 s for lines far apart. Not tried: a real lip-sync plan or a full film.
**Next:** commit on the dev's yes. Then JET-633 and 634 in their own sessions.

### 2026-12-29T17:52:21+05:30
The dev chose to rely on JET-631 as built. JET-653 filed and PARKED (voice fingerprints as a second check on singers); do not start it. **Next:** JET-632, once the dev says start. JET-633 and 634 need it for the correction screens; their upload half can be built now.

### 2026-12-29T17:38:07+05:30
**JET-631 committed (e1c363f), not pushed.** voicesV1.ts listens to the vocal track, labels by word and returns echoes; echoLipsV1.ts always says no; performance/silencesV1.ts gives lipSyncAudioUrlV1 the stretches to silence (the slice tool already took them). Voices are kept with a person's own lyrics (given.$.voices). The shared row now holds heard words only: before, it kept the first planner's private corrections. Old labels without an echo list are listened to again once per song.
**Checked:** tsc clean; full run: the 2 known adminConsole failures, readUsage timed out under load and passes alone, and the script rule (testRun import) is fixed and passes. A real slice is -91 dB in the silenced part.
**Blocked:** every word in all 20 refs/*.part.json is singer A with no echo, in every commit, so there is no answer key. The JET-631 thread says they are marked; they are not. Mark them on scripts/lyric_eval_check.py (video service), then run scripts/rnd/voicesEval.ts.
**Seen, two runs each:** singers mostly repeat (Lutt Putt 51%, Looking 4 Love 79%, Stay With Me 84%); echo counts do not (Timeless 27 then 2; Yaar Rus Jave, tagged echoes, 0).
**Next:** the marks, the score, then JET-632.

### 2026-12-29T17:20:00+05:30
JET-629 committed (105ec07), not pushed. Batches 5 to 10 checked against the code. Revised before approval: JET-569 (Veo and default handheld dropped), 607, 609, 644, 645. Notes on 568, 631, 632, 633, 634, 638. The local model catalog still has no thinkingPer1M price. JET-635, 636 and 640 are built, but the board still shows them as go.

### 2026-12-29T17:10:00+05:30
JET-650 committed (aebd77b), not pushed. JET-629 second half built, not committed: src/pipeline/song/lyricsGivenV1.ts, POST /lyrics/given, and /lyrics/manual now writes per person and is timed too. D-167 replaces D-097; contract updated. Real songs through the local video service: right words 76 to 100% found, another song's 1 to 2%. Voices are not cached for given lyrics (ponytail in voicesV1.ts), for JET-631 to fix. JET-651 filed: the timing call does not report its tokens. (The 14:45 to 19:15 stamps below ran ahead of the clock.)

### 2026-12-29T19:15:00+05:30
JET-650 built, not committed: src/pipeline/qa/clipJumpV1.ts, called from checkClipV1. Kind `jump` is refilmed once with a still camera and never dropped from the cut; kind `photo` is refilmed whatever the budget, then without the face photo, then left out. The fade-in question failed its test and was left out. The second known photo clip no longer exists. Jumps go with a moving camera (11 of 56 against 1 of 49), worth using when shots are planned. Test rows: films mvr_test_650_* and mvr_test_650b_*.

### 2026-12-29T18:30:00+05:30
JET-649 committed (7ca5804), not pushed. Second marks on 12 refilmed clips: train 1 (was 6), market 2 (was 4), night 3 (was 3), others 0. JET-650 step 1 done, no code: today's clip check passes every known bad clip, while a plain frame-to-frame comparison finds 13 jumps in 145 saved clips with a clear gap (2.2 and up against 1.4 and down). The request now covers jumps and fade-ins and waits for the dev's yes. Scripts and numbers: scratchpad j650 (dense.ts, dense.json, today.ts).

### 2026-12-29T17:30:00+05:30
JET-649 blind marks in: today's way 23 points of mistakes, new way 13 (clean clips 4 against 10, of 18 each). Train, night and market did not improve because the shot list dropped how a move ends and the scene plan turned a crossing into walking along the road. Both rules fixed (shotListV1 rule 1, scenePlanV1 action and crossing), 12 clips refilmed (films mvr_test_six_g0 to g2, h0). Still open: thin market crowd, and two night takes with a jump or a tree appearing, which are Omni faults. Page: scratchpad six/g/index.html. Not committed.

### 2026-12-29T16:35:00+05:30
JET-649 built, not committed: src/pipeline/planning/scenePlanV1.ts, called once in renderAnchorsV1 after the picture sets. One call a place (eight shots at most), stored as clip.planned, dropped when the shot's words, pictures or clothes change. Singing shots and animated films are not staged. The forest failed before because the plan told her to stop after a few steps while the clip prompt said keep moving. Six scenes refilmed 3 times each on the real path, 18 clips. Blind page: scratchpad six/blind2/index.html, answers in six/key2.json (round 2, do not tell the dev before the marks).
Test rows kept: films mvr_test_six_p, q, r, c, d, e with 0 to 2 (user test_six).

### 2026-12-29T16:00:00+05:30
JET-648 built, not committed. New: src/pipeline/casting filmSetPlanV1 (what is missing), filmSetsV1 (draws it), ourOutfitsV1, nearCopyV1. Three songs planned fresh: 17 to 20 pictures each, 67 to 95 seconds more; eight shots each drawn old and new. Stills only, no clips. Limits: animated films keep the old pictures; a real person gets clothes only (D-159); a cast changed at the plan screen gets its set when stills are drawn; Seedance films now also register our made-up people's body pictures, at most eight a film, freed after filming.
Old bug fixed too: a change of clothes never reached the still prompts (applyShotListV1 spread Mongoose rows and lost sectionIndex). Test rows kept: films mvr_test_648_1 to 3 and each with o and n, projects mv_mvr_test_648_1 to 3 (user test_648).

### 2026-12-29T15:20:00+05:30
JET-647 built, not committed: optional thinking price on a catalog model, used in the logged cost and the price shown first, and the admin Test button draws one picture on a ticked image model. The dev still has to save catalog v4 locally with thinkingPer1M 7.5. The dev marked the six-shot test: new way 8 of 18 clean against 3, 5 bad against 9; the forest did not improve. JET-647 to 650 approved. Next: commit on their yes, then JET-648.

### 2026-12-29T14:45:00+05:30
Committed JET-642 (f90ebc0) and JET-643 (a68df29), not pushed. Nano Banana 3 is live in the local admin catalog (v3), not on staging: thinking tokens are logged at the picture price, so a picture logs about 0.09 dollars against about 0.05 real (JET-647). Six-shot test, 36 Omni clips: by blind marks the new way had no mistake in 10 of 18, today's way in 3 of 18. Filed JET-648, 649, 650 into batch 5; blocking moved out of JET-569. Next: the dev's marks and approvals.

### 2026-12-29T13:48:08+05:30
**The dev said:** the drawn sets look right; in the film test, the full-length shots had a different face.
**Found:** that film test never sent the person's photo to Omni (our test used an inline photo, "could not load face"). Corrects the note below. With it sent, 24 clips at 720p keep the face as the camera moves in.
**New problem:** Omni sometimes shows the reference photo itself, at the start or end of a clip (1 of 24; repeating the failing shot 1 of 12, plus 2 that dissolved mid-shot; 1 of 12 with a tight face crop, so cropping does not fix it). Needs a check that catches it and refilms. Whether clip QA catches it is not tested.
**Models:** gemini-nano-banana-3 is stable and works on our key: $0.0336 at 1K, the price of our lite model and half of gemini-3.1-flash-image. Compared on 2 people; looks better, not switched. An AI 0-10 likeness score gave the wrong face 10, so our likeness check cannot be trusted with lookalikes.
**Waiting on the dev:** switch models (would supersede D-136), the photo check, the two commits.
**More test rows:** films mvr_test_642_a and _b with _lite, _nb2, _nb3, _nb3x2; their pictures and clips are in our storage.

### 2026-12-29T13:30:52+05:30
**Built, not committed:** JET-642 and JET-643. Contracts api-elements and api-music-videos updated.
**Checked:** tsc clean; full run only the 2 known adminConsole failures, madePictures passes alone (30). After that run only prompt wording and a test changed; direction tests pass (138). 8 Omni test clips on Google credits.
**Waiting on the dev:** does the drawn body look like the two people; then a decision replacing part of D-159. Two commits.
**Test rows kept until then:** elements t642_a, t642_b, t643_place; films mvr_test_642_a, _b. Their drawn pictures and clips are in our storage and should be deleted after.

### 2026-12-29T12:52:56+05:30
**Done:** reviewed the rich pictures idea and filed JET-642 (a real person's whole body, likeness test first; changes part of D-159 only if it passes), 643 (pitch gets people and places), 644 (Iris step), 645 (mobile step), 646 (mobile camera and library, new build). No code changed. Tracker updated, with one full film test after batches 5 and 6.
**The dev said:** finish batches 5 and 6 completely.
**Next:** approval of 642 and 2 or 3 team photos. JET-629's second half is approved and can go on meanwhile.

### 2026-12-29T12:20:46+05:30
**Done, committed (bbf23f9):** JET-635 on Seedance. Front and side body pictures are registered like faces (bodyAssetUriV1 in faceAssetsV1.ts), 8 per film, faces first. Assets are deleted once the shots are filmed, before the join, and at the end of every run; two registered at once are both remembered; the sweep takes a stopped film's leftovers within the hour.
**Checked:** one real clip ($0.41, $1.23 in all): body picture accepted; our assets in the shared library 0 before, 2 while filming, 0 after. tsc clean; full run only the 2 known adminConsole failures (madePictures timed out at startup under load, passes alone). Side picture not tried on Seedance; the early delete in runPlanV1 not tried in a whole film.
**Test rows:** deleted (elements t635_*, films mvr_test_635_*); spend logs kept.
**Next:** JET-629's upload route.

### 2026-12-29T12:07:55+05:30
**Done:** committed JET-635 (099a5a1) and JET-640 (e762853), not pushed. Seedance test for JET-635: 2 clips, $0.82.
**Found:** the whole-body back picture is accepted; the front one is refused as a possible real person, because it goes as a plain link and not a portrait asset (seedanceRefsV1 in clipsV1.ts). The shot is then filmed without it, from the face and the words. The side picture shows a face too, not tried.
**Next:** the dev's yes to send front and side body pictures as portrait assets (raises the 4 per film limit in faceAssetsV1.ts; 50 shared with Iris), and to about $0.41 for one check clip. Test rows (elements t635_*, films mvr_test_635_old, _new, _seed) are kept until then. Then JET-629's upload route.

### 2026-12-29T12:04:35+05:30

Session ended while on JET-624. Touched: seed635.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-12-29T02:24:37+05:30
**Done:** JET-640 built, uncommitted (D-165; D-164 was recorded empty by mistake and is superseded). Every captioned stitch sends the stored lines whole as timedLyrics (lyricTimesV1.ts); corrections move to the new lines when a song is read again (lyricsCarryV1.ts); failed or Whisper-instead-of-Gemini reads are asked again, not charged, and never replace good words; casting uses currentLyricsV1, nothing is copied onto MusicVideo.lyrics. SONG_READ_CACHE_V1 is 12. This covers the captions part of JET-629 step 5.
**Release order:** video service first (JET-628, 639, 641), then this backend. An older video service refuses timedLyrics.
**Filed:** JET-641, video service: accented Latin words are misspelt on the timedLyrics path.
**Not tried:** a real stitch end to end with the video service running.
**Next:** the commit yes for JET-635 and JET-640 (RenderPlanV1.ts has a hunk of each), then JET-629's upload route.

### 2026-12-28T16:06:20+05:30
**Done:** JET-629 first half committed (699f3bb). JET-635 built, uncommitted (D-163): someone made up is face, then whole body front, side, back (`made.wholeBody`); a shot gets the face and the one body picture that fits it, sent in the outfit slot and labelled as the same person. Older sets and real people are unchanged. Contract api-elements.md updated; filed JET-636 (Iris) and JET-637 (mobile). Full run: only the 2 known adminConsole failures, and madePictures timing out at startup under load (passes alone).
**Checked for real on Google credits:** three sets, one person in one outfit each; four stills and two Omni clips, he appears once in each. Local test rows: elements t635_*, films mvr_test_635_old and _new, user test_635; kept for the Seedance test, then delete.
**Next:** the commit yes; the Seedance yes or no; then JET-629's second half against video-lyric-alignment.md. JET-630 is parked (D-161).

### 2026-12-28T00:57:35+05:30
**Done (JET-629, first half, not committed):** lyricsFileV1.ts reads text, .lrc, .srt and .vtt; SongReadV1.given keeps lyrics per person; withLyricEditsV1 lays them over the heard words, then the corrections; account deletion removes them. Nothing writes to `given` yet, so no behaviour changes. tsc clean; full run had the 2 known adminConsole failures, plus madePictures timing out at startup under load (passes alone, twice).
**Next:** a video service session for JET-270, 628, 630. Then here: the upload route, word times, captions (JET-629), then 631 and 632.

### 2026-12-28T00:50:00+05:30
**Done:** planned batch 6 and filed JET-628 (time given lyrics, video), 629 (lyrics upload, here), 630 (lead/backing split trial, video), 631 (who sings each word, echoes, here), 632 (corrections, here), 633 (Iris), 634 (mobile). Revised JET-270 to 20 checked songs with 0.1 s word times. No code changed, no branch made.
**Found:** the forced aligner (JET-323) is off by default and only runs inside the Gemini read. Typed lyrics are saved on the shared read, so another person with the same audio sees them; JET-629 fixes that. JET-514 and JET-561 are built and only need closing.
**The dev said:** use any songs we have access to; which echoes get lips is decided later, so echoes are marked with no lips for now.
**Next:** approval. Then a video service session for 270, 628 and 630; then 629, 631, 632 here on feat/batch-6-understand-song, from 181e0f9.

### 2026-12-27T23:06:12+05:30
**Done:** the three JET-624 maker faults fixed (f69119d), test script committed (181e0f9), not pushed. Outfits show only what is worn; reverse and detail place views are told where the camera moved (the location library shares this wording); the read of a drawn picture starts from the person's own words and adds to them (readWordsV1 `said`, `change`). Checked with real drawings on Google credits.
**Next:** the dev's check of JET-622, 623, 624. JET-612 and JET-625 can start; 626 after 625, 627 after 612.

### 2026-12-27T23:00:14+05:30
**Done:** pictures-or-prompts test (scripts/rnd/picturesOrPrompts.ts, uncommitted). Omni: better pictures won, longer prompts did not help, both together was worst. Seedance: 8 drafts, $3.29; face + outfit + place + prop pictures accepted in 4 of 4 shots, and the place held much better than with the face alone. One made-up person, one take each. Test rows deleted, spend logs kept.
**Found in the JET-624 maker:** (1) the outfit picture keeps a held object, which the outfit read then calls a crossbody bag; (2) a place's reverse view is nearly its wide view; (3) the read after drawing replaces the person's own words (made.words).
**Next:** the dev's go on fixing those three, tests first.

### 2026-12-27T22:29:10+05:30
**Done:** JET-624 maker committed (d8ea635). Built, uncommitted: run/filmPictureV1.ts and PUT render/:jobId/items/:itemId/picture. A reference put on this way carries `atPlan`: a recast keeps that face by its lock instead of casting it again, and the run draws the cast sheet again. Deleting a set a film uses leaves its files.
**Next:** committed as 473b67a and sent for the dev's check.

### 2026-12-27T22:19:51+05:30
**Done:** JET-623 committed (1ce57ac) and sent for review. JET-624 maker built, uncommitted: pictureMakerV1.ts, makerPromptsV1.ts, madePictures.controller.ts, picturePriceV1.ts. Sets are Elements with source 'made'; only live ones reach a film; a real face is never drawn. Calls behind a set price run under aiContext.priced (logged, not charged). Real sets drawn on Google credits looked right.
**Next:** the dev's commit yes, then a route that puts a made picture on a film at its plan screen (restillV1 + saveChangeV1), then Test steps and review.

### 2026-12-27T22:05:48+05:30
**Done:** JET-623 built, uncommitted. src/pipeline/casting/filmItemsV1.ts works out one list per film (never stored): people, outfits, places, props, a crowd. The treatment names props and a crowd (treatment.things); shots are matched to them by their words. Call sheet has items and itemIds; stills record pictures sent and left out; references and elements take prop and crowd. Contracts updated. 191 local films: no place or person missing. Real planner call on one song, twice: every mention used the exact name.
**Next:** commit on the dev's yes, Test steps, review, then JET-624.

### 2026-12-27T21:58:02+05:30
**Done:** JET-622 committed in two parts (ff62dc9 move, 612b779 behaviour), not pushed, sent for review. With the dev's yes, a refusal now drops the outfits first and keeps the place, then goes to faces only. Not tried on real Seedance.
**Next:** JET-623, tests first, then stop for the commit yes.

### 2026-12-27T21:52:13+05:30
**Done:** JET-622 built, uncommitted, in two parts. Staged: the place picture choice moved to src/pipeline/casting/shotPicturesV1.ts (10,928 choices on the local films, none different). Unstaged: Seedance shots with no still get faces, outfits, then the place, each with its job, and the clothes in words; refused = once more with faces only; clip.pictures records what was sent and left out.
**Found:** the 6 outfit photos in local films are too small or too thin for Seedance (300 px a side, ratio 0.4 to 2.5), so pictureFitV1.ts sends a resized copy. The one looked at shows the person's face, so Seedance will probably refuse it, and the faces-only retry then loses the place picture too.
**Next:** the dev's commit yes (two commits), and their choice on outfit photos that show a face. Then Test steps, review, JET-623.

### 2026-12-27T21:39:38+05:30
**Done:** filed JET-623 to 627, the rest of batch 5. The dev asked for an easy side panel to make or refine references. Proposed: the maker lives in this backend (it reuses locationSheetV1) so mobile has it too, and Iris's own pictures come in through JET-625.
**Next:** the dev approves; JET-622 first, then 623, 624. Record a decision for where the maker lives once approved.

### 2026-12-27T21:33:08+05:30
**Done:** 692bd75 (optional fields) committed; JET-603 sent for review, so batch 4 is fully built, nothing pushed. Filed the first batch 5 request.
**Found:** a Seedance shot filmed from pictures gets faces only, and its prompt never says what anyone wears. Whether Seedance takes outfit and place links beside portrait assets is not proven.
**Next:** on approval, branch batch 5 from batch 4 and build it, tests first.

### 2026-12-27T21:29:33+05:30
**Done:** 1599268 and 26decdd (takes in one list) committed. Built, uncommitted: JET-603 step 6, the last. The poll has songId, songVersionId and per clip shotId and takeId; call-sheet rows have shotId. Contract and Test steps written. On all 191 local films those four fields are the only difference in the poll.
**Next:** commit on the dev's yes, then `coord review 603`, which finishes building batch 4. Then batch 5: six tasks, only JET-612 filed.

### 2026-12-27T21:27:22+05:30
**Done:** 7c34f43 (kept parts) committed. Built, uncommitted: JET-603 step 5. src/models/renderPlan/planTakesV1.ts: every take not in the film is in clip.takes. A take with an editId was replaced by an edit; one with `why` (check, pair) was set aside by us. rejectedTakes on a shot and pairPick.other are gathered into it on read; stills keep rejectedTakes. Undo, the takes count, "your redo" and the editor lookup read replacedTakesV1 only. On all 191 local films the app view, undo list, quality list, call reasons and quoted credits are identical to 7c34f43.
**Also:** callCharges.test.ts and readUsage.test.ts waited a fixed 400 ms for a background charge, which is why they failed under load; they now wait on logsWrittenV1.
**Next:** commit on the dev's yes; then the optional response fields (6), contract, Test steps and review.

### 2026-12-27T21:20:26+05:30
**Done:** dc89247 (saved cut) committed. Built, uncommitted: JET-603 step 4. src/pipeline/assembly/keptSegmentsV1.ts and src/models/KeptSegmentV1.ts keep each finished part under a hash of what it was made from. The video service is asked if it still has the part (it keeps jobs 7 days, JOB_RETENTION_DAYS); if not, that part is built again. No video-service change. Real joins of a 4-shot local Draft: 2 parts built, then 0 (every frame identical), then 1 with one shot swapped (only its frames differ).
**Limits:** a film left longer than 7 days rebuilds every part once. The stitch is still metered by the film's full length.
**Next:** commit on the dev's yes; then takes in one place (5), response fields (6).

### 2026-12-27T21:12:44+05:30
**Done:** 9f0cd56 (permanent names) committed. Built, uncommitted: JET-603 step 3. src/models/TimelineV1.ts (own collection, one row per cut style and version) and src/pipeline/assembly/timelineV1.ts. The stitch reads the saved cut; a new take goes in the old one's places; undo brings back the exact cut. A film finished before this has its cut saved when a shot is changed (rememberCutV1). Checked on 55 real films: same list as before, and no other cut moved in 1,091 simulated re-films.
**Limits:** reels are still worked out each time; graphics are placed on the saved cut at each join; the plain join (no song read) has no saved cut. callCharges.test.ts "left alone by the sweep" failed once with both test halves and tsc running together, then passed 6 of 6.
**Next:** commit on the dev's yes; then kept segments (4), takes in one place (5), response fields (6).

### 2026-12-27T21:04:57+05:30
**Done:** 0e0fcb4 (the split) committed. Built, uncommitted: JET-603 steps 1, 2 and 8. src/models/renderPlan/planIdsV1.ts names every shot, still and kept take; RenderPlanV1 fills names in on every read and save, so old films need no migration. Edits, undo, stills and hand changes find their shot by name; index is still the place and what the apps use.
**Note:** versionId is stored as songVersionId, because a film's cuts already use versionId. A shot added to a film later needs a random name (see planIdsV1).
**Next:** commit on the dev's yes; then the saved timeline (3), kept segments (4), takes in one place (5), response fields (6).

### 2026-12-27T20:58:12+05:30
**Done:** JET-603 step 7, the split, uncommitted: renderOrchestratorV1 (2,215 lines) is now a front door over 11 files in src/pipeline/run; the routes (1,441) are 12 files in src/modules/musicVideo/v1 on one shared router; RenderPlanV1 (941) keeps the schema, its types and builders are in src/models/renderPlan. Largest 413. Addresses and their order, exports and schema fields compared before and after: identical. No test changed.
**Next:** commit on the dev's yes; then shotId and takeId, filled in on read for old plans (steps 1, 2 and 8), then the saved timeline (3), kept segments (4), takes in one place (5).

### 2026-12-27T20:51:27+05:30
**Done:** 389e884 (the split) committed. A real 19 s Omni Draft (mvr_1798384479856_1550ca19) finished: 4 shots, sound, lyrics, all clip checks passed, 196 credits against 201 quoted. JET-605 Test steps filled in and sent for review.
**Seen:** filming and joining took 113 s against 61 s for a like film on 22 Dec. Replaying its clip checks, the new way was faster than local ffmpeg (9.4 and 4.6 s against 17.3 and 12.8), so JET-605 is not the cause; the old way was slow today too. "Empty" carriage stills show a few passengers.
**Not tried in a whole film:** lip sync slices and sound over a clip (batch 8), panel crop.
**Next:** JET-603, starting with a move-only split of renderOrchestratorV1, RenderPlanV1 and the routes. Open question to the dev: how staging gets its .env, before adding a .dockerignore.

### 2026-12-27T20:39:45+05:30
**Done:** JET-605 pieces A (7562833) and B (9adba68) committed. Built, uncommitted: video-api.service and synthesis.service split into 8 files (src/modules/video/videoApi, src/modules/video/synthesis), largest 375 lines, code only moved. The server image builds and holds no ffmpeg.
**Seen:** the repo has no .dockerignore, so an image built on a dev's Mac copies .env and 4.4 GB of temp files. Not changed.
**Next:** commit the split on the dev's yes; one short Draft film (uses credits, ask) to check time and quality; Test steps; `coord review 605`; then JET-603.

### 2026-12-27T20:36:06+05:30
**Done:** 73ee947 committed (the jump rule), JET-601 sent for review. JET-605 built, uncommitted: (A, staged) unused video code and syncCheckV1 removed; (B, unstaged) every ffmpeg call now goes through src/services/media/mediaToolsV1.ts to video-processing, the package and the Dockerfile line are gone, and noFfmpeg.test.ts fails if any src file can start a program. Checked on real files: brightness identical on 7 clips, no dark or frozen verdict changed, song length, slice, sound over clip and last frame right.
**Seen:** each call takes 2-10 s where local ffmpeg took about 1 s; laying sound over a clip took 20 s once. Not yet timed in a whole film.
**Next:** commit A then B on the dev's yes; split video-api.service (1,099 lines) and synthesis.service (636) as a move-only commit; one short film; Test steps; `coord review 605`; then JET-603. At release the video service (a16476b) must be live first.

### 2026-12-27T20:10:47+05:30
**Done:** 261fbe6 (finished switches and dead prompt code) and 2f7577e (one lens per still, one job per picture) committed. Three-song comparison run, all directors, about $4 of Google credits. It found that c990c97 dropped "a jump, leap or fall" from what directors never plan; restored with a test, uncommitted (clichesV1.ts, promptRules.test.ts, 36 saved prompts). With it, plans score as before (6.73 against 6.79 and 6.82) and Kabir's orbits and whip pans are gone. Test steps filled in. Tracker updated.
**Next:** commit on the dev's yes, `coord review 601`, then JET-605, then JET-603.

### 2026-12-27T20:01:25+05:30
**Done:** 5f44f4d (split) and c990c97 (planning wording, director order) committed. JET-604 checked: a16476b, its 27 tests pass, contract read. Built, uncommitted, as two commits: (A, staged) six finished wording switches and five dead prompt functions removed, no saved prompt changed; (B, unstaged) one lens per still, each still rule said once, one job per reference picture (pictureJobsV1.ts).
**Seen:** callCharges.test.ts and adminConsole.test.ts have fixed 400 ms and 150 ms waits, so one test in each can fail when the Mac is busy; they pass alone. The two old adminConsole failures remain.
**Next:** commit A then B on the dev's yes; the three-song plan comparison (Google credits, ask first); Test steps and `coord review 601`; then JET-605, which JET-604 has unblocked, then JET-603.

### 2026-12-27T19:44:05+05:30
**Done:** batch 4 approved (601, 603, 604, 605); 604 is being built in its own session. JET-601 step 10, the move-only split: shotListV1, directorsV1, treatmentV1, stillsV1 and renderPromptsV1 are now 23 files, largest 321 lines. No code changed (1,019 statements before and after, 0 different), no prompt snapshot changed.
**Next:** commit on the dev's yes, then the wording changes: singing against closed mouths, one cliche list with director exceptions, slow directors keep slow moves.

### 2026-12-27T19:35:28+05:30
**Done:** 97478e1, the edit price includes planning and the new cut. Batch 3 code complete, not pushed. The dev decided: build all ten batches, then test together and release all at once.
**Next:** batch 4. JET-601, 603, 604, 605 need the dev's approval; 604 is for a video-processing session, 605 waits for it.

### 2026-12-27T19:30:51+05:30
**Done:** uncommitted: the price shown for an edit now includes planning and the new cut (billV1.ts, billingConfigV1.ts, stitchV1.ts, renderOrchestratorV1.ts, bill.test.ts). The real redo showed 4 and was charged 5; it would now show 5. Charges don't change. api-billing.md says so.
**Next:** commit on the dev's yes, then they check and close batches 1 to 3.

### 2026-12-27T19:27:04+05:30
**Done:** shot 2 of the test film filmed again on the local build. 17 credits held, 5 charged, 12 returned; filming worth about 35 shown as free. All 45 rows on the film have a reason; the cost on record is now the rows' own total ($2.80), so 30c46e3 works on a real film.
**Seen, not fixed:** the edit price said about 4 and 5 were charged, because it leaves out planning and the new cut. The re-cut's log row says first_take. Rounding moved the filming line from 154 to 155. Local Iris logs a failed query on ai_model_workflow (cause not checked).
**Next:** the dev checks and closes batches 1 to 3. Don't open batch 4 until they say so.

### 2026-12-27T19:23:20+05:30
**Done:** full-cost fix committed (30c46e3), not pushed. Asked for shot 2 of the test film to be wider: Iris shows about 4 credits, about 35 credits of filming free. Nothing filmed.
**Next:** on the dev's yes, press Film 1 shot again, then check the bill's free line, the wallet and the log rows.

### 2026-12-26T23:22:00+05:30
**Done:** real 19 s Omni Draft on the local build (mvr_1798307085835_b1026095): 272 held, 197 charged, 75 returned; bill, wallet and rows agree; all 37 rows have a reason. Found and fixed, uncommitted: providerCostUsd sent to Iris was the list price, now the rows' own cost (chargingV1.ts, callChargesV1.ts, callCharges.test.ts). No charge changes.
**Seen, not fixed:** stills cost about 4.5 cents each but the rate card charges 3.36. Iris's filming screen tells Draft users that shots are filmed again (quality.tsx:86).
**Next:** commit on the dev's yes, then one scene filmed again to check the free redo.

### 2026-12-26T23:08:00+05:30
**Done:** JET-602 steps 7 (6ef1e07), 8 and 12 (5cc6169) committed; Test steps filled in; sent for review. JET-620 and JET-621 read and their checks run here: both good, both still uncommitted in their repos.
**Next:** the dev checks batch 3. Don't open batch 4 until they say so.

### 2026-12-26T21:30:00+05:30
**Done:** JET-602 step 8, uncommitted: GET /api/admin/billing/work-costs (workCostsV1.ts), AI cost by kind of work, reason, and customer or test; added to api-admin.md. Step 12, uncommitted: walletOnly.test.ts fails if anything but irisWalletV1 calls the Iris wallet, or anything changes a balance or ledger kept in music. No such code found today. Suite: 1148 pass, 55 skipped; on Mongo only the two old adminConsole.test.ts failures.
**Next:** commit step 7 (36 files, dev said yes), then steps 8 and 12 on their own yes, then Test steps and `coord review 602`.

### 2026-12-26T21:22:00+05:30
**Done:** JET-618 and JET-619 checked in Chrome and the Android emulator: bill, launch offer, older film, edit price. JET-620 and JET-621 filed. JET-602 step 7 built, uncommitted: our scripts log every AI call as a test and nothing reaches Iris (planningTimings.ts used to hold the film owner's credits).
**Seen, not fixed:** planning an edit on a finished film and then cancelling is logged but not charged at that moment (about 0.14 of a cent). concurrentRenders.ts films through a running server, so it still charges the account whose token it uses.
**Next:** commit on the dev's yes, then the cost report and the wallet-bypass test, then Test steps and review.
### 2026-12-26T19:15:29+05:30
**Done:** JET-617 filed at video-processing-backend. No code changed.
**Seen, for JET-602:** startTranscriptV1 (songReadV1.ts) reads lyrics without any usage row; the meterExternalV1 call in songReadV1.ts (about line 239) also logs and charges a read the video service answered from its cache; MODEL_PRICING has no price for gemini-3.5-transcribe or gemini-3.6-flash, the two models it uses.
**Next:** the dev approves both, then batch 3 starts in a new session.

### 2026-12-26T18:19:03+05:30
**Done:** step 5 committed 900db3f, the last step of JET-600. Test steps filled in, JET-600 in review. Nothing pushed.
**Next:** the dev checks and closes JET-600 and JET-616. A Draft film on the local build needs their yes (AI credits). Don't open batch 2 until the dev says so.

### 2026-12-26T18:13:35+05:30
**Done:** step 4 committed 48c30c5. Step 5 written, uncommitted: docs/pipeline-map.md and a README.md in each of the 11 src/pipeline folders. Docs only.
**Next:** commit on the dev's yes. That is the last step of JET-600: then fill in its Test steps and run `coord review 600`. Don't open batch 2 until the dev says so.

### 2026-12-26T18:10:49+05:30
**Done:** fault 6 committed 9f1ee0a. Step 4 built, uncommitted: src/services/ai/aiCallsAreLogged.test.ts reads src and fails if a paid AI call has no usage row. No unlogged call found today. image.service.ts, thumbnails.ts and audioService.ts are the named direct callers.
**Seen, not fixed:** jobService.executeJob logs a second row for musicVideoClip jobs (POST generate-clip/jobs, admin only), because the generator under it already logs one.
**Next:** commit on the dev's yes, then step 5 (docs/pipeline-map.md and a two-line guide per src/pipeline folder).

### 2026-12-26T17:57:02+05:30
**Done:** fault 5 committed f3232cf. Fault 6 fixed, uncommitted: utils/dbLogger.ts records a call under the user it names, else the signed-in request's user (already the one charged), else `service_account`; never a hardcoded person. Removed the startup job in index.ts that gave unknown rows to the same person. costsV1 no longer counts the system as an active user. New utils/dbLogger.test.ts. Old rows are not corrected.
**Next:** commit on the dev's yes, then step 4 (a test that catches AI calls that skip the logger).

### 2026-12-26T17:51:23+05:30
**Done:** fault 4 committed d0b44c5. Fault 5 fixed, uncommitted: PRESPEND_STATUSES_V1 is now only `review`, so edits while queued/planning get a 409 (they were lost, or made the director's save throw VersionError and failed the render; proven on real Mongo). runPlanV1 re-reads review/accepted/preview at the gate. New run/tests/editsWhilePlanningV1.test.ts. Contract note added in api-music-videos.md. Suite: 1076 pass, 36 skipped.
**Next:** commit on the dev's yes, then fault 6 (utils/dbLogger.ts falls back to a hardcoded person).

### 2026-12-26T17:47:30+05:30
**Done:** fault 3 committed 0d4f479. Fault 4 fixed, uncommitted: new run/planChangesV1.ts (claimStatusV1 for cancel, pause, accept, preview; saveChangeV1 for every edit, refilm, resume, fix and force-stitch: checks version and status, 409 instead of overwriting). New run/tests/changesAtOnceV1.test.ts needs MONGO_TEST_URI (8 pass; 7 failed before). Suite: 1062 pass, 35 skipped.
**Next:** commit on the dev's yes, then fault 5. Seen while reading: the run's direction save (directV1.ts) throws VersionError when an edit landed during planning, so the render fails; and runPlanV1's gate reads `accepted`/`preview` from its old in-memory plan, so a tap during planning is missed.

### 2026-12-26T17:40:43+05:30
**Done:** fault 2 committed 44d93a4. Fault 3 fixed, uncommitted: resizeClipV1 in cutPlanV1.ts (the section's other shots absorb the change; hand-set ones last, locked never), used by overrideClipV1, which now retries a VersionError because the app sends one PATCH per selected shot at once. New run/tests/shotLengthV1.test.ts (one test needs MONGO_TEST_URI, passes). Contract line added in api-music-videos.md. Suite: 1062 pass, 27 skipped.
**Next:** commit on the dev's yes, then faults 4 and 5, failing test first. Mongoose already refuses a save that touches an array item when another save changed the array (VersionError); plain fields such as status are not covered.

### 2026-12-26T16:24:39+05:30
**Done:** fault 1 committed c6c4c42. Fault 2 fixed, uncommitted: currentVersionUrlV1 in recutV1.ts, used by the lyric re-stitch and by the end of runPlanV1 (through moveStatusV1's new `also`); new run/tests/refilmVersionsV1.test.ts. Suite: 1056 pass, 26 skipped.
**Next:** commit on the dev's yes, then fault 3 (length), failing test first.
**Note:** a local Mongo runs on 27017. The 26 skipped tests were run there (MONGO_TEST_URI=mongodb://127.0.0.1:27017): 24 pass, 2 in adminConsole.test.ts fail. Both look stale since JET-587 moved billing to Atlas; not touched.

### 2026-12-26T16:16:12+05:30
**Done:** JET-600 steps 1 and 2 committed: 9799c80 (was b8dadf7, amended to add the tag) and c97172b. Fault 1 fixed, uncommitted: clipGenerationV1.ts, clipsV1.ts, new tests/clipDownloadV1.test.ts. A clip that was made but not saved throws ClipSaveErrorV1; the download is tried 4 times, then the retry re-attaches to the same operation. Usage is logged when the clip is made. Suite: 1053 pass, 26 skipped.
**Next:** commit fault 1 on the dev's yes, then fault 2 (versions), failing test first. Type "JET-600: " by hand: the dev confirmed the coord hook does not add it.
**Waiting on dev:** check JET-616; which build Apple has. The dev suggests the local build against the local backend for the Draft film.

### 2026-12-26T16:07:22+05:30
**Done:** JET-600 step 1 committed b8dadf7. Step 2 built, uncommitted: src/pipeline/prompts/tests/promptSnapshots.test.ts + promptSongs.fixture.ts + __prompts__ (36 files), and `sentPrompt` on RenderAnchorV1 (set through generateSceneImage's onPrompt, carried through redraw and both undo paths). Suite: 1049 pass, 26 skipped (need a Mongo address).
**Next:** commit step 2 on the dev's yes, then step 3, fault 1 first (failing test, then fix); where each fault sits is in the note below. No commit hook is installed in this repo: type "JET-600: " in the message by hand.
**Waiting on dev:** whether to amend b8dadf7 to add the tag; check JET-616; which build Apple has, credits on the review account, one short Draft film.


### 2026-12-26T15:59:49+05:30

**Done:** JET-616, the replay of the installed mobile app (8225b75), committed a8d095f, in review. Director count corrected in contracts/api-music-videos.md (.coord, uncommitted by hand). Tracker current.

**Next: JET-600, approved, nothing started.** Branch feat/batch-1-safety-net. `coord start 600` before its first commit, or the hook tags it JET-616. Suite today: 13 fail (12 posthog.test.ts, 1 captchaBypass.test.ts), 996 pass. Run it as three `vitest run --shard=N/3` at once.

What reading the code showed (not yet reproduced by a test):
- Suite: the PostHog mock class has no `on()`, and shared/posthog.ts:26 calls `client?.on`. Captcha: the test deletes CAPTCHA_BYPASS_CLIENT and dotenv puts it back from .env; set it to '' instead.
- Fault 1, paid twice: generation/clipGenerationV1.ts writeClipV1 downloads once; a throw reaches renderOneClipV1 (clipsV1.ts), which clears operationId and generates again. Upload already gets a second try (durableUrl), then throws the same way. resumeClipV1 failures also fall back to a new generation. Usage is logged in finishClipV1, after the download, so a clip whose download fails is paid for but not logged.
- Fault 2, versions: the end of runPlanV1 (renderOrchestratorV1.ts ~2106) sets finalVideoUrl but not versions. stitchV1.ts:164 (the lyric restitch) already does it right with arrayFilters: reuse that. refilmV1 blanks finalVideoUrl first.
- Fault 3, length: overrideClipV1 changes one clip's musicalSeconds only; later startSeconds stay put and the stitch plays musicalSeconds end to end. The mobile app sends this (PATCH clips/:idx { musicalSeconds }), so keep the request and answer shape.
- Faults 4 and 5: cancelRenderV1, pauseRenderV1, applyEditV1, refilmV1/saveReactivatedV1 are findOne, change, save. applyDirectionV1 (directV1.ts ~342-361) replaces clips, cast and anchors, while PRESPEND_STATUSES_V1 allows edits in queued and planning. moveStatusV1 (renderStateV1.ts) is the existing conditional-update pattern. The Mongoose version key does not cover plain field changes.
- Fault 6, owner: utils/dbLogger.ts falls back to a hardcoded email, then to any user. billForLogV1 does not charge that person (it uses chargeUserId), so only the records are wrong.
- Logger test: image.service.ts, services/ai/thumbnails.ts and audioService.ts call generateContent directly and log beside it. Named allow-list, do not move the code. providers/google/omniVideo.ts calls interactions.create without logging itself; its callers in videoService.ts and googleOmniProvider.ts still need checking.
- Still text: clips keep sentPrompt; stills (anchors) keep only prompt, so the final still text needs a new optional field.
- Step 4 (mobile shapes) is done by JET-616.

**Waiting on the dev:** check JET-616; which build Apple has, credits on the review account, one short Draft film.

### 2026-12-26T14:36:11+05:30

Session ended while on JET-597. Touched: plan-for-review.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-25T02:53:33+05:30

Audited the backend (engine sound, planning prompts polluted, six faults found by reading). Filed JET-600..605 cleanup, JET-606/607 iris, JET-608/609 mobile (607 and 609 are outlines, not ready to approve). Rewrote JET-568; D-156 (replaces D-138, D-141), D-157, D-158 recorded. Next: after approval, JET-600 first. Every change additive: the live mobile build must keep working.

### 2026-12-25T02:33:07+05:30

Session ended while on JET-597. Touched: plan-for-review.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-25T01:42:36+05:30

Session ended while on JET-597. Touched: plan-for-review.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-24T17:59:01+05:30

Session ended while on JET-597. Touched: plan-for-review.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-23T17:21:32+05:30

Session ended while on JET-597. Touched: sing.ts. Nothing committed. (written automatically — no one said what is next)

