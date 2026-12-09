---
owner: iris
status: stub
---

# api-partner

**stub: needs review** — generated during onboarding from route scanning.
A description, not a source of truth. Served by `iris/apps/iris/app/api/partner/v1/`.
No onboarded repo calls it yet; it is the external partner API.

## Endpoints

- `GET /api/partner/v1/account` — who this key is, its credit balance and limits
- `GET /api/partner/v1/models` — models this partner may use, inputs and list price
- `POST /api/partner/v1/generations` — start a generation
- `GET /api/partner/v1/generations/[id]` — generation status; copies the result when finished
- `POST /api/partner/v1/generations/[id]/cancel` — cancel a generation

## Notes

Shapes are not documented yet. The owner fills these in; everyone else reads.
