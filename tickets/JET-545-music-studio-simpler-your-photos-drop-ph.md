---
id: JET-545
title: Music studio: simpler 'Your photos' — drop photos, the backend says what each is; no role picking, no 'Face 1' names
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-15T18:26:52+05:30
updated: 2026-12-15T18:27:14+05:30
decisions: 
---

## Request

The 'Your photos' tray on the Direction step looks bad and asks too much (screenshot from the user: one big empty dashed box, then per-photo Face/Outfit/Place chips and a 'Worn by face N' select). Make it simple: the person drops photos, each one comes back already labelled ('Face · a man with short hair, a beard and glasses', 'Place · terraced mountain river valley'), and they only fix it if it is wrong. Use the new POST /api/elements/read and save the words it returns.

## Understanding

Backend side is done (uncommitted, JET-542): (1) POST /api/elements/read { imageUrl, role? } -> { role: face|wardrobe|place|null, sure, name, description }, 1-3 s, our-bucket uploads only (contract api-elements.md). (2) A render with fewer face photos than the director's cast range casts the others around them; the faces are the leads. (3) Faces still need consent on POST /api/elements. Assumptions: iris keeps the existing presign upload and the existing references body on create-and-render; nothing else in the render request changes; mobile is untouched. The design below is a suggestion — iris owns the look.

## Plan

1. Replace the big dashed box with a compact row: small '+ Add photos' tile (and drop on the whole section), thumbnails ~96px in one row.
2. After upload, call POST /api/elements/read per photo; show a spinner on the thumbnail, then a caption under it: '<Role> · <name>' (e.g. 'Face · man', 'Place · terraced mountain river valley').
3. Role is a small tap-to-change label on the caption (menu: Face / Outfit / Place), not three chips per photo. sure:false shows it as 'Face?' to confirm; role:null shows 'What is this?' and opens the menu. Changing the role re-calls /read with that role to get the right words.
4. Drop suggestRole and the 'Face 1/Place 2' names: POST /api/elements with name = read.name and description = read.description (fall back to the old names only if the read failed).
5. Consent: one line under the row only when a face is present, same text as today; Continue disabled until ticked (as now).
6. Outfit 'Worn by': only when there are 2+ faces, as a tap on the outfit caption, not an always-visible select; with 1 face it is worn by that face silently.
7. Helper text, one line: 'Add yourself, a co-star, an outfit or a place. Your photo is the lead; the director casts everyone else.' Drop 'Up to 4 of each' and the file-type line (show limits only as an error when hit).
8. Keep the 'references' body sent to create-and-render exactly as today.

## Reason

A face saved as 'Face 1' with no description was cast as a woman and dressed in a lehenga (mv_1797337798960); a place saved as 'Place 2' was never used. The backend now reads such photos at render time, but reading at upload is faster to show, lets the person correct a wrong read, and makes the role chips unnecessary. Also: one face photo no longer means a one-person video — the director casts the rest around it, which the tray should say.

## Related files

apps/iris/components/music-studio/references.tsx, apps/iris/components/music-studio/music-studio.tsx

## Acceptance criteria

Dropping a face photo shows 'Face · man' (or woman) within ~3 s without the person picking anything; a landscape shows 'Place · <name>'; changing a role is one tap; the saved element has a real name and description (check GET /api/elements); a render with one face photo shows the director's other cast on the call sheet; the section is no taller than one row of thumbnails when empty.

## Test steps

—

## Thread
2026-12-15T18:26:52+05:30 aquib N: created ticket, status: - -> open
2026-12-15T18:27:14+05:30 aquib N: status: open -> approved
2026-12-15T18:29:50+05:30 aquib N: iris built (uncommitted): tray is a row of 96px thumbnails + small Add tile, drop anywhere on the section; each upload calls POST elements/read and shows '<Role> · <name>' (role is a tap-to-change select; 'Face?' when unsure, 'What is this?' when null; changing it re-reads with that role). Worn-by only with 2+ faces. POST /api/elements sends read name+description. A render is refused client-side while any photo has no role. Not yet verified against a live read.
