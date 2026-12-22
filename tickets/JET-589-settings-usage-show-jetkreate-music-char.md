---
id: JET-589
title: Settings > Usage: show jetKreate Music charges under their own workspace, with readable names and the right kind
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: review
created: 2026-12-22T01:05:32+05:30
updated: 2026-12-22T11:45:06+05:30
decisions: 
---

## Request

On Settings > Usage, music charges appear under the workspace 'Other', the History 'What' column shows the raw tier ('demo', 'standard') or 'Unattributed', and song reads, lyrics and checks are counted as Video clips. Show them as jetKreate Music: their own workspace line, a readable name per row (e.g. 'Music video · Standard', 'Song read'), and the right kind (a song read is not a video clip).

## Understanding

1. Workspace 'Other': app/settings/usage/page.tsx openSurfaces() is ALWAYS_OPEN + FLAGGED_WORKSPACES. Music rows are written with surface 'music' (lib/music-wallet/service.ts settleMusic), and 'music' is in neither list, so they fold into 'Other'. The music workspaces are modes 'music-video'/'music-studio', which isWorkspaceEnabled() ties to 'tools'.
2. 'demo'/'standard' and 'Unattributed': settleMusic sets feature = input.tier. Renders send a tier, so featureLabel() prints it raw. Per-call charges (charge op, key mvideo:call:<logId>) send no tier, so feature is null and prints 'Unattributed'. The music backend already sends meta.fn, meta.feature and meta.category on every charge; category is one of song, lyrics, planning, checks, stills, clips, image, captions, stitch, video, other.
3. Wrong kind: settleMusic always writes kind 'video', so a song read (an LLM/audio call) counts toward Videos and the video model list as a clip.
4. Assumption: surface 'music' is used only by the music wallet today (grep found no other writer), so changing how music rows are written or shown changes nothing for any other Iris consumer. Iris's own ElevenLabs music is not affected.
5. Assumption: rows already written keep their stored values; the page fixes their display (surface music shown, tier mapped to a label), new rows get better fields.
6. Assumption: the workspace name is 'jetKreate Music' (SURFACE_LABEL.music is 'Music' today). Say if you prefer 'Music'.
7. No change needed in the music backend; the contract api-music-wallet.md (owner iris) gets a note on how charge rows are recorded.

## Plan

1. usage page: treat surface 'music' as open when isWorkspaceEnabled(flags, 'music-video') (or 'music-studio') is on, so it gets its own line with its features instead of 'Other'; same for the Workspace filter.
2. labels: SURFACE_LABEL.music = 'jetKreate Music'; FEATURE_LABEL gets music-video ('Music video'), song ('Song read'), lyrics, planning ('Planning'), checks ('Quality checks'), stills, captions, stitch; a row on surface music with feature demo/standard/hero shows 'Music video · <Tier>'.
3. service.ts settleMusic (music rows only): renders keep kind 'video', feature 'music-video', tier in meta (already there); charges without a tier take feature = meta.category and kind by category (song/lyrics/planning/checks/captions -> 'text' or the kind the page counts as Agent & writing / Audio; stills/image -> 'image'; clips/video/stitch -> 'video').
4. quantityUnit for a charge: 'call' instead of 'render', so the By model list doesn't say 'clips' for a song read.
5. Tests: a music render row and a music song-read row each land under the jetKreate Music workspace with the right label and kind; a Studio/Kreate row is unchanged.
6. Contract note in api-music-wallet.md.

## Reason

After JET-585/587 every music render and AI call is charged on the Iris wallet, so this page is where a person checks what music cost them. Today (local, 2026-12-22) it shows 450 of 462 credits as 'Other', four 'Unattributed' video rows (song reads on gemini-3.5-flash) and Videos = 6 'clips' for 2 renders. Release on Iris web is planned now.

## Related files

apps/iris/app/settings/usage/page.tsx, apps/iris/lib/atlas/labels.ts, apps/iris/lib/music-wallet/service.ts, apps/iris/lib/account/labels.ts (if kinds are mapped there), .coord/contracts/api-music-wallet.md

## Acceptance criteria

With one music render and one song read in the period: By workspace shows a 'jetKreate Music' line (not 'Other') with its features; History shows 'Music video · Demo' (or Standard/Hero) and 'Song read', no 'Unattributed'; Videos counts only renders; Kreate/Studio rows look exactly as before.

## Test steps

Iris commit 6d69335e. Run locally against a Neon branch, with the music workspaces on for you.

1. Open /settings/usage. Under By workspace, a "jetKreate Music" line replaces "Other", with "Music video · Demo / Standard / Hero" under it.
2. Make one music video. In History, the render reads "Music video · <Tier>" with kind Video. The song read reads "Song read" with kind Agent & writing. Stills calls read "Stills" with kind Images.
3. The Videos figure goes up by the render only. Under By model, the render model shows "N renders".
4. Kreate and Studio rows read exactly as before.
5. `pnpm --filter iris test:billing` passes, including the JET-589 check.

## Thread
2026-12-22T01:05:32+05:30 aquib N: created ticket, status: - -> open
2026-12-22T01:06:35+05:30 aquib N: status: open -> approved
2026-12-22T01:09:35+05:30 aquib N: Built in iris (uncommitted). Deviations: (1) A render's feature stays its tier (demo/standard/hero), not 'music-video'. The labels map it to 'Music video · <Tier>', so rows written before this read right with no backfill. (2) Kind is also a price dim: a price rule scoped to a kind now applies to music calls by their real kind (song read = llm). Rules on provider jetkreate-music or a model are unaffected. (3) The 4 old song-read rows keep feature null and kind video, so they still read 'Unattributed' and count as Video. They exist only on local and test data, since the wallet isn't deployed. (4) 'Videos' counts kind video, so stitch and clips calls count too; renders say 'renders' in By model. (5) Usage only; Atlas also shows 'jetKreate Music' since SURFACE_LABEL is shared.
2026-12-22T11:45:06+05:30 aquib N: status: approved -> in_progress
2026-12-22T11:45:06+05:30 aquib N: status: in_progress -> review — Committed in iris 6d69335e. Verified on the local Usage page and the stored rows (render = video/render, song = llm/call, stills = image/call).
