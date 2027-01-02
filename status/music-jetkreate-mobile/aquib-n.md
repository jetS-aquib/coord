# music-jetkreate-mobile — aquib N

- **Current task:** JET-686 (cast check, plan as a chat, livelier filming screen) is built, not committed, and waits for your look. JET-683 (people, places and props show as they are drawn) is committed (57c0b21), not pushed, and waits for your check. JET-669 (the lip sync switch says why a song cannot, shows the right price, and singing shots name their singer) is committed (86a502c), not pushed, and waits for your check. JET-609 (the five steps, without editing by timestamp) is committed (5d0b340), not pushed, and waits for your check. JET-614 (saved drafts, and what the checks caught) is committed (266c307), not pushed, and waits for your check. JET-613 is committed (017792c), not pushed, and waits for your check. JET-608 is committed (9391e00), not pushed. JET-660 (e9ef901) and JET-634, JET-645, JET-646 (bc45616, 6e1ec9f) are committed, not pushed; JET-646 still needs an iPhone build and a real Android phone. JET-660, JET-634 and JET-645 wait for your check, with JET-637, JET-627, JET-612, JET-621, JET-619, JET-610, JET-599 and JET-611.
- **Status:** waiting on human
- **Blockers:** **A TestFlight build must point at STAGING.** D-065's bypass is keyed on `CAPTCHA_BYPASS_CLIENT`, staging sets it and production deliberately does not, so a production build still cannot sign in. JET-244 stays open for Play Integrity / App Attest. Still needs `coord approve`: JET-242, JET-243. `coord done 241`. Before any build: `eas init`, and the three `EXPO_PUBLIC_*` on the EAS environments, with the production profile's API URL pointed at staging until attestation lands.
- **Last updated:** 2027-01-02T23:35:19+05:30

## Handoff notes
### 2027-01-02T23:35:19+05:30
**Done, not committed:** JET-686, following iris's JET-685. cast-check.tsx and director-chat.tsx on plan.tsx; rules in plan-talk.ts and film-watch.ts (scripts/plan-talk-check.mts); moving frames in working-motion.tsx; starts stop at the cast first (`preview: false`). Gone: writers-room, film-items, section-filmstrip, story.ts and its check.
**Checked:** tsc, all 22 checks; an iPhone simulator with a made-up server: cast check, drawing, chat with change, undo, typing, reopening, older plan, filming with a retake, reduced motion. Not Android, real backend, real film, large text, using a new picture, or casting again.
**Next:** the person looks, then says commit. README.md, app.config.ts, app.json and package.json are the dev's own edits: do not stage them.

### 2027-01-02T17:34:14+05:30
**Done, committed as 57c0b21, not pushed:** JET-683, following web's JET-682. New drawn-pictures.tsx (large newest picture, grouped row), beforeShots and words in narration.ts (scripts/narration-check.mts), `drawing` in lib/generation.ts, wired in working/[id].tsx. The percent is hidden while people and places are drawn.
**Checked:** tsc, all checks; iPhone simulator with a made-up server: no pictures yet, 2 to 7 pictures, planning, shots, no `drawing`, reopening the app. Not Android, a real backend, a real film, light theme or large text.
**Next:** the person checks it; push only on a yes.

### 2027-01-02T16:43:35+05:30
**Done, committed as 86a502c, not pushed:** JET-669, following web's JET-668. Rules in clip-model.ts (lipSyncBlock, lipSyncRefusal; scripts/models-check.mts), lipSyncOn in use-clip-model.ts, price and refusal in story.tsx, start refusal in working/[id].tsx (failStart), singers from the render's clips in plan.tsx and shot-card.tsx. Echo choice hidden until echoChoice.
**Checked:** tsc, all checks; an iPhone simulator with a made-up server: no words, price on and off, refused price, refused start and Try again, singing shots, no new fields. Not Android, the real backend, a real film, changing who sings, or the echo choice on screen.
**Next:** the person checks it; the tracker still needs updating (the new copy could not be opened from here).

### 2026-12-31T00:53:09+05:30
**Done, committed as 5d0b340, not pushed:** JET-609, following web's JET-607. New story.tsx replaces director, brief and ready; rules in ideas.ts (scripts/ideas-check.mts), loading in use-story.ts, everything else in story-control.tsx. Every start stops at the plan. Lyrics opens by itself only when unsure. Timestamp editing stays in batch 9.
**Checked:** tsc, all checks; an iPhone simulator with a made-up server: old draft, new song, three ideas, a true story, no ideas, restart, start body, plan. Not Android, the real backend, a real film, light theme, large text, a starter look, or beside Iris.
**Next:** the person checks it; the tracker's batch 7 row still needs updating (the new copy could not be opened from here).

### 2026-12-30T14:36:03+05:30
**Done, committed as 266c307, not pushed:** JET-614. Drafts: drafts.ts (rules, scripts/drafts-check.mts), lib/draft-store.ts (phone storage, wiped when someone else signs in), wiring in create-context.tsx, "Keep creating" on Home; LeaveGuard is gone. Fixed tab on a finished film: lib/quality.ts, CatchRow in video-assets.tsx. Also fixed: Direction forgot the person's place, and Director re-picked its own suggestion, each time they were opened again.
**Checked:** tsc, all 21 checks; an iPhone simulator with a made-up server, with real app restarts. Not Android, the real backend, a real film, light theme, or changing accounts.
**Next:** the person checks JET-613 and JET-614; push only on a yes. To test in a simulator, hard-code API_URL and the session for the test: Metro keeps the address from .env.local.

