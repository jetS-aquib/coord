---
id: D-130
title: Music module inside iris follows the iris design language
date: 2026-12-09
status: active
superseded_by: 
repos: iris
tickets: 
---

## Context

The music-video flow was cloned into iris (/music-video) with its own look: a magenta accent filling buttons, play and progress, warm greys, its own type sizes, radii and easings. Inside iris it read as a separate product, and the walkthrough found layout bugs: topbar actions pushed off-screen by the director chip, raw filenames as titles, an overflowing director note, overlapping waveform labels, and identical director blurbs.

## Options considered

1) Keep the music module's own magenta brand. 2) Restyle it onto iris tokens (ink primary, violet --signal as the only accent, iris type scale, radii, shadows and easings), scoped to the module's own CSS. 3) Rebuild it on iris's shared ui components (Button, Segmented, Badge, Switch).

## Decision

Option 2. Remap the module's --ms-* variables to iris tokens in music-studio.css and fix the walkthrough bugs in music-studio.tsx. Primary buttons are ink, selection and progress use --signal as thin strokes and soft tints, and timecodes and counters are mono with tabular digits. Director choice and quality checks stay visible: a top-bar director chip, all directors on desktop, and quality checks on Ready and live during a render. No edits to globals.css or shared components.

## Reason

Iris's rule is that generated media is the only saturated thing on screen; a second brand colour inside one app makes the module feel bolted on. Remapping variables restyles the whole module with one small, reversible diff, while option 3 would rewrite about 1000 lines of a working flow and risk regressions in a large app.

## Consequences

The music module no longer carries the magenta jetKreate Music brand inside iris; the standalone music frontend is unchanged. The module still has its own button, segment and switch CSS, kept in step with iris by tokens rather than shared components; move to iris ui components later if the module is reworked. The topbar stays, though iris pages have none, because the five-step stepper needs a home.
