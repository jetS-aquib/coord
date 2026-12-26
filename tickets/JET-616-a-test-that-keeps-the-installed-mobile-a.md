---
id: JET-616
title: A test that keeps the installed mobile app working: replay the App Review build's requests against every backend change
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-26T15:33:24+05:30
updated: 2026-12-26T15:59:28+05:30
decisions: 
---

## Request

Record what the build in review sends and reads, and fail our tests if a backend change breaks it.

## Understanding

Web and mobile share one server and web releases cannot wait for Apple. Existing tests cover pieces (refusal codes, unpaged list, start errors, upload signatures) but none pins whole answers. The iOS archives show builds 18 and 19 are the same code, commit 8225b75; which build Apple has must be confirmed in App Store Connect. Test only: no behaviour change, no paid calls. The api-models and music-videos contracts also still say seven directors where the code has eleven; correct that text here.

## Plan

1. One fixture of request bodies and the fields, types, states and error codes read at 8225b75.
2. One test: requests still parse, answers still hold those fields, and every state and error code is one the old app knows.
3. Cover create-and-render, estimate, render status, call sheet, detail, list, billing and upload links.
4. Add a fixture per released build; drop one only when nobody uses that build.
5. Correct the director count in the contract.

## Reason

The backend must deploy for web while the app is still in review (dev, 2026-12-26).

## Related files

src/modules/musicVideo/mobileBuild19.contract.test.ts, src/modules/billing, .coord/contracts/api-music-videos.md

## Acceptance criteria

Runs in npm test. Renaming or removing any field the app reads, or adding a render state it does not know, fails with the field's name.

## Test steps

1. In music-jetkreate-backend, branch feat/batch-1-safety-net (a8d095f), run `npx vitest run src/modules/musicVideo/mobileBuild19.contract.test.ts`: 60 passed.
2. In src/pipeline/run/renderOrchestratorV1.ts, summarizePlanV1, rename `clipsDone:` and run again: it fails and names clipsDone. Undo the rename.
3. In .coord/contracts/api-music-videos.md, "### Directors" says eleven.

## Thread
2026-12-26T15:33:24+05:30 aquib N: created ticket, status: - -> open
2026-12-26T15:48:07+05:30 aquib N: status: open -> approved
2026-12-26T15:59:28+05:30 aquib N: status: approved -> in_progress
2026-12-26T15:59:28+05:30 aquib N: status: in_progress -> review
