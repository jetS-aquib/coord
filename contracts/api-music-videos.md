---
owner: music-jetkreate-backend
status: active
---

# /api/music-videos

The v1 rendering section below is written by hand and is current. The project
endpoints above are still the onboarding scan — a *description*, not a source of
truth — and their shapes remain undocumented.

## Endpoints — the project

- `GET /api/music-videos`
  Each project also carries `renderStatus`, `resumable`, `stalled` and
  `videoDurationSeconds`: the length of the finished video (the newest completed
  render's song window), absent until one finishes. Show this on a card, not
  `totalSongDuration` — that is the whole song (a Hook render of a 5:15 song is ~30s)
  and is stale on some older projects.
  **Optional paging (JET-536, D-132).** With no `limit` and no `cursor` the response
  is exactly as above: every project, newest-updated first. Pass `?limit=1..50` (and
  `?cursor=` to continue) to get one page. The body is still a plain array. The
  next page's cursor is the `X-Next-Cursor` response header, absent on the last page.
  Treat it as opaque. A bad `limit` or `cursor` is a 400. A project updated during a
  walk moves to page one, so that walk skips it; it never appears twice.
- `GET /api/music-videos/:id`
- `POST /api/music-videos`
  `status` and `finalVideoUrl` are the server's (JET-315). `status` in the body is
  ignored; a new project is `draft`, and the render moves it (`in_production` while a
  render runs, `completed` with a video, back to `completed`/`draft` when a render
  fails or is cancelled). An empty or missing `finalVideoUrl` keeps the stored one; a
  non-empty one (a video the client made itself) is saved and marks it `completed`.
  A blocked or paused render leaves the project `in_production` — read `renderStatus`.
- `DELETE /api/music-videos/:id`

Also mounted at `/api/v1/music-videos`.

## Endpoints — v1 rendering

`/api/v1` **only**, and additive: none of the above changed. The server renders a
whole song from one call, instead of the client calling a clip endpoint per scene.

- `POST /api/v1/music-videos/:id/render` — start one. Body
  `{ tier?, modelKey?, aspectRatio?, seed?, trim? }`, all optional; defaults come from
  the project. `202` with the state below plus `pollUrl` and `eventsUrl`.
  `tier` is `demo | standard | hero` — what the song is worth, in a producer's terms —
  and the server resolves it to a model and two spend caps. Omit it and the render
  behaves exactly as it did before tiers existed. `modelKey` stays an engineer's
  control and still wins over the tier; no client needs to know a model id or a price
  per second. JET-243.
  **Also `202 { status: 'reading_lyrics', message }` with no `jobId`** when the song
  has not been read yet and the read takes more than 20s: no render was started, ask
  again (same as brief and song-read, JET-258). Tell the two apart by `jobId`. JET-279.
- `GET /api/v1/music-videos/:id/render` — **the render running for this project, or
  the most recent one that could be picked back up**; `404` when there is neither.
  Same state payload, with `resumable` saying which of the two it is. Added for
  JET-198: a jobId is handed out once, so a client that loses it (reinstall, new
  device, a render started from the web) needs a supported way back to it.
- `POST /api/v1/music-videos/render/:jobId/resume` — `202`; picks a stopped render
  back up from its checkpoints. Valid on `cancelled`, `failed`, `blocked` and
  `paused`. Everything already rendered is kept, so it costs only what is left.
  **Valid the instant a render stops**, even though the shots already in flight keep
  landing for up to a couple of minutes: the resume is accepted (`202`), the payload
  reads `resumeQueued: true` with status still `paused` (or `cancelled`), and the render
  moves to `queued` by itself once they have landed. Repeating it is harmless; a
  `cancel` in that window withdraws it. JET-249.
- `GET /api/v1/music-videos/render/:jobId` — poll one by id.
- `GET /api/v1/music-videos/render/:jobId/events` — SSE, same payload per event.
  Mobile should poll: the stream drops when an app backgrounds.
- `POST /api/v1/music-videos/render/:jobId/cancel` — stops at the next clip boundary;
  work already in flight is paid for and kept. Ends the render.
- `POST /api/v1/music-videos/render/:jobId/pause` — `202`; same stop, but the render is
  **not** over: status becomes `paused` with `resumable: true`, and `…/resume`
  continues it from the per-clip checkpoints. Only while the render is drawing
  (`anchoring`, `rendering`, `verifying`) — `409` elsewhere, naming the status, because
  before that cancelling is free and after it every clip is already paid for. JET-242.
- `POST /api/v1/music-videos/render/:jobId/clips/:idx/rerender` — `202`; re-renders
  that one clip and re-stitches. Body `{ prompt? }` replaces that clip's prompt — the
  only way out of a refusal, since the provider refuses the same words again.
  **Or `{ action }` (JET-301)**: the creator's own line for what the shot shows, in the
  words the call sheet's `row.action` uses (cast names are fine, max 400 chars). Works
  on a `completed` render, for a shot that came out wrong: the shot's size, move and
  framing are kept, the line goes through the safety pass, its opening still is redrawn
  from the new words, then only that shot renders and the song is re-stitched. Costs one
  still and one clip. The render goes `queued` → … → `completed` with a new
  `finalVideoUrl`; the cut into that shot becomes a hard cut, since the previous shot
  still ends on the old still. Recorded as an override; no other shot changes.
- **The finished video's render (JET-334).** `GET /api/music-videos/:id` carries
  `renderJobId` when the project has a finished render (or one being re-filmed or undone
  from the editor): the newest such, looked up on read, so old projects have it too.
  Absent = no editor. Use it with `GET …/render/:jobId` for `clipMap`, `undoableEdits`,
  per-clip `locked`/`takes`, and the edit/undo/lock routes.
- **Undo before filming (JET-335).** `POST …/edits/:editId/undo` also takes back a typed
  edit applied on the call sheet (`phase: 'prespend'`): each shot's words, light, place,
  cast and stills come back as they were — a still that was drawn comes back drawn, no
  redraw — and the render stays at `review`. While the render is before filming,
  `undoableEdits` lists those edits (newest first, only the newest on any shot); `409`
  if a later edit touched the same shots, or during `previewing`. A quick row change
  (PATCH) made after the edit is put back too.
- **Song window (JET-328).** `POST …/render` `trim: { startSeconds, endSeconds }` now
  films exactly that stretch: the first shot starts on the window and the last ends on
  it (an edge sliver under 1.5s folds into its neighbour), the director is told it is a
  short piece, and the stitch sends `audioStartSeconds`/`audioEndSeconds` (JET-329), so
  audio and captions start at the window, not 0:00. Snap the edges to `downbeats` or
  section edges from `…/song-read` on the client. `POST …/estimate` takes the same
  `trim` and prices only the window (`seconds`, if sent, is the song's length and caps
  it); `400` if the window starts after the song ends.
- **Stills preview (JET-325).** `POST …/render` takes `preview: true` (implies `review`),
  and `POST …/render/:jobId/accept` takes `{ mode: 'preview' | 'film' }` (empty body =
  `film`, as before). `preview` draws every still and no clip: status `previewing` →
  `review`, with each call-sheet row carrying `openingStillUrl`, `closingStillUrl` and
  `stillStatus` (`drawn|pending|failed|none`) and `stillError` (one plain line on a
  `failed` row, else `''`; JET-548) and `promptParts` (the last sent prompt as
  `[{ skill, text }]`, `skill` like `environment-motion@1`; `[]` before filming; JET-555), and the sheet `preview`, `stillsDone`,
  `stillsTotal`. The poll has `preview`. Any edit before filming (PATCH row, regenerate
  shot, recast, plain-words edit) marks only the stills it touched stale; on a previewed
  plan those are redrawn at once and it waits at `review` again. `film` afterwards reuses
  every drawn still. `400` on a model with no stills. Edits during `previewing` are `409`.
  So are edits and shot locks while the plan is still being written (`queued`, `planning`;
  JET-600): they used to be lost or fail the render. `accept` still works then, and is kept.
  Two changes at the same moment: one wins, the other gets `409`; read the plan and try again.
- `POST /api/v1/music-videos/render/:jobId/clips/rerender` — `202`; re-films several
  shots of a finished (or stopped) render in one run, one re-stitch (JET-327). Body
  `{ indices: number[], smoothIn?: boolean }`. `smoothIn` also re-films the shot before
  each run of shots so it ends on the new still (never across a section change, never a
  locked shot); off by default, so the edit starts with a hard cut. `400` naming a
  locked, missing or repeated shot; `409` while running. Answers `editId` and
  `refilmed`. The single-shot `…/clips/:idx/rerender` answers `editId` too.
- `POST /api/v1/music-videos/render/:jobId/edits/:editId/undo` — `202`; puts back every
  take, line and still an edit replaced and re-stitches; nothing is filmed (JET-327).
  `409` if a later edit changed one of those shots (undo that first). The poll's
  `undoableEdits: [{ editId, indexes, at }]` (newest first) lists what can be undone.
- `POST /api/v1/music-videos/render/:jobId/clips/:idx/lock` and `/unlock` — `200`; any
  time. A locked shot is skipped by every edit wider than one shot (JET-327).
- Poll additions (JET-327): `clipMap: [{ index, startSeconds, endSeconds }]` — where each
  stitched shot sits in the final video, ±a crossfade per boundary; per clip `locked` and
  `takes` (count of earlier takes kept).
- **Permanent names (JET-603), all optional.** The poll has `songId` and `songVersionId`
  (one version, `original`, per song today), and per clip `shotId` and `takeId`. Each
  call-sheet row has the same `shotId`. A `shotId` stays with its shot for good, on films
  made before this too; `takeId` names the take on screen now, changes when the shot is
  filmed again, comes back on undo, and is absent while there is no film. Use them to
  tell shots and takes apart (list keys, "did this shot change?"). `index` is still the
  shot's place and still what every request sends.
- **Where a clip's good part ends (JET-658), optional.** Per clip `goodSeconds`: past this
  second the clip goes wrong (most often it ends on the person's reference photo). The film
  never uses that part. A player showing one shot's `videoUrl` stops there; absent = play it all.
- `POST /api/v1/music-videos/render/:jobId/edits` — `200`; the **dry run** of a
  plain-words edit (JET-326). Body `{ instruction, scope, smoothIn? }`, scope one of
  `{ indices: [...] }`, `{ from: N }`, `{ section: i }`, `{ all: true }`; locked shots
  drop out of every scope but a single chosen shot (that one is `400`). Answers `edit`:
  `{ id, summary, diffs: [{ index, timeOfDay?, place?, dropCast?, addCast?, action?,
  shotSize?, redraw?, summary }], notDone, phase: 'prespend'|'refilm', refilm: [...], stills, clips,
  costUsd, credits, status: 'proposed' }` (`credits`: show this, not `costUsd`; JET-425). Also
  `price: { real, charged, free }` in credits (JET-602): show `charged` as what the edit costs and `free` as
  the part the launch offer covers. `credits` stays the full price (= `real`). See api-billing.md. Spends nothing (one text call). `409` while busy.
  `shotSize` (wide|medium wide|medium|medium close|close) is a framing ask ("make it a
  wide shot"); `redraw: true` means only the still is drawn again, for a broken frame
  ("no split screen") — nothing else on the shot changes. JET-339.
- `POST /api/v1/music-videos/render/:jobId/edits/:editId/apply` — `202`; runs the
  proposal as shown. Before filming it changes the plan and redraws only the touched
  stills (free unless previewed); after filming it re-films those shots under `editId`,
  so `…/undo` takes it back. `409` if already applied or the render moved on since the
  dry run (ask again); `400` if the proposal changes nothing (`notDone` says why).
- `PATCH /api/v1/music-videos/render/:jobId/clips/:idx` — `200`; changes one call-sheet
  row before filming, free. Body: any of `{ action, shotSize, lane, musicalSeconds }`.
  `action` (JET-301) replaces what the shot shows with the creator's words, as above,
  but nothing is drawn yet. If the safety pass had to rewrite it, the change is in
  `warnings` for that shot. `409` once filming has started: use `…/rerender` then.
  `musicalSeconds` (JET-600) also moves the cuts beside it: the other shots of the same
  section get shorter or longer to match, so the film stays as long as the song. Read the
  whole answer, not only this row. The shot may get less than was asked for.
  `GET …/call-sheet` rows carry `action` (the current line, in names) to pre-fill the box.
- `POST /api/v1/music-videos/render/:jobId/clips/fix` — `202`; fixes several missing
  shots of a `blocked` render in one go. Body `{ clips: [{ index, prompt }] }` (1–100).
  Sets each prompt, re-renders only those shots, then stitches as usual. `409` unless
  the render is `blocked`; `400` naming the shot if one is listed twice, does not exist,
  or is not missing (`refused`/`failed`) — re-doing a rendered shot is `…/rerender`.
  Only the listed shots are retried; a missing shot left out stays missing (JET-286,
  it used to retry every `failed` shot too). A listed shot whose words changed gets its
  opening still redrawn from the new words first. JET-250, JET-286.
- `POST /api/v1/music-videos/render/:jobId/stitch` — `202`; assembles a `blocked`
  render as it is, missing shots and all. Deliberate opt-in; `409` on any other status.
- `POST /api/v1/music-videos/render/:jobId/recut` `{ cutStyle: "calm" | "beat" | "fast" }`
  — `202`; re-stitches a finished video at another pace from the shots already filmed.
  Nothing is generated and nothing counts against the weekly seconds. Poll as usual:
  `recut` on the payload is `{ status: "stitching" | "ready" | "failed" | "kept",
  cutStyle, url, error, canUndo }` (`null` until asked). `url` is a preview; the video
  does not change until kept. `409` if the render is not finished or one is already
  stitching; `400` for an unknown `cutStyle`. JET-377.
- `POST …/recut/keep` — `200`; the ready re-cut becomes `finalVideoUrl` (here and on the
  project) and `cutStyle` on the payload names it; caption corrections keep that pace.
  `POST …/recut/undo` — `200`; puts the previous video back, and the re-cut returns to
  `ready` so it can be kept again. One step of undo. `409` when there is nothing to keep
  or undo.
- `POST /api/v1/music-videos/render/:jobId/reel` — `202`; a 30-45s 9:16 cut of the hook
  (from the first chorus's downbeat to a downbeat 30-45s later), captions as the video
  has them. `reel` on the payload: `{ status, url, error }`. Never replaces the video. A
  16:9 render's reel is cropped to fill the frame (soft: the shots are 720p, 1080p on Best); until
  video-processing ships JET-379 it is letterboxed instead. `409` when the video is
  shorter than 30s.
- **Versions (JET-380).** Every re-cut and reel is kept; none is overwritten. The first
  stitch is the `original` version (id `v_original`, backfilled for older videos). The poll
  now also carries `currentVersionId`; `recut` and `reel` above are the newest of each.
  `POST /api/v1/music-videos/render/:jobId/versions/:versionId/use` — `200`; a ready re-cut
  or the original becomes `finalVideoUrl` (render and project). `409` for a reel, a version
  not ready, or an unfinished render; `404` for an unknown version. `…/recut/keep` = use the
  newest re-cut; `…/recut/undo` = go back to the version before the last switch (one step).
- **Start on the chorus (JET-383).** Some directors open with 4-6s of the first chorus
  before the song plays from the start (the cold open). `POST …/:id/render` takes
  `coldOpen: true|false` (absent = the director decides; false = never). `…/recut` takes
  `coldOpen` with or without `cutStyle` (at least one), so a finished video can lose or
  regain it as a new version to keep or undo. `GET /directors` cards carry `coldOpen:
  true` where the director can do one for this person; `/detail` `video.coldOpen` is
  `{ available, on, choice }` (choice `null` = the director's). `available` is false when
  the chorus sits under 8s into the window: a window that opens on the chorus has none.
- All three are off until the app ships them (`404` "Re-cut is not available yet";
  PostHog `render-recut` turns them on per user), and share a limit of 5 an hour per
  person (`429`).
- `GET /api/v1/music-videos/:id/detail` — everything the finished-video screen shows, in
  one owner-checked read (`404` for anyone else's project). JET-380.
  ```
  { video: { id, title, createdAt, completedAt, durationSeconds, aspectRatio, tier, cutStyle,
             filmedOn: { model, label, resolution } | null,   // null: no render. Before JET-597: 720p
             finalVideoUrl, posterUrl, renderJobId, currentVersionId },
    director: { id, name, avatarUrl, tagline },          // tagline: the card's traits, " · "-joined
    direction: { story?, cast?, place?, mood?, look?, where? },   // labels as the person saw them; place is absent when where is set (where replaced it)
    song: { title, durationSeconds, bpm, language, window: { startSeconds, endSeconds } | null },
    feedback: { rating: "up"|"down", reasons[], note, versionId, updatedAt } | null,
    publish: { status: "ready"|"writing"|"failed", caption, hashtags[] } | null,   // hashtags never carry "#": add it to show them
    assets: {
      shots: [{ index, startSeconds, endSeconds, sectionLabel, lyricLines[], shotSize, videoUrl, stillUrl }],
      stills: [{ kind: "opening"|"closing"|"plate"|"location", url, shotIndex?, label }],
      cast: [{ tag, name, imageUrl, summary }],   // imageUrl: the portrait, else the opening still of a shot they are alone in, else ''
      versions: [{ id, kind: "original"|"recut"|"reel", cutStyle, url, posterUrl, durationSeconds,
                   aspectRatio, status: "stitching"|"ready"|"failed", error, createdAt, isCurrent }] } }
  ```
  Facts and pictures only: no prompts, cost, flags or special request. `videoUrl` is `''`
  for a shot that did not film. All URLs are permanent public GCS links. `publish` reads
  `writing` the first time a finished video is opened without one (poll `/detail` again).
- `PUT /api/v1/music-videos/:id/feedback` `{ rating: "up"|"down", reasons?: ("mood"|"faces"|
  "offbeat"|"lyrics"|"fake"|"other")[], note?: string<=500, versionId? }` — `200 { feedback }`;
  one per person per video, the latest wins. The server sends PostHog `$ai_feedback` on the
  render's trace with the rating and reasons, never the note, so **the app stops sending its
  own**. `DELETE …/feedback` — `200 { feedback: null }`. `404` for anyone else's. JET-380.
- `POST /api/v1/music-videos/:id/publish/rewrite` — `202 { publish: { status: "writing", … } }`;
  writes a fresh caption (poll `/detail`). Written from the title, director, direction
  labels and logline, in the song's language — never from the special request. Shares the
  5-an-hour limit with re-cuts and reels (`429`); `409` before the video is finished; `404`
  while PostHog `publish-kit` is off. The first caption is written when a render finishes. JET-380.
- `GET /api/v1/music-videos/:id/song-read` — what the song is doing: `bpm`,
  `beatsPerBar`, `downbeats[]`, `energy[]` (one per bar, 0-1) and `sections[]` with
  their timed lines. The same read the planner cuts to, so a screen showing it and a
  render using it cannot disagree. `sections` may be `[]` (JET-299): a short or wordless
  track where no words were heard still has a tempo, and answers `200` with its `bpm`,
  `downbeats` and `energy` — draw the tempo, and say plainly that no words were heard.
  `404` only when there is no read at all (no tempo found, or the read is unavailable).
  Either way the render falls back to duration packing when there are no sections.
  JET-206, JET-299.
- `POST /api/v1/music-videos/song-read` — the same read keyed on the audio instead of
  a project. Body `{ audioUrl }`. For the screen between upload and the brief, where
  no project exists yet and creating a draft one would put a row in the Library for
  every abandoned file. POST, not GET: a signed audio URL does not belong in a query
  string or an access log. Same body and same `404` as the route above. JET-214.
  Both song-read routes also return `edited: boolean` — true when this caller's
  corrected lyrics (below) replaced some lines. JET-266.
  Each line may also carry `roman`: the line in Roman letters, as the captions burn it
  (from video-processing-backend, JET-268). Absent for Latin-script songs, for reads
  made before it, and on any line the caller corrected — a correction replaces both
  `text` and `roman`. Sending a line back as its own `roman` is not a correction. JET-269.
  A line may also carry `words: [{ text, start, end, roman? }]`, each word's own time, and
  `doubtful: true` on a line worth checking. Doubtful is a hint: about half of the marked
  lines are wrong. Both are absent on older reads and typed lyrics; a corrected line keeps
  `words` and loses `doubtful`. A song whose words failed is read again on its next use, and
  a person's corrections move with their lines when a song is read again. JET-640.
- `GET /api/v1/music-videos/direction-options` — the guided choices the app draws:
  `{ story, cast, place, mood }`, each `[{ id, label }]`. The prompt text behind an id
  is ours and never sent. `look` is not here: it is the app's own visual-style id. JET-272.
- Guided direction on the project (`POST /api/music-videos`, the save). Optional
  `direction: { directorId?, story: performance|mixed|story, cast: solo|duo|band|crowd,
  place: city_night|nature|stage|home|road|fantasy, mood: euphoric|romantic|dark|
  nostalgic|defiant|calm, look: string<=64, special?: string<=300 }`; `null` clears it,
  absent keeps it, an unknown id is a 400. When present it replaces `directionPrompt`
  in the treatment, shot list, script and casting prompts, as fixed text per id (same
  object, same text); `story` sets the performance share and `cast` the cast size, over
  the director's defaults. A project with only `directionPrompt` renders as before. JET-272.
- `POST /api/v1/music-videos/brief` now also returns `ranked: { story, cast, place,
  mood }`, each the group's option ids, best fit for the song and director first (the
  first is the recommendation); always every id, catalogue order if the model did not
  rank. `questions` and `pitch` are unchanged. When a `pitch` is returned, the first id
  of each group is the option that pitch describes (the model declares it and we promote
  it), so a preselection never contradicts the director's sentence. Direction-option
  labels are the app's own wording (story: The artist performing / Performing and story /
  A story with actors; cast: Just one / Two / Three or four / A crowd); ids are the
  contract. JET-272.
- `POST /api/v1/music-videos/brief` accepts optional `trim: { startSeconds, endSeconds }`
  (end > start, else 400), the same window `/estimate` and `/render` take. With it, the
  pitch and suggestions are written about that stretch only and the lyric sample comes
  from inside it; without it the brief is exactly as before. JET-340.
- `POST /api/v1/music-videos/brief` accepts optional `picks: { story?, cast?, place?, mood?,
  where? }` (option ids; `where` string <= 200): what the person already decided, from a
  starter look or by hand. With it, and a director, the `pitch` is written to those picks
  and each picked id comes first in `ranked`. Send only what the person chose, not what an
  earlier director filled in. Unknown ids are ignored, never a 400. Without it the brief is
  exactly as before. At render, when `pitch` and `direction` still disagree on who, where
  or mood, `direction` wins. JET-590.
- `POST /api/v1/music-videos/brief` accepts optional `references: [{ elementId, role, castTag?, forElementId? }]`,
  the same list a render takes. With it the pitch, suggestions and picks are written around those people, places and
  things; their places come first in `places` under their own names (after `picks.where`, if sent), and the first
  `ranked.cast` has room for everyone sent unless `picks.cast` is. A made set may still be `drawing` or in `review`
  here; the render still needs it `live`. 400 for an element that is not theirs or a face with no consent, 403
  `references_off` as at render. An element with no description gets one (and a name, if it had only "Place 2") from
  its picture, saved on it. Send the same list again at render. Without it the brief is exactly as before. JET-643.
- `POST /api/v1/music-videos/brief` also returns `places: [{ place, why }]` — 0 to 4
  concrete places read from the lyrics, the director's pick first; never a place this
  person's last 3 renders used. `[]` when the call failed. The place a person taps (or
  types) goes on the project as `direction.where` (string ≤ 200, optional): it replaces
  the `place` id's phrase in every prompt and is treated as a commitment. Without it,
  `place` works as before. Each call-sheet `sections[]` entry's `index` is the scope for
  "change this part's place": `POST …/edits` with `{ scope: { section: index } }`; the
  part's `place` then shows the new place. JET-342.
- `POST /api/v1/music-videos/story-ideas` — "Which story?": three story ideas for this song, each with its own
  director, before anything is picked. Body `{ audioUrl, title?, language?, trim?, references?, trueStory?, again? }`;
  the first five mean what they mean for `/brief`. `trueStory` (string, at most 600) is the person's own "What really
  happened?". Returns `{ ideas: [{ id, kind, title, pitch, director: { id, name, avatarUrl }, picks: { story, cast,
  place, mood, where } }] }`: exactly 3, the first is the one to preselect. `title` (a few words) and `pitch` (2 or 3
  short sentences) are in the reader's language. `kind` is a word for our own use, one of `moment|journey|secret|
  goodbye|reunion|rivalry|dream|celebration|performance`; treat an unknown one as absent.
  - **To film an idea** send what a film already takes: `director.id` as `directorId` and `direction.directorId`,
    `pitch` as `pitch`, and `picks` inside `direction` (with your own `look`). When the person changes a pick by
    hand, send theirs: `direction` wins over the pitch. If they told what really happened, send it as
    `direction.trueStory` (optional, at most 600): the story, places and cast are then built on it.
  - The answer is kept for this person, song, stretch, language, references and true story, so opening the step again
    is instant and costs nothing. `again: true` writes three others and keeps those instead. A new call takes about
    15 to 25 s and costs one flat price, whatever the song: nothing is charged when `ideas` comes back empty.
  - `POST /api/v1/music-videos/price/story-ideas` -> `{ credits }`, free: what the same body would cost on `/story-ideas`
    now. `0` when it would give the ideas already written; with `again: true` always the full price. It never starts a
    song read. Send `credits` = the price shown with `/story-ideas` (optional): 409 `price_changed` (`details.credits`)
    if it went up, before anything is written or charged. 402 `insufficient_credits`. JET-676.
  - `202 { status: 'reading_lyrics' }` while the song is still being read, as `/brief`: ask again. `ideas: []` with
    200 means none could be written (no words heard, or the call failed): show the first three directors of
    `GET /directors` with their one line instead, and let the person go on. 400, 403 `references_off` and the credit
    refusals are as on `/brief`. `/brief` itself is unchanged. JET-664.
- `POST /api/v1/music-videos/special/understand` — understands the optional special
  request before a render. Body `{ special (<=300), answer?: { key?, optionId?, text? (<=200) },
  language? }`. Returns `{ understood, kind: named_title|genre|era|aesthetic|person|brand|plain,
  reference, wants: title_itself|genre|look|unsure, needs: [{ key, question, options:
  [{ id, label }], recommended }], recommendation: { ingredients, reason } | null }`.
  A named title, person or brand whose intent is unclear returns ONE `needs` (3-4
  options, `recommended` is an option id) and no recommendation; call again with `answer`
  (an option id or the creator's own words) to get `recommendation`: the reference as
  filmable ingredients, never containing the name, plus a one-line plain reason. Anything
  else returns its `recommendation` at once, and `plain` returns neither. A named
  reference always gets a question or a recommendation: if the model's question is
  unusable, a fixed one comes back (`Like <reference> how?`, ids look_and_colour,
  action_and_pace, genre, all_of_it; English). `reference` is only words from the request.
  The call is output-capped, low-temperature and retried once on an unparsable answer. `understood:
  false` means the call failed and nothing was checked: the request goes as written
  and `promptSafetyV1` still rewrites names. Costs one text call, no render charge.
  The app stores the accepted text as `direction.ingredients` (<=600); when set it is
  baked in place of `special`, so the title never reaches a prompt. The brief/treatment
  `needs[]` and the render review hold are NOT built yet. JET-273.
- **Ownership (JET-278).** The legacy project routes (`GET /`, `GET /characters`, `GET /:id`,
  `POST /`, `DELETE /:id`) act only on the signed-in caller's projects. The caller is the
  token's user; a `userId` in the query or body is ignored. Someone else's project id answers
  `404` (like a missing one) on get, save and delete, and nothing is changed or removed; a
  save to another user's id is a `404`, not a takeover. `GET /` and `GET /characters` no
  longer accept `?userId=` for another user. Missing token is `401` (was `400 userId is
  required`). The share routes were already owner-only.
- `POST /api/v1/music-videos/estimate` — price per tier before anything is planned.
  Body `{ audioUrl | seconds, aspectRatio?, lipSync? }` (`lipSync`: see `api-models.md`; `seconds` wins; `aspectRatio` is
  accepted and changes nothing today). Returns `{ seconds, tiers: [{ tier, floor,
  ceiling, currency: 'USD', resolution }] }` for demo, standard and hero (`resolution`, e.g. `"1080p"`, is
  what that quality films at on this model and plan. JET-597). No LLM call, so cheap to
  call on every screen open. A plan's real range lands inside it for a typical cut; the
  call sheet's figure remains the one to quote once a plan exists. `202 reading_lyrics`
  as song-read when `audioUrl` is new; `422` when its length cannot be read. JET-271.
- `PUT /api/v1/music-videos/lyrics` — the creator's corrections to the read's words.
  Body `{ audioUrl, lines: [{ start, end, text }] }`, 0-400 lines, `text` 0-300 chars.
  Text only: each line carries the `start`/`end` the song read gave it, unchanged, and
  is matched back on those. `text: ''` removes the line; a read line not sent stays as
  heard. Stored on the song read as one entry per user (a library track is shared between people), so it
  never changes anyone else's read. From then on that user's song-read, brief and
  render (planner lines, casting, captions) use the corrected words. `lines: []`
  clears them. `404` if the song has not been read yet. Returns `{ success, edited, restitching }`.
  JET-266. Since JET-308 the captions burn them too: every render reads this user's
  corrections when it stitches, so a correction saved while it films is in the video.
  And every **finished**, captioned render of this user on that song is stitched again
  in the background with the new words (`restitching` = how many were queued; a render
  whose words did not change returns at once). No shot is re-filmed. The current
  `finalVideoUrl` stays until the new one lands, and stays if the re-stitch fails;
  the render state shows `captionsUpdating: true` meanwhile, then a new `finalVideoUrl`.
  So does the project, `GET /api/music-videos/:id` → `captionsUpdating` (JET-310), which
  is the one to poll from the video screen: the render route answers 404 once a render
  has finished. Absent on projects saved before it, which means false.
- `PUT /api/v1/music-videos/lyrics`, by line id (JET-632). Send this kind when song-read gives
  lines an `id`. Body `{ audioUrl, lines?: Fix[], echoes?: [{ id, wantLips: true|false|null }] }`.
  **Only what is sent changes**; everything else stays. A `Fix` is one of:
  `{ id, start?, end?, text?, voice? }` changes a line (`text: ''` removes it; `voice` is an id from
  `voices`, or `null` for nobody on camera; sending the words unchanged says they are right and
  clears `doubtful`); `{ added: true, start, end, text, voice? }` adds one; `{ id, undo: true }`
  goes back to what was heard. Split = a shorter line plus an added one. Join = a longer line plus
  a removed one. Every line needs `id` or `added`, never a mix with the text-only kind above.
  Returns `{ success, edited, restitching, plansUpdated, stillTiming }`. The words of a line with new
  words or a new time are then found on the voice, that stretch only: `stillTiming: true` on
  song-read until done (usually under two minutes). Plans waiting for a yes take the new words and
  singer at once (`plansUpdated`); a finished film only gets new captions. `409` = the line or echo is
  not there any more, load song-read again; `400` = bad time, or a voice this song does not have.
  A text-only save keeps every fix made by id. `lines: []` with no ids still clears everything.
- Song-read adds, all optional (JET-632): on each line `id` (kept when its time changes), `fixed: true`
  when this person changed it, `voice` (who sings it, `null` = nobody could be told), or
  `sungBy: [{ start, end, voice }]` when singers share it; and beside `sections`,
  `voices: [{ id, gender, description }]`, `echoes: [{ id, start, end, text, voice, lips, reason,
  wantLips? }]` and `removed: [{ id, start, end, text }]`. `voices` and `echoes` are there only after a
  lip-sync plan has listened to the song. `wantLips` is the person's choice; `lips` is what the film
  does, and is always `false` until the echo rules are settled. `singer` on given lyrics is still the
  name from their file.
- Song-read adds `lipSync?: { ready: true } | { ready: false, reason, message }` (JET-667): whether
  this song can have singing shots. `reason` is `no_words` (none heard), `typed_lyrics` (the lines are
  not timed to the voice) or `no_vocals` (its voice has not been separated); `message` is ready to
  show. Absent = not known yet, for example while given lyrics are still being timed (`stillTiming`).
  It says nothing about the video model: that is `lipSync` on `GET /api/v1/models`.
- Starting a film with `lipSync: true` that cannot have it is a `400`
  `{ code: 'lip_sync_unavailable', message, details: { reason } }` with the same reasons and messages,
  or `model` (this video model cannot, or this server is not set up) or `voices` (we could not tell who
  sings; trying again can help). `create-and-render` puts the same `code`, `message` and `details` on
  `startError`. Before JET-667 the code was `VALIDATION_ERROR`, and `invalid_request` on `startError`.
- Later, not sent yet: `echoChoice: true` on song-read, once a person's `wantLips` moves lips. Hide the
  echo choice while it is absent (D-176).
- `DELETE /api/v1/music-videos/lyrics` — body `{ audioUrl }`; back to what was heard.
  Removes the corrections and any lyrics the person gave (JET-629).
  Returns `{ success, edited: false, restitching }`, re-stitching as above. JET-266, JET-308.
- `POST /api/v1/music-videos/song-read/cancel` — body `{ audioUrl }`, `200 { cancelled }`.
  Call it when the person leaves a song before its read is done. It drops only the
  caller's interest; the read stops (`cancelled: true`) once no other person and no
  render wants it. A person stays interested while they asked within 2 minutes, so an
  app that is killed has its read stopped 2 minutes later anyway. Asking for the read
  again afterwards starts it fresh. JET-446.
- `POST /api/v1/music-videos/transcript/warm` — `202` and nothing else. Body
  `{ audioUrl }`. Not project-scoped, because the point is that it is called at
  **upload**, before a project exists. Fire and forget: nothing depends on it, nothing
  waits for it, and it never fails the caller. JET-208.

#### Warming the transcript

Whisper costs 99s of cold model load the first time a process touches it, and 6.2s
after. There are three triggers for it now, each only making the next cheaper:

1. this route, at upload — minutes before a render, while the user reads the brief
2. the render's own prefetch, at `startRenderV1` (JET-201)
3. the stitch, inline, which is where it was before any of this

A client that never calls the first is identical to today. Calling it twice for the
same audio runs Whisper once: the transcript is cached on the audio's bytes (D-021).
It warms unconditionally, since `showLyrics` is not known at upload time — one
Whisper run against a 24h cache is the better side of that trade.

The words themselves are kept when the transcription answers, in `TranscriptV1` keyed
on the audio URL. video-processing-backend's copy is a cache of 24 hours and 64 entries,
so this is the durable one. The cast and the story are written from what the user typed on
the project, else from the song read as it is now with their corrections, else from this
transcript. Nothing is copied onto `MusicVideo.lyrics` any more (JET-640, replacing that part of D-030).
Captions burn the song read's own words and times: every captioned stitch sends them whole,
and the video service transcribes only a song we hold no words for.

### The state payload

Identical from start, project lookup, poll and every SSE event, so a client needs one
parser.

```jsonc
{ "jobId": "mvr_…", "musicVideoId": "mv_…",
  "status": "rendering",        // queued | anchoring | rendering | verifying
                                // | stitching | blocked | paused
                                // | completed | failed | cancelled
  "progress": 62,               // 0-100
  "captionsUpdating": false,     // true while a finished video is re-stitched with corrected lyrics (JET-308)
  "modelKey": "omni", "tier": "standard",   // demo | standard | hero
  "filmedOn": { "model": "omni", "label": "Omni", "resolution": "720p" },  // show label and resolution as sent; absent on older servers (JET-597)
  "aspectRatio": "9:16", "concurrency": 6,
  "clipsTotal": 33, "clipsDone": 20, "clipsRefused": 0,
  "anchorsTotal": 34, "anchorsDone": 34,
  "worstSeamScore": 5.4, "seamThreshold": 9.0,   // null until verifying
  "estimatedCostUsd": 26.01,     // the floor: clips + stills, nothing re-done
  "costCeilingUsd": 31.84,       // the most this tier's allowances can add
  "discardedSeconds": 4.0,       // generated, then cut off at assembly (D-027)
  "finalVideoUrl": "", "error": "", "resumable": false,
  "resumeQueued": false,         // resume pressed, waiting on in-flight shots (JET-249)
  "plateUrl": "https://…",      // the reference sheet the stills were drawn against
  "clips": [{ "index": 0, "sceneIndex": 0, "status": "done", "state": "finalized",
              "durationSeconds": 8, "videoUrl": "https://…",
              "openingFrameUrl": "https://…",   // the still this clip opens on
              "sectionLabel": "chorus", "startSeconds": 41.74, "musicalSeconds": 5.217,
              "seamScore": 5.4, "seamScores": [8.1, 5.4], "attempts": 2,
              "error": "" }],
  "warnings": [{ "sceneIndex": 3, "reason": "…", "rewritten": "…" }],
  "stage": "filming", "stageCount": 12, "stageTotal": 31,
  "director": { "id": "zoya", "name": "Zoya" },   // '' for the house style
  "crew": [{ "at": "2026-10-23T…", "chair": "music supervisor",   // the crew's handoffs, oldest first,
             "line": "Heard the track: 164 BPM, 1 section" }],   // written for people; show as-is
  "updatedAt": "2026-10-23T…" }
