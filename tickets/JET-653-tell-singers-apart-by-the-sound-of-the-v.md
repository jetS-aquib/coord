---
id: JET-653
title: Tell singers apart by the sound of the voice, as a second check on the AI listen
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: open
created: 2026-12-29T17:51:59+05:30
updated: 2026-12-29T17:51:59+05:30
decisions: 
---

## Request

Try a voice-fingerprint tool that says whether two sung lines sound like the same person, and use it to check the singer labels from JET-631.

## Understanding

PARKED by the dev on 2026-12-29: we rely on what JET-631 built and improve it later. Do not start until the dev picks it up. Today one Gemini listen to the vocal track labels each word; two listens can disagree. A local tool gives the same answer each time, but that does not make it right, so it is a second check and not a replacement. Word times are already known, so it only has to group lines by voice. Assumptions: it runs in the video service, where the audio tools live; it does not solve echoes sung under the lead, because the voice split (JET-630) is parked; a new dependency needs a decision record.

## Plan

1. Dev marks singers on the 20 checked songs (scripts/lyric_eval_check.py); today every word is marked as one singer, so nothing can be scored.
2. Trial outside the repos, no paid calls: Gemini alone, Sony singer-identity with grouping, pyannote Community-1, and Gemini plus Sony.
3. Stop for a go or no-go, with a decision record.
4. If go: tests first, then an optional endpoint that returns a voice group per line; contract updated.
5. The music backend marks a line unsure when the two disagree, so it gets no lips. That part is its own request.

## Reason

Two listens of the same 30 seconds gave the same singers at least 95% of the time on 16 of 20 songs, but only 51% on Lutt Putt, 79% on Looking 4 Love, 84% on Stay With Me and 90% on Timeless. A wrong singer means the wrong mouth moves.

## Related files

app/processors/lyrics/,app/schemas/song_read.py,requirements-demucs.txt

## Acceptance criteria

A written go or no-go, scored on the dev's own singer marks. If go: fewer wrong singers than Gemini alone, and normal song reads take the same time as before.

## Test steps

—

## Thread
2026-12-29T17:51:59+05:30 aquib N: created ticket, status: - -> open
2026-12-29T17:52:20+05:30 aquib N: PARKED by the dev on 2026-12-29: rely on JET-631 for now, improve later. No code written, nothing installed. Found so far: Sony singer-identity (MIT, trained on singing, gives fingerprints only); pyannote Community-1 (CC-BY-4.0, speech, free Hugging Face login needed); NVIDIA Sortformer v2 (CC-BY-4.0, up to 4 voices, mostly English speech). Published error on songs: 23% for the best singing-trained model on 91 duets (arXiv 2406.16315), 50 to 70% for pyannote 3.1 on groups of 4 to 9 (arXiv 2409.12549). To resume: singer marks first, then plan step 2.
