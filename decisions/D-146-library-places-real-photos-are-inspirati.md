---
id: D-146
title: Library places: real photos are inspiration, renders use approved four-view sheets; credits kept on every sheet
date: 2026-12-20
status: active
superseded_by: 
repos: music-jetkreate-backend, music-jetkreate-web
tickets: JET-582
---

## Context

JET-571 used matched real photos as plates. The 320 team photos (77 places) are tourist snapshots: signs, crowds, odd angles. 242 are CC BY-SA.

## Options considered

—

## Decision

Photos are stored as source library-photo and never reach a render. Each place is drawn into a sheet of four separate single frames (wide, reverse, spot, detail; never one grid image, JET-352), gated like location plates, and only a sheet a person approved (status live) is matched. A sheet records the licences and authors of its photos and links them. A finished sheet can be uploaded directly. Drawing runs in-process (202 + poll, D-074).

## Reason

—

## Consequences

Safer and more consistent places; a person approves every sheet. Open legal question: whether a sheet drawn from CC BY-SA photos is an adaptation whose share-alike reaches our videos; until answered, credits are kept and photos are never shipped. A server restart mid-draw leaves a sheet in drawing until someone presses Redraw.