```

`anchoring` and `rendering` overlap (JET-296): a shot starts as soon as the two key
frames it is pinned to are drawn and checked, so the status turns `rendering` while
`anchorsDone < anchorsTotal`. Keep showing key-frame progress until they are equal.
Guarantee (JET-539): once any clip is `generating`, `regenerating`, `done` or
`refused`, `status` is never `anchoring` and `stage` is never `drawing_frames`, on the
state payload, the SSE stream, or the project list (`renderStatus`, `progress.stage`).
`previewing` is unaffected. No new values: the server only stops reporting an earlier phase.

Clip status is `pending | generating | done | regenerating | failed | refused`, and
`state` is what to actually put on a tile: `queued | generating | checking |
regenerating | finalized | failed | refused`. Use `state`, not `status` — `done` means
the clip has a video, not that it is finished, because a bad seam re-renders it.
Deriving that in each client is how two clients come to disagree.

On a `refused` clip, `error` is written for the person who wrote the prompt, not for a
developer — show it.

A `refused` clip also carries `refusal` (null on every other clip). JET-250:

```jsonc
"refusal": {
  "cause": "real-person",          // real-person | copyright | content
  "suggestedPrompt": "A pop singer in her thirties on a stadium stage, …"  // or null
}
```

`cause` is for picking an icon or a headline; `error` stays the sentence to show.
`suggestedPrompt` is a rewrite of the clip's `prompt` that changes as little as it can
to get past the provider — pre-fill an editable field with it, never send it unseen.
It is written when the render goes `blocked` (one text call for all refused shots), so
it may be null for a moment on a clip still refusing mid-render, and stays null when
no rewrite could be had: fall back to the current `prompt` then.

Every **missing** shot (`failed` or `refused`) also carries `failure` (null on every
other clip). It is the one object a fix screen needs, for both kinds. JET-286:

```jsonc
"failure": {
  "cause": "no_video",       // refused | timeout | no_video | quota | error
  "likelyReason": "The video service sent nothing back for this shot. …",  // show it
  "prompt": "close shot, slow push in. @image1 looks up at the rain. …",    // the line to edit
  "sentPrompt": "… the line, plus location, cast, look and fixed instructions",  // what the model got
  "suggestedPrompt": "close shot, slow push in. A young woman looks up …"   // or null
}
```

- `prompt` is what a fix replaces; pre-fill the editable box with `suggestedPrompt`.
- `sentPrompt` is read-only context ("what we asked for"); never send it back as the fix,
  it already contains text the server adds again.
- `suggestedPrompt`: for `refused` and `no_video` (usually a silent safety filter) a
  rewrite, or null while none has been written yet or none could be had; for `timeout`,
  `quota` and `error` the shot was fine as written, so it is `prompt` itself.
- On a `failed` clip `error` is now the same plain sentence as `likelyReason` (it used to
  be the provider's raw message). The raw message stays on the server.
- A fix that changes a shot's words also redraws its opening still from the new words
  before re-rendering it. Only the shots listed in `…/clips/fix` are retried; a failed
  shot left out of the list stays failed.

### Directors

`GET /api/v1/music-videos/directors?language=&audioUrl=&title=` → `{ defaultId, directors: [{ id, name, intro, knownFor, avatarUrl, traits }] }`.
Eleven directors: the three general ones (`stays-close`, `fills-floor`,
`holds-frame`), four regional ones (`punjabi-pop` Jassi, `bollywood` Rohan,
`devotional` Gauri, `indie-hindi` Neel),
and `bhojpuri`, `street-pulse`, `coastal-getaway` and `neon-chase`. Ids are stable. All eleven have a portrait
(512x512 webp); keep the monogram for `avatarUrl: ''`, which a future director may
still send before its art ships.

With `audioUrl` (the song picked, as sent to song-read; `title` optional), the list is
ordered for that song: the regional directors whose music it is first, then the general
three, then the other regional ones, and `defaultId` is the best match (pre-select it).
Only a song the server has already read is ranked. Since JET-305 the server works out
where the song is from as soon as it reads it, so this is normally instant once song-read
has answered (a few seconds after, the first time); otherwise, or if working out where
the song is from takes over 8s the first time, the plain order and `stays-close` come
back. The answer is cached per song, so asking again is instant.

### Where the song is from

The render summary carries `songContext` (JET-288): where the planner decided the song
comes from, researched once before casting. The cast, wardrobe and places are chosen to
fit it. Null until casting, or when nothing could be worked out (most English pop).

```jsonc
"songContext": { "language": "Punjabi", "region": "Malwa, Punjab", "community": "…", "confidence": "high" }
```

Show it on the call sheet ("Set in Malwa, Punjab"), only when `confidence` is not `low`.
If it is wrong, the fix is the creator's own direction text: what they ask for always wins.

### Pictures before there is video

A render draws every anchor still before it renders a single clip, which is minutes of
a progress sentence and nothing else. Those stills are already paid for, so they are on
the wire (JET-205):

- `plateUrl` — one six-panel reference sheet of the cast and the location for the whole
  song, drawn first and used to keep every still consistent (JET-203).
- `clips[].openingFrameUrl` — the still that clip was pinned to open on. Anchor `i` is
  clip `i`'s opening still; the mapping is done here so no client repeats it.

Both are `""` until drawn. A still is what the shot is **aiming at**, not what
rendered — replace it with the clip's own frame once `videoUrl` lands.

### Cuts come from the song now

A render plans its clips from the song's own structure when one can be read: a scene
is a section, a clip is a whole number of bars chosen by that bar's energy, and the
opening shot of the loudest section holds a bar longer. `durationSeconds` is what the
model was asked to generate; `musicalSeconds` is how much of it the music wants, and
the difference is trimmed at assembly (D-031, D-027). `sectionLabel` is a guess and
`startSeconds` is not — show the boundaries, be careful with the names.

Both are `null`, and `sectionLabel` `""`, on a render cut the old way: an instrumental,
a song whose read was unavailable, or a plan made before this existed. That fallback
is deliberate — the musical cutting can fail without the render failing.

`discardedSeconds` is video that is generated and then trimmed away, because the
music asks for lengths no model offers. It is part of what the render costs, so it is
reported rather than hidden — that was the condition D-027 was taken under. Measured
on a real 4:16 track at 80 BPM: 259s generated for 255s of music, so 4s. `0` on a
render cut by duration.

`seamScore` is a continuity measurement and only exists where continuity is wanted.
A clip whose next clip starts a new **scene** is not pinned to that scene's opening
still and is not scored against it — two shots that match across a cut read as a jump
cut, and asking a four-second clip to arrive at the next scene then charging it for a
re-render when it does not is money spent making the video worse (JET-210). The
distance across the cut is still measured and stored on the plan as `breakScore`, but
nothing acts on it yet and it is not on the wire: there is no measured band for "too
similar across a cut", and picking a threshold before measuring one is what the old
4.0 cost.

`warnings` lists scene prompts that were **rewritten before rendering** because the
provider would have refused them. Show them: a storyboard silently rewritten on
someone's behalf is worse than the refusal it prevented.

`warnings` is on every state (not only `blocked`) and is `[]` until the direction pass
has run.

`stage`, `stageCount`, `stageTotal` say what the render is doing right now, for a
one-line narration (JET-274). `stage` is one of `reading_song`, `writing_shots`,
`casting`, `drawing_frames`, `filming`, `checking`, `cutting`, `lyrics`, `polishing`,
`uploading`; the names are ours and the app words them. A fresh render moves
`reading_song` → `casting` → `writing_shots` → `drawing_frames` → `filming` → `checking`
→ `lyrics` → `cutting`. `polishing` and `uploading` are reserved and never sent today:
the stitch is one remote call we cannot see inside. `stageCount` / `stageTotal` are
derived from the plan on every read: filming = clips done / clips, drawing_frames =
frames drawn / frames, writing_shots = null / shots; otherwise null. `stage` is `""` when
the render is `completed`, `failed`, `cancelled`, `review`, `blocked` or `paused`. Old
clients ignore all three.

`drawing` says what is being drawn before the shots' own pictures (JET-681), which takes
minutes while `stageCount` is still 0. `null` unless `stage` is `drawing_frames`, and on
films planned before it existed:

```json
"drawing": { "now": "pictures", "done": 7, "total": 23,
  "pictures": [{ "kind": "person", "name": "Jassi", "url": "https://…" }] }
