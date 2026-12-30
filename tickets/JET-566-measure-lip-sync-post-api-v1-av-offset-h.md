---
id: JET-566
title: Measure lip sync: POST /api/v1/av-offset (how far a clip's mouth is from its vocal slice)
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: approved
created: 2026-12-18T02:50:14+05:30
updated: 2026-12-18T13:04:16+05:30
decisions: D-139, D-141
---

## Request

A new endpoint that takes a clip URL and the vocal slice it was meant to sing to, and returns how many milliseconds the mouth is early or late, how sure it is, and whether it drifts (speed).

## Understanding

New endpoint only; nothing existing changes. Input {clip_url, audio_url}. Output {offset_ms, confidence, speed_ratio, mouth_activity}. Method: mouth-opening curve per frame (MediaPipe face mesh, lip distance) cross-correlated with the vocal loudness curve; if the clip carries its own audio track, also cross-correlate that with the slice (sample-exact). Assumes MediaPipe is acceptable as a new dependency in the video service (a decision record if so). Assumes one face in frame; with several, the largest face. Reuses the idea in music-jetkreate-backend scripts/rnd/lipsync/align.py.

## Plan

1. app/services/av_offset.py: mouth curve (MediaPipe), vocal RMS envelope, cross-correlation over +-1 s, speed by fitting two halves.
2. POST /api/v1/av-offset route + schema; contract video-av-offset.md.
3. Unit test on a clip shifted by a known amount (+-200 ms) recovers the shift within 40 ms.
4. Backend side (separate, after): run it on the 23 clips of mv_1797536590266_bd6bo3 and post the table.

## Reason

Lip sync was paused on 2026-12-18 (JET-560): 18 of 23 shots passed the Gemini check but the words still missed. Gemini watches at a low frame rate and cannot see 100 ms. We need a number before more prompt or edit work.

## Related files

app/services/av_offset.py, app/routes (new route), app/schemas (new), .coord/contracts/video-av-offset.md

## Acceptance criteria

A clip shifted by a known 200 ms reports 200 +-40 ms with high confidence; the 23-clip table is posted on the request.

## Test steps

—

## Thread
2026-12-18T02:50:14+05:30 aquib N: created ticket, status: - -> open
2026-12-18T02:50:57+05:30 aquib N: linked decision D-139 (Lip sync is measured, not judged: av-offset gates sync, sung blocks are filmed as long takes, and the engine is a resolver step (Seedance now, Kling later))
2026-12-18T12:02:17+05:30 aquib N: status: open -> approved
2026-12-18T12:07:54+05:30 aquib N: Direction check, 2026-12-18, free, on the 20 lip-sync clips of mv_1797536590266_bd6bo3: (1) Seedance returns its OWN sung audio (32 kHz AAC), not a copy of our slice: waveform match 0.3-0.5, and its timing drifts inside one 8 s clip (clip 3: +33 to -141 ms; clip 15 jumps ~1 s; clip 10 steady +200 ms). (2) Mouth (MediaPipe lip gap) vs loudness is a weak signal on singing, r 0.1-0.4, so the planned mouth-tracker measurement would be noisy. (3) Where it does lock, the mouth sits within one frame of Seedance's own audio on 9/16 clips; against our vocal the lags scatter. Proposal: measure Seedance's audio against our slice (audio vs audio, per 1 s window), in the backend with ffmpeg, no new endpoint and no MediaPipe. Language and song independent; nothing tuned to one song. If the dev agrees, this request is not needed.
2026-12-18T12:54:05+05:30 aquib N: Built in backend instead (no video-service endpoint): src/pipeline/performance/syncCheckV1.ts compares Seedance's own audio with our slice, 4-band loudness via ffmpeg, 3 s windows each second, ±1.5 s. Usable = within 80 ms and match >= 0.55 (on bd6bo3: 61% of true windows, 3% of wrong-clip windows). Reports: scripts/rnd/lipsync/syncReport.ts <jobId> (free) and syncProbe.ts (paid). bd6bo3: 40/109 sung seconds usable (37%). Paid probe, 6 takes x 8 s on 3 more songs: Heroine (Bhojpuri) 0/12, Seedance sang the words out of order; Rhythm is a prancer (English dance, sparse vocal) 0/12, Seedance sang 'aaah' or nothing; Lutt Putt Gaya (Hindi ballad) take 0 steady +200 ms (match 0.9; one shift fixes it), take 1 +40 ms then jumps to +1060 ms. Transcripts (Whisper) agree with every verdict, so the check holds across songs; Seedance is the weak link.
2026-12-18T13:04:16+05:30 aquib N: linked decision D-141 (Lip sync parked until we have a dedicated lip-sync model; code and requests kept)
2026-12-18T13:04:17+05:30 aquib N: Parked 2026-12-18 by the dev: lip sync waits for access to a dedicated lip-sync model (Seedance in sync 0-37% across 4 songs, see JET-566). Code stays (lipSync is opt-in, off by default); revisit then.
2026-12-25T02:53:04+05:30 aquib N: 2026-12-25: still needed, for silent clips. Lip sync now films with sound off, so the check must use the picture only and never the clip's own audio track. Mouth-versus-loudness was weak on 2026-12-18, so please revise the plan to the lip-only score used in the December tests before building.
2026-12-30T16:42:21+05:30 aquib N: Needed by JET-568 (batch 8). The approved plan uses mouth opening against loudness and the clip's own sound. That was weak on 2026-12-18, and clips are now silent. Proposed change for the dev to agree: same endpoint and answer, picture only, no use of the clip's sound. First try the score on clips we already have, shifted by known amounts, and build only if it finds a 200 ms shift within 40 ms. If not, keep the AI check and a person watching.
2026-12-30T16:58:54+05:30 aquib N: The dev agreed on 2026-12-30: use the picture only. December's score is recovered: ~/Documents/jetkreate-rnd/lipsync-method-2026-12/scripts (mouth.py, dtw.py, mtrack.py, mscore.py), with clips and expected scores in lipsync-fullsong-2026-12. It learns mouth shapes from clips, then finds the lag that fits best. It replaces 'mouth opening against loudness' in the plan and never uses the clip's own sound. Weak spot: learned from one woman singing one Hindi song. Try it on other voices first, shifted by known amounts.
