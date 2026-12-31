---
id: JET-678
title: Stitch fails when the camera moves up or down: slide and wipe up/down are picked, then refused
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: review
created: 2026-12-31T13:54:05+05:30
updated: 2026-12-31T13:58:19+05:30
decisions: 
---

## Request

Accept wipeup, wipedown, slideup and slidedown in VideoFilterBuilder.APPROVED_TRANSITIONS.

## Understanding

The transition selector can choose 11 transitions. The filter builder accepts a separate list of 9 that lacks these four, and raises on them. Checked: the builder refuses exactly those four, and this machine's ffmpeg runs all four in xfade. The two lists have differed since the first commit; it shows only when a shot moves strongly up or down. Assumption: up/down slides are wanted, because the selector and transition_rules.py both list them.

## Plan

1. Build the approved list from TRANSITIONS in transition_library.py, keeping circleopen and circleclose, so the lists cannot drift apart. 2. Add one test that every transition the selector can pick passes the builder and runs in ffmpeg. 3. Run the existing tests. 4. Restart the service; in Iris press 'Try the cut again' on the failed film.

## Reason

Film mvr_1798703787191_f876b4bf (31 Dec 2026, 2 shots) failed at its final cut with 'ValueError: Unsupported transition in saved plan: slideup' (stitch job 1a0df6aed60f4517afb964b1e585e12e). Every shot was filmed and charged. Trying again picks the same transition and fails again. It hits films short enough for the single-call stitch, and any longer film that falls back to it.

## Related files

app/processors/ffmpeg/builders/video_filter_builder.py, app/processors/transitions/selector/transition_library.py, tests/test_xfade_chain.py

## Acceptance criteria

Every transition the selector can pick is accepted and rendered. The failed film finishes with 'Try the cut again', with no new filming.

## Test steps

1. Make sure the local video service is running (it has already reloaded with the change).
2. In Iris, open film mvr_1798703787191_f876b4bf and press "Try the cut again".
3. The film finishes. No shot is filmed again and nothing new is charged for filming.
4. Play it: the first shot slides up into the second.
5. Optional: `.venv/bin/python -m pytest -q tests/test_xfade_chain.py` gives 24 passed.

## Thread
2026-12-31T13:54:05+05:30 aquib N: created ticket, status: - -> open
2026-12-31T13:54:24+05:30 aquib N: status: open -> approved
2026-12-31T13:57:05+05:30 aquib N: Built, not committed. The filter builder now reads its allowed list from TRANSITIONS, plus circleopen and circleclose. New test renders all 11 transitions through ffmpeg: up/down failed with the film's exact error before, all pass now. 940 tests pass. The failed film itself has not been cut again yet.
2026-12-31T13:58:19+05:30 aquib N: status: approved -> in_progress
2026-12-31T13:58:19+05:30 aquib N: status: in_progress -> review — Committed as e4080e1 on feat/batch-6-lyrics, not pushed. The failed film has not been cut again yet; that is step 2 of the Test steps.
