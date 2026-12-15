---
id: D-133
title: Reported render phase never trails the shots; fixed server-side only
date: 2026-12-15
status: active
superseded_by: 
repos: music-jetkreate-backend, iris, music-jetkreate-mobile
tickets: JET-539
---

## Context

Stills and shots run together (JET-296). setPhase('anchoring') and setPhase('rendering') can both be in flight, and moveStatusV1 is last-write-wins, so a render that is filming can stay 'anchoring' / 'drawing_frames'. The trigger could not be confirmed: the staging DB and logs are not reachable. Installed mobile builds cannot get a client fix.

## Options considered

client-side inference from clips[] / server write guard only / server write guard + read-time correction

## Decision

Both, server side. (1) A late 'anchoring' write is refused when the stored status is rendering/verifying/stitching, and that skip returns true, so the stills keep drawing. (2) At read time, 'anchoring' with any clip generating/regenerating/done/refused reports status 'rendering' and stage 'filming' (summarizePlanV1, so poll + SSE + admin; list renderStatus + progress). 'previewing' is never rewritten. Gates and stored data keep the raw status.

## Reason

Works without confirming the trigger, reaches installed builds, and uses only values every client already handles. Pause/stop/resume treat anchoring and rendering identically on every client and on the server. (2) also corrects renders already stuck in that state.

## Consequences

Wire status can differ from the stored status for 'anchoring' only. Server code must keep gating on the stored one. setStageV1 is still unguarded (not needed for this).
