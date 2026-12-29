---
id: D-171
title: Mobile adds expo-image-picker for the camera and the phone's photo library
date: 2026-12-29
status: active
superseded_by: 
repos: music-jetkreate-mobile
tickets: JET-646
---

## Context

A film starts from a photo of a person or place. The app could only open the file picker, which on an iPhone shows Files and not Photos, and it had no camera.

## Options considered

1) Keep the file picker and pasting. 2) expo-image-picker. 3) expo-camera with our own camera screen.

## Decision

Add expo-image-picker. The file picker stays as a third way in. A build without the native module hides the two new choices, so older builds keep working.

## Reason

It uses the phone's own camera and photo screens, needs no permission to choose a photo, and is maintained with the Expo SDK. Our own camera screen would be more work for no gain.

## Consequences

Needs a new app build and store review; it cannot go out over the air. The camera permission is asked only when Take a photo is tapped.
