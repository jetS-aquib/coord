---
id: JET-620
title: Local sign-in breaks after a few minutes on Node 26, and any database error says migrations are missing
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-26T21:15:50+05:30
updated: 2026-12-26T21:22:19+05:30
decisions: 
---

## Request

Set the Node version Iris runs on, and stop telling people that migrations are missing when the database simply cannot be reached.

## Understanding

Seen on one Mac: on Node 26.8.2 the dev server worked at first, then within four minutes every database query failed in under 60 ms. It held one connection to Neon in CLOSE_WAIT and opened no new one, while a separate process reached the same database. After switching to Node 24.11.0 it was still working at the last check, over five minutes in. Node 26 is the likely cause, NOT proven: a small fetch test on Node 26 did not get stuck. No Node version is set in the repo today. isDatabaseSchemaReady() in lib/db/client.ts catches every error and returns false, and app/api/auth/[...all]/route.ts turns false into database_migrations_missing. Assumption: Node 24 suits everyone and matches the deployed version; please check that first. No migration is needed.

## Plan

1. Check which Node version the deployment uses. 2. Set that version in the repo (.nvmrc and engines), Node 24 unless the deployment says otherwise. 3. Make the check tell 'a table is missing' apart from 'the database could not be reached', and log the real error on the server. 4. Give the second case its own error page text: the database cannot be reached, try again; nothing about migrations. 5. Tests for: ready, a table missing, query throws.

## Reason

On 2026-12-26 local sign-in failed with 'No sign-in URL'. The database was healthy, but the page blamed missing migrations, so someone could run migrations on a healthy database.

## Related files

apps/iris/lib/db/client.ts, apps/iris/app/api/auth/[...all]/route.ts, apps/iris/app/auth/error/page.tsx, package.json, .nvmrc

## Acceptance criteria

With the database unreachable, sign-in says so, does not mention migrations, and the real error is in the server log. With a table really missing, today's migrations message still shows. A fresh checkout says which Node version to use. Local sign-in still works after the server has been idle for ten minutes.

## Test steps

—

## Thread
2026-12-26T21:15:50+05:30 aquib N: created ticket, status: - -> open
2026-12-26T21:22:19+05:30 aquib N: status: open -> approved
2026-12-26T21:27:44+05:30 aquib N: Found while building: the button's 'No sign-in URL' came from the auth POST being redirected to the error page's HTML, so it now answers JSON. Also covers the chat screens and music-video replies that asked for migrations. Node pinned to 24.24.0, not just 24: tests need 24.15 or newer.