```

`now` is `pictures` (people, places and props), then `planning` (each shot is written from
those pictures, about half a minute, nothing is drawn), then `shots` (use `stageCount` /
`stageTotal`). `kind` is `person`, `place` or `thing`. `pictures` grows as each one lands,
oldest first; the same name can come more than once (front, side, back). `done` also counts a
picture that could not be drawn. `total` can go down when a place is found in our library.
Sent on the poll and on the event stream, which gets one event per picture.

### `blocked` — a song with holes is not a shorter song

Measured on the first live render: 20 of 31 shots were refused by the provider and the
remaining 11 were stitched anyway, producing a video that holds a frozen frame for
minutes against a full-length track. That looks like it worked, which is worse than
failing.

So a render that finishes with ANY shot missing now ends as `blocked` and is **not
assembled**. `error` names how many shots are missing and what to do. Everything that
did render is kept and paid for once. Three ways out, all the caller's choice:

- fix the missing shots with edited prompts, all at once (`…/clips/fix`) — each refused
  shot carries a cause and a suggested prompt to start from
- re-render one missing shot with an edited prompt (`…/clips/:idx/rerender` with `prompt`)
- assemble it as it is (`…/stitch`)
- cancel it

`blocked` is terminal for the workers — nothing resumes it on its own — but it is NOT
"finished": `GET /:id/render` still returns it, and starting a new render on that
project is refused with a `409` until it is dealt with, so a second render cannot
quietly abandon the first one's spend.

### Stopping is not discarding

`cancel` ends a render; `pause` holds it. Both stop dispatching at the next unit
boundary and both let the clips already in flight land and keep them, because that work
is paid for either way — the difference is what is true afterwards. A `paused` render is
one somebody is still watching: it is not terminal, nothing sweeps it, a deploy does not
restart it, and `…/resume` continues it for the price of the clips that were never
started. That is the whole point of it — watching a plan go wrong at shot 9 used to mean
cancelling, and the only thing on offer after cancelling was paying for all 45 again.
Starting a new render on that project is refused with a `409` while one is paused, for
the same reason `blocked` refuses it: resume it or cancel it first, so a second render
cannot quietly abandon the first one's spend.

A render cancelled at clip 8 of 31 still holds 30 anchor stills and 8 clips that were
paid for — on one real render, $6.40 of clips and every still. `cancelled` and
`failed` are terminal for the workers, but they are not finished business, so the
project lookup returns them with `resumable: true` and `POST …/resume` continues from
the checkpoints. Resuming that render costs $18.40; restarting it costs $24.80.

Starting a NEW render is never refused because of one of these — a render somebody
ended should not stop them starting another. Only an in-progress, `blocked` or `paused`
render does that.

### What a tier changes, and what it cannot

A song's base cost is its length times a price per second, and the length is the song's
— no tier makes a four-minute track shorter. What a tier sets is the only part of a
render whose size is a choice: what is spent checking the work and doing it again.

| tier | re-renders it will pay for | continuity checks | 31-clip song |
| --- | --- | --- | --- |
| `demo` | none | off | $26.01 flat |
| `standard` | a fifth of the clips, at least one | on | $26.01–$31.84 |
| `hero` | half the clips | on | $26.01–$39.04 |

`standard` is what every render did before tiers existed, down to the arithmetic, which
is what makes omitting `tier` safe.

**The tier does not pick the model.** Omni and Seedance 2.5 both render; a client
picks with `models.clip` on estimate and render (see `api-models.md`), and the options
come from `GET /api/v1/models?tier=`. Omitting it keeps the project's model, as before.
Updated JET-556.

**Both numbers are available before anything is bought**, on the state payload and on
the call sheet the review gate shows (D-051): they are arithmetic over a plan that
already exists, not a forecast. `estimatedCostUsd` is a floor and `costCeilingUsd` is a
ceiling; on `demo` they are the same number.

### How the cost is arrived at

`estimatedCostUsd` **changed meaning on 2026-11-04** and went up by about a dollar a
song: it used to be the clips alone and it is now every line of the bill with a
published rate. The clips were 95% of a render, which is why one line passed for the
whole thing for so long. D-069.

The call sheet carries the itemised version as `cost`, and every line states where its
figure comes from:

| line | 31-clip song | basis |
| --- | --- | --- |
| clips | 248s at $0.10/s = $24.80 | `published` — provider rate × a count we know |
| stills | 36 images at $0.0336 = $1.21 | `published` — 32 anchors, 1 plate, 3 cast portraits |
| planning calls | 3 text calls | `metered` — per token, logged per call, not forecast |
| continuity checks | 63 vision calls | `metered` — same |
| song read, transcription, seams, stitch | — | `ours` — video-processing-backend (D-014) |

Only the `published` lines are in the totals, and `cost.excludes` names the ones that
are not, so a total is never read as the whole bill. The metered lines are deliberately
not estimated: they are priced per token, a long song costs several times a short one,
and a plausible-looking figure that turns out wrong is worse than a line that says
"measured, not predicted". Their call counts are exact, and every call is already
recorded with its real cost by `tokenLogger` into `GenerationLog`.

### Things a client has to know

- **A render is in progress for exactly the statuses that are not terminal.** The
  `409` from a second `POST …/render` and the `404` from `GET /:id/render` are driven
  by one query, so they cannot disagree. `blocked` and `paused` are the two
  non-terminal statuses with nothing actually running: both are waiting on a person,
  and both answer that `409` with what to do about it.
- **The SSE stream ends on `paused`**, as it does on the terminal statuses. The clips
  still in flight land on the plan afterwards; read them from the poll route. Streaming
  past a pause would send `rendering` events to a client that had just been told
  `paused`.
- **Clips complete out of order.** Six render at once; `clips[]` is index-ordered,
  arrival is not.
- **Per-scene progress is also written to the project**, as
  `storyboard[i].clipUrl`, `.clipUrls` and `.status`, which is what v0 clients already
  read. A client can follow a v1 render without reading `clips[]` at all, and no data
  migration is needed to adopt v1 (D-008).
- The storyboard must be saved on the project **before** rendering: the plan is
  derived from it, along with `showLyrics` and `includeClipAudio`.
- One song is ~33 clips and ~$24.80. A one-scene project exercises every phase for
  about $0.80.
- **Scene prompts are checked and rewritten before any still is drawn.** The provider
  refuses real people's names and likenesses, and the anchor stills are generated from
  these prompts, so a likeness in the text becomes a likeness in the images and then
  every clip pinned to them is refused. Surface `warnings` so the author knows what
  changed.

## 2026-11-23 additions (JET-386 to JET-395)

All new fields are optional; nothing existing changed shape.

- `GET /api/music-videos` — every item has `thumbnailUrl` (opening still, else
  poster, '' if neither). Unfinished items have `progress: { stage, stageCount,
  stageTotal, clipsDone, clipsTotal, latestStillUrl }`. JET-387.
- `DELETE /api/music-videos/:id` — cancels the project's unfinished renders first.
  Their plans stay, cancelled. JET-388.
- `POST /api/v1/music-videos/create-and-render` — the app's whole draft plus every
  `/:id/render` field; optional `projectId` to retry a failed start; optional
  `Idempotency-Key` header. `202 { projectId, jobId, pollUrl }` once the project row
  exists. Storyboard and render start run on the server; `GET render/:jobId` is 404
  until they land. A failed start leaves the project `draft` with `startError:
  { code, message, details, at }`; a credit or limit refusal keeps its own `code` and fields
  in `details` (api-billing.md, JET-425). Limit refusals are the same as `/:id/render`. JET-391.
- JET-535: when every shot was filmed but video-processing refused the join request
  (400/413/422), `failure` is `{ cause: 'error', retryable: false }` with its own message.
  Same shape, no new cause value. A one-shot render (e.g. a short Hook) fails this way
  until video-processing accepts a single clip (JET-537), and then it finishes normally.
  No client change is needed for either.
- Render poll (`GET render/:jobId`, `GET /:id/render`) — `failure: { cause:
  refused|timeout|no_video|quota|provider_credit|error, refusalCause?, clipsAffected,
  retryable, message } | null`, set on failed/blocked. Limit refusals (429/503 on
  render, resume and create-and-render) carry `failure: { cause: 'limit', retryable:
  false, … }`. JET-390.
- `GET /:id/detail` — `assets.shots[]` add `castTags`, `videoStartSeconds`,
  `videoEndSeconds` (absent for a shot not in the cut). `assets.cast[]` adds `summary`
  (also on the call sheet's cast). Adds `recipe: { directorId, direction, where,
  special, visualStyle, aspectRatio, tier, showLyrics, captionStyle, window }`.
  JET-389.
- `POST /api/v1/music-videos/lyrics/given { audioUrl, content }` — the right lyrics, on any
  song but a library track (409), heard or not. `content` is pasted text or the text of an
  .lrc, .srt or .vtt file, up to 200,000 characters; the format is told from the content.
  Answers within about 20 s: `{ success, format: "text"|"lrc"|"srt"|"vtt", aligned, timing,
  stillTiming, lines: [{ start, end, text, words?, singer?, doubtful? }] }`. `timing`: `voice` =
  timed to the singing, `file` = the file's own times, `even` = spread evenly. `aligned` is
  true only for `voice`. `stillTiming: true` = better times are being found: ask song-read
  again every few seconds until it is false. `false` with `file` or `even` = the words could not be
  found in the song, so say the times are approximate. Section headings and singer names are
  taken out of the words. Replaces lyrics they gave before, and their corrections. Only this
  person sees them. 400 with a message to show when the file cannot be used. JET-629, D-167.
- Song-read, for a person who gave lyrics, adds `lyricsTiming` (`timing` above) and
  `stillTiming`. A correction sent on the earlier times still lands. JET-629.
- `POST /api/v1/music-videos/lyrics/manual { audioUrl, text, window? }` — typed lines on a
  song where nothing was heard. Answers `{ success, aligned, lines }`, now with `timing` and
  `stillTiming` as above; `aligned` is true when the lines were timed to the voice within
  about 20 s. 409 `lyrics_heard` when words were heard (use `PUT /lyrics` or `/lyrics/given`);
  409 on library tracks; 400 if more than 400 lines or any line is over 120 chars. Both
  song-read routes always carry `aligned`. JET-392, JET-629.
- `POST /estimate` — `tiers[]` add `typical`. `allowance` is always present:
  `{ unlimited: true }` when limits are off, else `{ unlimited: false,
  allowanceSeconds, secondsLeft, windowDays, trusted }`. JET-394. `trusted: true` = the
  person gets the team allowance (D-121, JET-502); the 429 `render_limit` body carries it too.
  While credits are enforced the allowance is `{ unlimited: true }`: credits are the limit (D-123).
- `GET /directors` with a read song — each card has `why` (70 chars at most).
  JET-395.

- Director v2, all additive (D-135). JET-541: render poll and `GET …/call-sheet` add
  `motif` ('' on older plans); a section where someone changes outfit carries a note
  "<name> changes into …" in its existing `notes[]`. JET-542: `POST /:id/render` and
  `POST /create-and-render` take optional `references: [{ elementId, role:
  face|wardrobe|place, castTag?: '@imageN', forElementId? }]` (max 4 per role); absent =
  the project's saved `references`, then none (identical render). 400 for an element
  that is not yours, a face without consent, or over the cap; 403 `references_off` when
  not offered. A refused render with an uploaded face keeps `refusalCause: real-person`
  with a kinder `message`. Face photos are the leads (`@image1..` in the order sent);
  when there are fewer than the director's cast range, the director casts the rest
  around them (call sheet `cast` then has more people than faces sent). JET-543 (404 while not offered): `GET
  render/:jobId/treatment` → `{ treatment: { logline, motif, language, sections: [{ index,
  label, beat, place, timeOfDay }], editable } }`; `PATCH render/:jobId/treatment {
  logline?, motif?, sections?: [{ index, beat?, place?, timeOfDay? }] }` → `{ edit }`, a
  dry run in the same shape as `POST …/edits` (plus `kind: 'treatment'`, `sections`),
  applied/undone with `edits/:editId/apply|undo`; only shots in changed sections are
  re-planned; before filming only (409 after). `GET|POST render/:jobId/director/messages
  { text }` → `{ reply, edit | null, notDone, messages }`; history keeps the newest 40.
- JET-573 (404 while `qaShowcase` is not offered): `GET render/:jobId/quality` →
  `{ success, jobId, catches: [{ what: 'clip'|'still', index, kind, reason, before, after, at }] }`,
  oldest first: each take QA caught and replaced, `before` the rejected take's URL, `after`
  the take that stands now, `reason` one plain sentence per kind (no scores, no cast tags).
  `[]` when nothing was reshot. Clips and anchors in `GET render/:jobId` may now carry
  `rejectedTakes: [{ url, kind, reason, at }]` (additive; `reason` there is the checker's own words).

- **One list per film (JET-623), all optional.** `GET …/call-sheet` adds `items: [{ itemId, kind:
  person|outfit|place|prop|crowd, name, words, pictures: [{ view, url }], from: user|us|library,
  approved, consent?, personId? }]`, and each row adds `itemIds`: what that shot uses. The first
  picture is the main one; `[]` = known in words only. `personId` is whose outfit it is; `consent`
  is there only on a person played from their own photo. Films made before this have a list too
  (no props or crowd). An `itemId` is the same on every read; a place's changes if its words do.
  Props and crowd are read off a shot's words, so rewriting the shot updates its `itemIds`.
  `references` on `POST /:id/render` and `/create-and-render` also take `role: prop` (at most 3)
  and `crowd` (at most 1).
- **More pictures per item (JET-648), no new fields.** Before the plan screen we draw the main people front, side and back
  (on their outfit item), later outfits from the front, props `front` and `side`, the crowd `group`, and places `wide`,
  `reverse`, `spot`, `detail`. `from: us`. Any can be missing; the first is still the main one. Planning takes 1 to 2 minutes longer.
- **A picture on one item (JET-624).** `PUT …/render/:jobId/items/:itemId/picture` `{ elementId }` -> 200, the render as
  `GET render/:jobId` plus `itemId`. Any element of theirs works: a photo they uploaded, or a made set once approved
  (see api-elements). Only while the film waits at its plan screen (`review`); 409 otherwise. Nothing is charged for
  the change itself; reading a photo and drawing those stills again go on the film's bill, as with any change here.
  Only the shots that use the item are drawn again. Read the call sheet again after it.
  - person: the new face plays the same part, locked, in the clothes of their picture unless they were given an outfit.
    A real face needs consent on its element, else 400.
  - outfit: worn all film, so that person's later changes of clothes go.
  - place: the place's words become the element's name and description, so its `itemId` changes: use the one returned.
  - prop, crowd: the name stays, because shots find it by name. Offer a picture of the same kind of thing.
  - The shots' own action lines are not rewritten. If a new face or place no longer fits a line, offer to rewrite that shot.
  - 400 not approved / no consent / not found, 403 `references_off`, 404 no such film or item, 409 changed a moment ago.
  - There is no way to take a picture off again yet; put another one on.

## The talk with the director (JET-687)

**Agreed shape. Built, not deployed. Replies are free for now: `price.reply` is 0, and can change without a release.** All paths are under
`/api/v1/music-videos/render/:jobId`, and 404 while co-directing is not offered to this person, as `/treatment`.
`director/messages` is the old chat: do not build on it. It now gives plain words
from this talk, and `edit` is always null: a wish said there waits in this talk's list. `edits`, `treatment` and `items` do not change.

Talking never changes the film. Agreed changes wait in a list, and one update puts the whole list in the plan.

### Routes

- `GET …/talk?draws=picture,shots` -> `{ messages, changes, update, price, canTalk }`. Everything a screen needs, after
  a reload too. All messages, oldest first. Lines from the older `director/messages` chat come first, as `words`.
  - `price: { reply, update }` in credits. `reply` is what the next reply costs; **0 = free, show no price**. Always read it from here.
    `update` is `{ real, charged, free }` as on an edit, or null when no change is waiting, while an update runs, or when
    the price cannot be had just now. Send `charged` as `credits`. It is the most the update can cost; it is often less.
  - `canTalk` is false once filming has started. The talk can still be read.
- `POST …/talk/messages` `{ key, text, tags?, draws?, credits? }` -> 200 `{ message, reply, changes, price }`.
  - `key`: a new random id per message (8 to 80 letters, digits, `-` or `_`). `text` at most 1000, `tags` at most 20.
  - The message is saved before the director is asked. **Sending the same `key` again is always safe**: it gives the
    same reply if there is one, 202 `{ status: 'writing' }` if it is still being written, and tries again if it failed.
    It never adds a second message and never charges twice. If your request times out, send it again or read `GET …/talk`.
  - `credits` = the price you showed. 409 `price_changed` (`details.credits`) if it went up. 402 `insufficient_credits`.
    Both keep the message with `state: 'failed'`; the same `key` sends it later. A failed reply is never charged.
  - A reply that could not be written is still 200: `message.state` is `failed` and `reply` holds one `problem` block.
  - A usual reply takes about 2 s. Wait at least 35 s before giving up, then send the same `key` again.
  - 409 `reply_in_progress` while another message is being answered, 409 `filming_started`, 400 for a tag that is not
    in this film.
- `POST …/talk/open` `{ part?: 'opening' | 'walk', draws? }` -> 200 `{ reply, changes, price }`, or 202 as above. Free. The director's opening, or the walk through
  the plan. Written once per version of the plan and kept, so asking again gives the same one.
- `POST …/talk/actions` `{ messageId, blockId, action, choiceId?, credits?, draws? }` -> 200 `{ message, said?, reply?, changes, price }`.
  A button on a block. `message` is the one pressed, with the block now `answered`. The server checks the button is
  really on that block and can still be used: 409 `already_answered` or `out_of_date` otherwise. 400 for a button that is not there.
  Pressing the same button twice gives the same answer, so no `key` is needed. A button with `credits` needs the `credits` shown.
  - A choice the director has to think about becomes a message of its own: `said` is that message (its `text` is the
    button's label) and `reply` the answer. 202 and 409 `reply_in_progress` as for a message. If it failed, or was refused for its price, send `said.key` and
    `said.text` to `talk/messages`, as for any failed message.
  - `messageId` is the director's message, the one that holds the block.
- `PATCH …/talk/changes/:changeId` `{ text }` -> 200 `{ changes, price }`. Free. `text` at most 300. Only while it is `waiting`, else 409 `out_of_date`.
  Only the words change: `kind`, `where`, `shotIds` and `itemIds` stay, and **the words win** when the plan is updated.
- `DELETE …/talk/changes/:changeId` -> 200 `{ changes, price }`. Free. The same rule; one that is already gone is 200.
- `POST …/talk/update` `{ key, credits }` -> 202 `{ update }`. Puts every waiting change in the plan, in the background: the story
  once, the shots once, the pictures once. Never charged above the `credits` sent. Same `key`, same update.
  400 when nothing is waiting, 402, 409 `price_changed` or `update_running`.
  - Follow it on `GET …/talk`: `update: { updateId, state: running|done|failed|undone, done, of, text, at }`, the newest one or null.
  - **No new status.** The render stays at `review` while the words are written, then goes `queued` and `previewing` while pictures are drawn
    again, as after any edit, and back to `review`. `canTalk` stays true. Changes and filming wait for all of it: edits are 409, and
    `accept` answers 200 and changes nothing.
  - Usual time: about 40 s to write a short film, 1 min 40 s for 23 shots, then the pictures.
  - A change that could not be done goes back to `waiting`, and `text` says why. When done, a `before_after` block is added to the talk.
  - `accept` does not wait for changes nobody put in: it films the plan as it stands. Ask the person first when some are `waiting`.
  - If it fails the plan is exactly as it was, nothing is charged, and the changes are `waiting` again.
  - **Undo:** `POST …/edits/:updateId/undo`, the route that exists. An update is one edit, so it is also in `undoableEdits`. It takes the whole
    update back, and its changes return to the list as `waiting`. What was paid is not returned.

### A message

`{ messageId, key?, from: 'person' | 'director', at, state: 'writing' | 'done' | 'failed', text, tags?, blocks? }`.
A person's message has `text` and `tags`; the director's has `blocks`, and its `text` is all their words joined.

**Tags** `{ kind, id, label }`. `label` is what stands in `text` after the `@`.

| kind | id |
|---|---|
| `shot` | `shotId` (never the index) |
| `person` `outfit` `place` `prop` `crowd` | `itemId` from `items` on the call sheet |
| `section` | the section's `index`, as text |
| `lyric` | the line's `id` from the song read; a line without one cannot be tagged |

### A noted change

`{ changeId, text, kind, where: 'whole_film' | 'these_shots', shotIds, itemIds, state: 'waiting' | 'updating' | 'done', replaced?: { text }, at }`.
`kind` is one of `story|shot|person|outfit|place|prop|crowd`; treat an unknown one as `story`. When a newer wish clashes with one
that is waiting, the newer takes its place in the list and `replaced` says what was there.
`these_shots` for a person, outfit or prop is not offered until it has been tested; until then the director says so.

### Blocks

Every block is `{ blockId, type, text, actions?, answered? }` plus its own fields. Blocks say what, never how it looks.

- **`text` always makes sense alone.** Show it for a type you do not know.
- **`actions`** are its buttons: `[{ action, label, choiceId?, credits?, url? }]`. No `credits` = free. `url` is a picture of the choice.
- **`answered`** `{ action, choiceId?, label, at }` takes the place of `actions` once one is pressed: show the answer, not the buttons.
- No `actions` and no `answered` = nothing to press. A `noted` block loses its button once its change has left the list.

| type | its own fields | buttons it can have |
|---|---|---|
| `words` | | |
| `question` | `ownWords`: true when a typed answer is welcome too | any |
| `picture` | `url`, `itemId?`, `shotId?` | `approve` `change` `try_another` |
| `pick_picture` | | `answer`, each with `url` |
| `shots` | `shots: [{ shotId, number, line, url }]` | |
| `before_after` | `updateId`, `rows: [{ shotId?, itemId?, before: { text, url }, after: { text, url } }]` | `undo` |
| `item` | `itemId`, `kind`, `name`, `words`, `url` | `approve` `change` |
| `suggestion` | `change`: as a noted change, without `changeId` and `state` | `add` |
| `noted` | `changeId`, `replaced?` | `remove` |
| `price` | `changes` (how many), `price: { real, charged, free }` | `update` |
| `progress` | `updateId`, `state`, `done`, `of` | |
| `idea` | `idea: { title, story, mood, look, songKind, directorId, decisions }` | `add` |
| `problem` | `retryKey?`: send that message again with this key | `try_another` `update` |

`url` is '' when there is no picture yet. `number` is the shot's place in the film now, from 1.

**What each button does.** This is the whole list; anything else is 400.

| action | what happens |
|---|---|
| `approve` | this person, place or thing is right |
| `change` | nothing on the server: put the item's or shot's tag in the message box. Do not send it |
| `try_another` | another picture, at the `credits` on the button |
| `add` | the suggestion goes on the changes list |
| `remove` | the change leaves the list |
| `answer` | the chosen `choiceId`. Free when the director already knew what follows, else the button has `credits` |
| `update` | show the price, then `POST …/talk/update`. Do not send it here |
| `undo` | `POST …/edits/:updateId/undo`. Do not send it here |

### Which blocks an app gets

- Send `draws`, the types you can draw, with every request (commas in the query, a list in the body).
- `words` and `question` are always sent and must be drawn. No `draws` = only those two.
- **One rule for the rest.** A type you did not list becomes `question` when it has buttons to press, with the same `blockId`, `text` and
  `actions`; otherwise it becomes `words`. So every step can be finished with the two basic blocks.
- A `picture` turned into a `question` keeps its picture as `url` on `approve`, so nobody approves what they cannot see.
- Blocks are stored in full. An app that learns a new type gets it in old messages too.
- New types and new fields may come at any time. A new **action** never comes to an app without being agreed here first.

The director picks blocks and names shots and items by id. The server fills in every picture, name and price, and drops an id
that is not in this film.

### Later, not in the first release

`where: 'these_shots'` for people, outfits and props; `idea` blocks; and after filming, a summary of the decisions.
The talk is private: it is never in a shared link.

## Notes

Request and response shapes are not documented yet. All paths mount under `/api`
(`src/index.ts`). Unless noted above, each requires a valid JWT (`requireAuth`) and a
valid HMAC-SHA256 request signature (`requireSignature`).
