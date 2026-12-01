---
id: D-114
title: The live config version is held in Mongo; PostHog only mirrors it and switches/rolls out models
date: 2026-12-01
status: active
superseded_by: 
repos: music-jetkreate-backend, music-jetkreate-mobile
tickets: JET-482, JET-486
---

## Context

—

## Options considered

—

## Decision

ConfigPointerV1 in Mongo is authoritative for every bundle; PostHog ui-config is a mirror. Per-model switches model-<id> fail open for active and closed for preview. Extends D-089/D-098.

## Reason

posthog-node returns undefined on cold start and wipes all local flags on 402 quota; today PostHog down serves the newest, possibly untested, bundle.

## Consequences

—
