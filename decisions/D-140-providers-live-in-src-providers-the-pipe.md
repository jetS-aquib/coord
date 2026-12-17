---
id: D-140
title: Providers live in src/providers; the pipeline asks clip capabilities, never provider names
date: 2026-12-18
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: 
---

## Context

The clip runner held the Omni and Seedance adapters, and nine pipeline branches tested adapter === 'byteplus'.

## Options considered

Leave the branches; a full provider interface for clips and images; a capabilities object on each clip adapter.

## Decision

src/providers holds every provider client and adapter; each clip adapter declares ClipCapsV1 (ownFaceAsAsset, referenceAudio, castAsReferenceImages, promptDialect); the pipeline calls clipCapsV1(adapter). Images keep their two direct calls until a third image provider exists.

## Reason

A new provider becomes one file and one registry line; the smallest seam that removes every provider-name branch.

## Consequences

Unknown or absent adapters behave as Omni, as before. Commit 46bf05d.
