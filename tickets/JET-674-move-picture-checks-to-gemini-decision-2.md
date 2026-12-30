---
id: JET-674
title: Move picture checks to gemini-decision-2
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-31T02:20:54+05:30
updated: 2026-12-31T02:21:11+05:30
decisions: 
---

## Request

Use the newest Gemini Decisions model for stills, clips and uploaded photos.

## Understanding

gemini-decision-2 came out on 15 December 2026: same price (0.10 dollars per million in), same request. Its scores run 0 to 1 and differ from version 1, so cut-offs need a recheck. On our 37 marked QA cases version 1 had 9 of 139 answers wrong, version 2 had 4. Google Cloud still marks it Preview. Version 1 has no shutdown date and stays in the catalog as the way back.

## Plan

1. Add it to the catalog seed with its price and make it the default for the three steps. 2. Recheck the 0.5 and 0.6 limits on the marked cases and uploaded photos. 3. New local catalog version; staging needs its own yes.

## Reason

Fewer wrong checks at the same price.

## Related files

src/services/models/catalogSeedV1.ts, src/utils/tokenLogger.ts

## Acceptance criteria

New films log gemini-decision-2 for the three checks, and version 1 can be switched back from the catalog.

## Test steps

—

## Thread
2026-12-31T02:20:54+05:30 aquib N: created ticket, status: - -> open
2026-12-31T02:21:11+05:30 aquib N: status: open -> approved
