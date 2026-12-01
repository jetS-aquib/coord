---
id: D-112
title: Models are published data checked against steps and adapters in code; no gateway service
date: 2026-12-01
status: active
superseded_by: 
repos: music-jetkreate-backend, music-jetkreate-web, music-jetkreate-mobile
tickets: JET-478, JET-483, JET-484
---

## Context

Model facts live in six code places; adding a model needs a deploy; 24 call sites ignore any choice.

## Options considered

LiteLLM/Portkey gateway sidecar; Vercel AI SDK everywhere; catalog-as-data in the monolith.

## Decision

Model rows (capabilities, limits, price, status) and step/tier policy are a versioned 'models' config bundle published by admins. Step requirements and provider adapters stay code. Resolver checks one against the other; publish refuses incompatible catalogs. Google adapter stays on @google/genai; non-Google LLM adapters will use the Vercel AI SDK when a second provider is approved. Video/image adapters are ours.

## Reason

1-2 instances, Google-only now; no gateway models Omni start+end frame pinning; reuses existing bundle publish, audit and admin UI.

## Consequences

A model on an existing adapter is an admin publish; a new provider is still a deploy.
