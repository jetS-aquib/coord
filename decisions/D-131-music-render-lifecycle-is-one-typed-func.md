---
id: D-131
title: Music render lifecycle is one typed function in iris (render-phase)
date: 2026-12-09
status: active
superseded_by: 
repos: iris
tickets: JET-529
---

## Context

The music backend reports render status and stage as free strings. The iris music module re-derived their meaning in five places (stage rail, headline, verb, footer buttons, poll loop), each with its own status list. They disagreed: a paused render showed the rail back at Cast and said the director 'is reading your song'; a pressed Resume (resumeQueued, JET-249) stopped the poll so the screen froze; home cards printed raw words like 'anchoring'.

## Options considered

1) Leave the ternaries and patch each bug in place. 2) A full reducer/state-machine library (XState) for the whole screen. 3) One pure, tested function renderPhase(render) that answers every question the UI asks about a render (kind, rail step, headline, verb, polls, live, canPause/Resume/Stop), plus renderStatusLabel for home cards.

## Decision

Option 3: lib/music-studio/render-phase.ts. The screen reads phase.*; the poll stops on !phase.polls. resumeQueued is parsed (optional). No new dependency.

## Reason

Fixes the real bugs with the smallest diff and no new dependency; a table-driven test pins the mapping so people and agents change status handling in one file instead of hunting lists. A reducer for the whole screen would be a rewrite of a 1000-line component for no user-visible gain today.

## Consequences

New backend statuses/stages are handled in render-phase.ts only. Running-render headlines are unchanged. Not done yet (filed): the screen/data union (call-sheet with no sheet renders blank), the busy/confirm lock, the song-read and brief flags.
