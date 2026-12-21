---
id: D-152
title: Music uses Iris plans as Studio does: shared Plans → Access model rules, queue limits and price rules; music_limits only for renders a day, song length and freeze
date: 2026-12-21
status: active
superseded_by: 
repos: iris, music-jetkreate-backend, music-jetkreate-web
tickets: JET-585, JET-586, JET-587
---

## Context

D-151 put all music billing in Iris but gave music its own limits table. Music's video and still models (gemini-omni-1.2-flash, dreamina-seedance-2-5-260628, gemini-3.1-flash-image) already exist in Iris's model catalog and Plans → Access, which locks models and caps resolution and clip length per plan, enforced server side. The dev wants plans to work for music exactly as they do in Iris, with a few music borrowings.

## Options considered

Separate music_limits for everything (D-151): rejected, duplicates Access. Music-only model rows (music: subjects): rejected for now, needs a CHECK change and leaks keys to the Studio client. Shared Access rows + three lockable music-tier features + small music_limits: chosen.

## Decision

Music reads the person's Iris plan Access rows for the model ids it uses (lock, max resolution, max clip length) — the same rows Studio uses. Renders at once = billing_plan.max_concurrent_videos with account_limit per-person override. Price = existing price rules on provider/model with USD cost from music. Qualities demo/standard/hero = three new lockable features in the flag catalog (music-tier-demo/standard/hero), open on every plan by default. New table music_limits (plan or person row): max_per_day, max_song_seconds (null = whole song), locked (freeze), note; person overrides plan field by field. Music never refuses a render for a locked model: it falls back to the next allowed model for the step, ending at Omni, which music treats as always allowed; resolution and clip length clamp to the ceiling. Refusals to clients use only codes old builds handle (insufficient_credits, account_frozen, capacity, render_limit, concurrent_limit). Startup check: every music model id must exist in Iris's catalog, else alert and treat as open. Iris unreachable = existing busy response, never a lock. All else in D-151 stands (Iris owns credits/price/plans; music keeps USD cost catalog, free reshoots, hold buffer, abuse checks, safety switches; own PostHog project; switch the shared server only after the Apple build is approved).

## Reason

Plans behave the same for Studio and music, edited in the Access grid admins already use; only what Iris lacks is new.

## Consequences

A model rule applies to Studio and music together (same model, same cost); music-specific model rules would be a later change. Flag catalog gains three entries that show in Atlas Access under Features.
