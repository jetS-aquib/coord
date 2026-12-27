---
id: D-159
title: The reference picture maker lives in the music backend
date: 2026-12-27
status: active
superseded_by: 
repos: music-jetkreate-backend, iris, music-jetkreate-mobile
tickets: JET-624
---

## Context

Web and mobile both need to turn a rough photo, or only words, into clean pictures of a person, outfit, place, prop or crowd. Mobile talks to the music backend and has no Kreate tools.

## Options considered

In Iris, reusing its Kreate tools (web only) / in the music backend, reusing the library place maker (web and mobile)

## Decision

The maker lives in the music backend. A real face is never redrawn: the person's own photo stays the face picture. Each view is its own picture, never a grid. It is always optional.

## Reason

One maker serves both apps. A grid sheet used as a face failed 5 of 7 stills (JET-548), and a drawn copy of a real face is a different person.

## Consequences

Iris and mobile build screens on our routes (JET-626, JET-627). Pictures made in Iris come in through JET-625. The pictures are charged through the Iris wallet, with the price shown first.
