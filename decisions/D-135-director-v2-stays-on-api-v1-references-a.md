---
id: D-135
title: Director v2 stays on /api/v1: references are Elements, co-directing lives inside the review state
date: 2026-12-15
status: active
superseded_by: 
repos: music-jetkreate-backend, iris
tickets: JET-542, JET-543, JET-544
---

## Context

Director v2 adds reference uploads and story co-direction; the dev requires old APIs to keep working and the DB to stay consistent.

## Options considered

a) /api/v2 with new resources and plan states; b) additive fields + new endpoints on v1

## Decision

b. References reuse Element with optional role/consent/source; projects get optional references[]; treatment edit and director messages are new endpoints inside the existing review state. No status enum grows. If a new state is ever needed it goes to /api/v2 and v1 keeps reporting review.

## Reason

Element CRUD already exists and old Elements stay valid; JET-539 showed an unknown render state breaks clients.

## Consequences

Absent references = byte-identical request to today. Contract changes are additions only.
