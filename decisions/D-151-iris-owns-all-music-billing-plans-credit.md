---
id: D-151
title: Iris owns all music billing: plans, credits, price and per-plan/per-person music limits; music keeps cost measurement and safety switches
date: 2026-12-21
status: superseded
superseded_by: D-152
repos: iris, music-jetkreate-backend, music-jetkreate-web, music-jetkreate-mobile
tickets: JET-585, JET-586, JET-587
---

## Context

D-150 kept music plans for limits. A Pro buyer in Iris would still be on music Free, and plans in two places drift. The dev wants one billing owner (Iris) with markup in Atlas, all tiers on every plan, configurable lengths (songs are 3+ min, 90 s cap too low), Iris free credits as they are. The shared staging server is what the Apple review build uses, so it must keep making at least one video.

## Options considered

D-150 (music keeps plans for limits): rejected, plans drift from Iris purchases. Mapping table in music keyed by Iris plan: rejected, still two places to edit. Reusing Iris plan_access/queue limits for music: rejected, needs music in Studio's model catalog (changes Studio lists, breaks additive rule). New Iris table music_limits (plan rows + person rows): chosen.

## Decision

Iris owns plans, credits, price and music limits. Price: music sends real provider cost in USD; Iris converts with its price rules (list markup x plan x person); hero premium = price rule on model music-video:hero; music drops credit prices, creditsPerUsd and tierMultiplier. Limits: Iris table music_limits, one row per plan or per person (person overrides plan field by field): allowed_tiers (default demo, standard, hero on every plan), max_duration (null = whole song), max_per_day, max_concurrent, locked (freeze). Team/VIP/testers = person rows set in Atlas; PostHog trusted list no longer grants privileges. Atlas: Music limits panel on plan and person pages, audited. Music keeps provider USD cost catalog, which steps are billable (free reshoots), hold buffer, abuse checks, per-day window timezone and safety switches (daily spend cap, signups, kill switches). Music gets its own PostHog project for analytics/experiments/kill switches; it sets person property plan from Iris. Free credits = Iris default plan starter credits as today. Iris tables added: music_link, music_limits. Iris changes strictly additive. Shared server not switched while an Apple review build depends on it; tested locally first.

## Reason

One owner and one admin panel for everything a customer pays for; purchases change music limits immediately; nothing to sync.

## Consequences

Iris is a hard dependency for renders. Iris free 5,000 credits roughly covers one 3-min standard render at markup 1 (local renders held 1,600-5,100); a list markup on music would make it insufficient. PostHog flags targeting plan_id=trusted must be retargeted to Iris plan keys. Music admin loses plans, plan picker, freeze and credit pricing; keeps provider cost catalog, cost reports and production tools.
