---
id: D-137
title: Camera and light are chosen per shot from its action and place, within the director's own vocabulary
date: 2026-12-15
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-540
---

## Context

Review of mvr_1797328277043: people as tall as doors, lit flat from the front (pasted look), a push-in on a man walking at the lens, 'in front of the stage' in a market lane, smooth floaty motion. Directors' moves were rotated before the action existed and stills never said where the camera stood or how the place lit the people.

## Options considered

—

## Decision

cinematographyV1.ts adds, as pure keyword rules (Mascelli, Katz, Blain Brown, in our words): camera height/distance per shot size; a light plan per still (key from the place and hour, side/back, stated contrast, practicals and rim, people lit by the place's own sources; soft only when the director's own camera words say soft); a physicality line per clip (weight, imperfect timing, dust/wet/wind/crowd by place; short on both-pinned clips for the pin budget); and the director's move kept unless it contradicts the shot (wide on a close, a place the shot is not in, locked/push-in on travel). No LLM step, no flag (D-134), no API or schema change.

## Reason

—

## Consequences

Every director keeps lens, stock and move list; only contradictions are replaced. Add an LLM light planner only if keyword tables miss real places.