### 2026-12-30T14:16:34+05:30
**Done:** JET-613 is committed (017792c), not pushed. Still not checked on Android, the real backend, beside Iris, or the locked state.
**Next:** JET-614, from the 14:04 note below.

### 2026-12-30T14:14:24+05:30
**Done, not committed:** JET-613: writers-room.tsx (the More control section on the call sheet), story.ts (rules, with scripts/story-check.mts), calls in lib/generation.ts, story proposals in edit-bar.tsx. Differs from web on purpose: names go back to tags only as whole words, typed text survives a reload, and the proposal says "Part 3" where the server says "chorus 2".
**Checked:** tsc, all 20 checks; an iPhone simulator with a made-up server: chat proposal, card edit, motif only, apply, undo, a refused message. Not Android, not the real backend, not beside Iris, not the locked state.
**Next:** commit yes, then coord review 613 and the tracker row, then JET-614 (details in the 14:04 note below).

### 2026-12-30T14:04:47+05:30 (start here for JET-613 and JET-614)
**Done:** JET-608 is committed (9391e00), not pushed. It stays on go: lip sync cannot be tried in a film until JET-568. Not yet checked on Android, the real backend, the singer choices on Lyrics, or a real film.
**Next:** JET-613, then JET-614. Both are approved; no code is written for either. Read each with `coord show`. JS only, no backend change. Tracker: https://claude.ai/artifact/3fdmLJVVdUfGRbxAQhN7gL#batch-7 (update each row when it is written, and again when it is committed).

**JET-613, the story and the director chat. Copy web:** `iris/apps/iris/components/music-studio/writers-room.tsx` (90 lines), `storyPatch` and `castNames` in `lib/music-studio/director-v2.ts`, types at `lib/music-studio/types.ts:194`.
- Backend: `changeRoutesV1.ts:119-145`, `coDirectV1.ts`. GET treatment gives `{ treatment: { logline, motif, sections: [{ index, label, beat, place, timeOfDay }], editable } }`. PATCH takes only changed fields and gives `{ edit }`. GET messages gives `{ messages }`; POST `{ text }` gives `{ messages, edit | null, notDone }`. 404 = not offered, so hide it. The flag (`coDirect`) is on by default.
- Limits: logline 300, motif 200, beat 500, place 200, timeOfDay 120, message 1000. Leave emptied fields out of the patch, except motif, which may be empty.
- The story names people by tag (@image1). Show names, send tags back (`castNames`).
- Mobile: `edit` is the same shape as `EditProposal`, so hand it to `setProposal` in `plan.tsx`; `ProposalSheet`, `confirm` and undo already work from there. `confirm` logs `asked.current`, so set that first. A story-only change can have no shots in `diffs`: check the sheet reads well then. Load the story again after an apply or undo (web remounts it).
- On the phone it sits behind "More control", closed at first. That does not exist yet. `editable: false` = show it, locked.

**JET-614, drafts and what the checks caught. Two separate halves.**
- Drafts, copy the rules in web's `lib/music-studio/drafts.ts`: 5 at most counting the open one, dropped after 7 days untouched, only with a song and no film started. AsyncStorage is already used (`use-pictures.ts`, `edit-log.ts`).
- The draft is `CreateDraft` in `create-context.tsx`. `reset()` and `EMPTY` are there; `LeaveGuard` in `(create)/_layout.tsx` says choices are not saved, so its words must change. Do not save what is only passing (`reading`, `readingNote`). `audioLocalUri` may be gone after a restart; fall back to `audioUrl`. Picture sets are stored under the one key `pictures:draft`, so several drafts would share them: that needs a key per draft.
- Home: "Keep creating" belongs beside "In progress" in the list header of `(app)/index.tsx`.
- Step 3 of its plan (Android closing the app in the file picker): at the first song pick there is no song yet, so there is no draft to restore. Saved drafts help when a song is already chosen, for example while picking photos on People.
- Quality: WEB HAS NO BEFORE-AND-AFTER VIEW to copy; it only shows counts and "Fixed". Use GET `render/:id/quality`: `{ catches: [{ what: clip|still, index, kind, reason, before, after, at }] }`, 404 = hide, `[]` = nothing caught, flag (`qaShowcase`) on by default. `reason` is ready to show.
- Do not read `rejectedTakes` from the poll, though the request and the contract mention it: the backend now moves a shot's rejected takes elsewhere, and `planViewV1.ts` has no such field.
- "After" clips: find the shot whose url equals `after` and pass its `goodSeconds` to `ClipPlayer`, as `working/[id].tsx:1021` does. "Before" plays whole. Never autoplay a catch whose `kind` is `photo`: it shows the person's own photo.

**Checking:** `npx tsc --noEmit` and every `scripts/*-check.mts` with node (19 pass). The screens need sign-in: a temporary route outside `(app)` and `(create)` with a faked `fetch` worked on the iPhone 17 Pro Max simulator. Remove it afterwards. In the simulator the dev Tools button covers taps at the top right. The Pixel_9 emulator is frozen and needs the dev to restart it.
**Leave alone:** README.md, app.config.ts, app.json and package.json hold the dev's own changes; never stage them. Ask before every commit and push. Nothing on this branch since JET-634 is pushed.

