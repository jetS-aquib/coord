---
id: D-176
title: Echoes never move lips in the first lip-sync release
date: 2026-12-30
status: active
superseded_by: 
repos: music-jetkreate-backend, iris, music-jetkreate-mobile
tickets: JET-568, JET-631, JET-667, JET-668, JET-669
---

## Context

JET-631 finds echoes and both apps already have a tick box for each one, but the box changes nothing.

## Options considered

1) Off for everyone now, a choice later. 2) On when a person ticks it. 3) Decide by rule.

## Decision

Option 1. echoLipsV1 keeps answering no, and the apps hide the tick box.

## Reason

The dev's choice on 2026-12-30: go live first, then offer the option.

## Consequences

After lip sync is live: echoLipsV1 follows the person's tick when we know whose voice it is, and the server sends echoChoice: true so the box appears without an app release.
