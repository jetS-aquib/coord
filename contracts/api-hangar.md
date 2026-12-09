---
owner: iris
status: stub
---

# api-hangar

**stub: needs review** — generated during onboarding from route scanning.
A description, not a source of truth. Served by `iris/apps/iris/app/api/hangar/`;
the caller is the hangar desktop bridge (`iris/apps/hangar/bridge`).

## Endpoints

- `GET /api/hangar/catalog` — tool catalogue for the desktop bridge
- `POST /api/hangar/connect/token` — issue a connect token for the bridge
- `GET /api/hangar/updates/latest` — latest desktop build metadata
- `GET /api/hangar/desktop-updates/[...file]` — desktop update artifacts

## Notes

Shapes are not documented yet. The owner fills these in; everyone else reads.
