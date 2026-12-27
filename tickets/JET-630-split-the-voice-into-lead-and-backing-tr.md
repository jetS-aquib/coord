---
id: JET-630
title: Split the voice into lead and backing, tried and measured first
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: approved
created: 2026-12-28T00:47:23+05:30
updated: 2026-12-28T01:45:57+05:30
decisions: D-161
---

## Request

Give the lead singer and the backing voices as separate tracks, so an echo under a line can be heard, timed and silenced on its own.

## Understanding

Demucs gives one track with every voice in it (vocals_url, JET-561). JET-604 can silence stretches of time, but not an echo that sits under the lead's own words. A lead/backing model may separate those. This starts as a trial: if it does not help on real songs we stop, write that down, and lip sync uses time-silencing only. Assumptions: any model used must have a licence that allows commercial use and run on the 4-CPU server; it is a new dependency, so it needs a decision record. It will not separate two lead singers in a duet; telling them apart is done by listening, in the music backend. Batch 10 (song versions) can reuse the split.

## Plan

1. Shortlist 2-3 lead/backing models: licence, size, CPU time.
2. Run them on 5 of the JET-270 songs with duets and heavy echo; the dev listens to short samples.
3. Stop here with a go or no-go and a decision record.
4. If go: tests first, then keep lead and backing tracks beside the vocal stem, made only when asked for, so normal reads stay as fast.
5. Return them as optional links; contract updated.

## Reason

Backing voices must never move the lead's lips, and some echoes deserve lips of their own.

## Related files

app/processors/lyrics/separator.py,app/services/vocal_stem.py,app/schemas/song_read.py

## Acceptance criteria

A written go or no-go from real songs. If go, lead and backing links for a song, and song reads that do not ask for them take the same time as before.

## Test steps

—

## Thread
2026-12-28T00:47:23+05:30 aquib N: created ticket, status: - -> open
2026-12-28T00:51:47+05:30 aquib N: status: open -> approved
2026-12-28T01:21:32+05:30 aquib N: Trial run on 5 songs, 30 s each: UVR_MDXNET_KARA_2 (51 MB, 3.6-7.8 s per 30 s, 4.2 GB peak) and 5_HP-Karaoke-UVR (129 MB, 3.2-5.3 s, 1.3 GB), on a Mac, not the 4-CPU server. Dropped on licence: aufr33/viperx RoFormer (none stated), becruily (non-commercial). Licence of the two tried is unclear: UVR's README asks app developers to honour MIT with credit, and also says MIT covers the code, not the models. Waiting for the dev to listen: eval/lyrics/.cache/voice-split/index.html. No service code written.
2026-12-28T01:45:57+05:30 aquib N: linked decision D-161 (Voice split into lead and backing is parked after a first trial, with no service code)
2026-12-28T01:45:57+05:30 aquib N: PARKED by the dev, neither go nor no-go. State when it stopped.
Input: 30 s of the Demucs vocal stem (.cache/<song>/vocals.wav) from Sent Gamkauwa, Heroine, Sajan Sajan remix, Lutt Putt Gaya, Timeless.
K = UVR_MDXNET_KARA_2.onnx: 51 MB, 3.6-7.8 s per 30 s, 4.2 GB peak. H = 5_HP-Karaoke-UVR.pth: 129 MB, 3.2-5.3 s, 1.3 GB peak. On a Mac, not the 4-CPU server; whole songs not tried.
In both, the tool's 'Vocals' file is the lead and 'Instrumental' is the backing.
Dropped on licence: aufr33/viperx Mel-RoFormer (none stated), becruily (non-commercial, per a third-party audit). K and H are unclear: UVR's README asks app developers to honour MIT with credit but says MIT covers the code, not the models.
Kept on aquib N's Mac, git-ignored: video-processing-backend/eval/lyrics/.cache/voice-split/ has index.html (listening page), 25 MP3s, split.py and requirements.txt (audio-separator 0.49.2, which downloads the models by itself).
To resume: 1. listen on the page and pick K, H or neither; 2. ask UVR about commercial use of that model; 3. time a whole song on the server; 4. on a go, plan steps 4-5 of this ticket, tests first.
Decision: D-161.
