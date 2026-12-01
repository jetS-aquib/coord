---
id: D-117
title: Sign-in through jetsynth with the backend as the confidential client
date: 2026-12-01
status: active
superseded_by: 
repos: music-jetkreate-backend, music-jetkreate-mobile, music-jetkreate-web
tickets: JET-493, JET-494, JET-495
---

## Context

We are moving off our own email/password to jetsynth (auth.jetstudio.app), an OIDC provider. jetsynth only accepts http(s) redirect URIs, gives public clients no ID token and has no JWKS (ID tokens are HS256 with the client secret).

## Options considered

A) app as a public client straight to jetsynth: impossible, no custom-scheme redirects. B) backend as confidential client, then hand the app our own tokens. C) keep jetsynth tokens and verify each request via /userinfo: a network call per request and a rewrite of requireAuth and request signing.

## Decision

B. Backend runs start/callback/exchange; the app gets a one-time handoff code bound to its own PKCE challenge, then our usual JWT pair. jetsynth tokens are not stored. Existing users link by verified email and keep their id. Google only (idp_hint=google). Creator web keeps email/password until it moves.

## Reason

Smallest change: requireAuth, request signing, refresh and every protected route stay as they are. Same shape as iris, which also never uses jetsynth tokens after the callback.

## Consequences

Signing out of our app does not sign out of jetsynth; the app uses an ephemeral auth session so the next sign-in still asks. If jetsynth is down nobody new can sign in, but signed-in sessions keep refreshing. Email/password routes stay until the creator web moves.
