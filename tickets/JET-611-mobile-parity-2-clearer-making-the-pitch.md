---
id: JET-611
title: Mobile parity 2: clearer making: the pitch follows your picks, failed stills say so, time left, and errors you can act on
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: review
created: 2026-12-26T15:33:13+05:30
updated: 2026-12-26T19:30:50+05:30
decisions: 
---

## Request

Bring over the web studio's clearer messages between Direction and the finished film.

## Understanding

All fields exist on the server. Missing on mobile: brief.picks (the director's pitch can disagree with what the person picked), the stills-failed warning and 'Film anyway', motif, percent and time left, and what each quality checks. Film now starts paid filming without asking; web confirms. Seen in the emulator: a project that did not start says 'seedance-2-5 cannot film a real person's face photo yet. Pick another video model, or remove the face photo', but the only actions are Try again (which would fail the same way) and Delete. That project came from web, and mobile can do neither thing it suggests. Mobile also never asks if the person may use the song; web does. Assumption: show time left as an estimate, as web does (lib/music-studio/time-left.ts). Rules: the backend stays additive, the build in App Review needs none of this, and no backend change is required. Works against today's server. JS only, so it can go out over the air to builds with the same fingerprint. Code: simple, small files, short comments.

## Plan

1. fetchBrief sends picks; ask again when they change.
2. Call sheet: say how many stills failed; the button becomes Film anyway.
3. Working: percent and about how long is left.
4. Ready: one line per quality on what is checked; Film now asks first, with the price.
5. Did not start: offer the action that fixes it. Where mobile cannot, say to change it in the web studio. Use the model's label, not its id.
6. Pick a track: the same permission question as web, before upload.
7. Same words as web for the shared buttons.

## Reason

Web and mobile should offer the same things (dev, 2026-12-26). Found by comparing the code of both apps and walking the app in the emulator.

## Related files

src/lib/generation.ts, src/app/(create)/brief.tsx, src/app/(create)/ready.tsx, src/app/(create)/plan.tsx, src/app/(create)/audio.tsx, src/app/(create)/working/[id].tsx, src/features/create/shot-card.tsx

## Acceptance criteria

Changing a pick changes the pitch. A failed still is stated in words. Film now cannot spend on one tap. Every error screen offers an action that can work.

## Test steps

Steps 1 to 4 use a few AI text credits. Nothing below films anything unless you choose Start filming, Film or Resume.

1. New > Choose a track. "Is this song yours to use?" comes before the file picker.
2. Direction, with a director: change the mood. The note says it is being rewritten, then a new note fits the pick.
3. Ready: switch quality. The line under the list says what is checked.
4. Ready > Film now. It asks first, with the price. "Not yet" starts nothing.
5. Open a call sheet where a still failed. It says how many could not be drawn, those cards say "Could not draw", and the button reads "Film anyway". The motif shows under the logline (needs a server that sends it).
6. Open a film that is filming. It shows "N% done", and after two shots land and a minute passes, about how long is left.
7. Open the project that did not start because of the face photo. It says "Seedance 2.5", not an id. With AI models on for your account it offers "Choose another video model"; otherwise it says to change it in the web studio.
8. Clash: open one film on two devices, finish or stop it on one, then tap Pause on the other. A yellow line says it changed, and the screen shows where it is now.

## Thread
2026-12-26T15:33:13+05:30 aquib N: created ticket, status: - -> open
2026-12-26T18:22:16+05:30 aquib N: status: open -> approved
2026-12-26T19:30:50+05:30 aquib N: status: approved -> in_progress
2026-12-26T19:30:50+05:30 aquib N: status: in_progress -> review
