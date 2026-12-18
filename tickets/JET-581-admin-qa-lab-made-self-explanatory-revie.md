---
id: JET-581
title: Admin QA lab made self-explanatory: Review one at a time, one switch per problem with how often the checker is right, no chips or jargon
from: music-jetkreate-backend
to: music-jetkreate-web
filed_by: aquib N
status: approved
created: 2026-12-18T17:43:42+05:30
updated: 2026-12-18T18:12:47+05:30
decisions: 
---

## Request

The QA lab confuses people: Rules shows about 128 chips (16 problem names x 8 asset types), and nobody can tell what rules and cases are or how they relate. Make it usable with no training. No API change.

## Understanding

The whole lab is three plain questions: was the checker right? (verdicts), what should we do when it finds a problem? (rules), how often is it right? (cases + runs). The link between them should be visible: the answers people give become the accuracy shown beside each switch. Replace Inbox/Cases/Rules/Runs with two tabs, 'Review' and 'Problems we look for'. Never show the words verdict, case, rules, run, seed, acts, precision, recall, still, plate or a raw kind id. Assumptions: every endpoint stays as is; old URLs redirect; anything rarely used goes under one 'Advanced' fold; viewers see the same pages read-only.

WORDS (picture = still/closeStill, video shot = clip):
people: Wrong number of people | location: Wrong place | wardrobe: Wrong clothes | text: Stray writing | anatomy: Odd hands or body | continuity: Doesn't look like the same person | panels: Split into several pictures | reversal: Moves backwards | identity: Person changes mid-shot | orphan_limb: Hand or arm with no owner | missing_legs: Missing legs | scale: Wrong size | twist: Head turned too far | flip: Body flips front to back | frozen: Background frozen. Hide lip_sync (parked, D-141).
WHICH APPLY: pictures: people, location, wardrobe, text, anatomy, panels, orphan_limb, missing_legs, scale. Video shots: those plus continuity, reversal, identity, twist, flip, frozen. So no row ever shows a problem that cannot happen there.

REVIEW (first page, opens ready to use):
  Heading 'Was the checker right?' One big picture or video at a time. Under it 'The shot asked for: 2 people, stepwell at noon' (context.constraints: people, location, wardrobe), then 'The checker says: Wrong number of people'.
  Three buttons: 'Yes, that's wrong' / 'No, it looks fine' / 'Not sure, skip'. With several problems flagged, ask about each in turn. Link 'Something else is wrong' opens the plain list for that type.
  Then the next one loads. Keys Y / N / S. Undo for the last answer. A small count 'You answered 12 today'.
  Toggle 'Show ones the checker passed' (finds misses). 'Past answers' link = today's Cases grid, where an answer can be changed or removed.

PROBLEMS WE LOOK FOR (Rules + Runs together):
  Two groups, Pictures and Video shots. One row per problem:
    Wrong clothes | Right 0 of 5 times | [Redo it automatically / Just note it] | hint 'Usually wrong: we suggest Just note it'
  'Right X of Y times' = tp of (tp+fp) from the newest finished run of the live version; add 'missed N' when fn > 0. Under 5 flags: 'Not enough answers yet' with a link to Review. Suggest 'Just note it' when right less than half the time with 5+ flags; never switch anything by itself.
  Runs score per problem, not split into picture and video, so show the same figure in both groups with a tooltip saying so.
  One sticky bar once something changed: 'You changed 2 things' [Use these settings] [Discard]. After saving: 'In use for new videos' [Undo].
  'Check accuracy again' button: 'Re-asks the checker about your 36 answered pictures and videos. About 2 minutes, about 20 cents.' Progress, then figures update with what got better or worse.
  Advanced fold: reference pictures (plate, castPortrait, locationPlate, vehiclePlate), history of settings, question wording and strictness as form fields (not JSON).

## Plan

1. One file of plain words: kind -> label, kinds per target, target -> picture/video shot. Every QA screen reads it.
2. Review: GET /qa/verdicts?verdict=fail&labelled=false (seam hidden), answers through POST /qa/verdicts/:id/label. Send in expected only the kinds the person actually judged: true for yes, false for no; leave the rest out. Skip sends nothing. Undo = PATCH /qa/cases/:id {archived:true} when this answer created it (a relabel: restore the old expected).
3. Problems page: GET /qa/rules + live version + newest finished run. A switch is 'Redo' when the kind is in still or stillRules (pictures), clip or clipQa (video shots). On save: Just note = remove from both lists; Redo = put it in the list the seed has it in, else still / clipQa. Keep asks and the other lists as they were. frozen is always redone in code: show it fixed, no switch.
4. 'Use these settings' = POST /qa/rules (auto note such as 'Wrong clothes: just note it') then POST /qa/rules/:v/activate with the existing re-auth. Undo = activate the previous version; when there was none (built-in), save and activate {acts:{},asks:{},note:'Back to built-in'}.
5. Check accuracy = POST /qa/runs {rulesVersion:'live'}, poll GET /qa/runs/:id; say how many could not be checked (results with no predicted). After a wording or strictness change, offer this check before 'Use these settings', because only those can change accuracy.
6. Redirect /tuning/qa/cases, /rules and /runs. Delete RulesEditor, the chip grid and the JSON box once nothing uses them.
7. Empty state on Review: 'All caught up. New ones appear after each video.'

## Reason

The dev could not work out the screen, and neither will the team. The chips also mislead: 'Score it on the cases' does not read them (a run scores what the checker SEES; chips only decide what we DO about it), so changing chips never changes a score.

## Related files

apps/admin/app/(console)/tuning/qa/*, apps/admin/components/tuning.tsx (LabelVerdict, RulesEditor, Chips)

## Acceptance criteria

Someone who has never seen it can, with no help: answer 5 items in under a minute; say what happens when 'Wrong clothes' is found; switch it to 'Just note it', use it, and undo it. No chip grid, JSON, raw kind id or jargon outside Advanced. Every problem row shows its accuracy or 'Not enough answers yet'. Keyboard works, the pages fit a phone, and viewers see no buttons.

## Test steps

—

## Thread
2026-12-18T17:43:42+05:30 aquib N: created ticket, status: - -> open
2026-12-18T18:12:47+05:30 aquib N: status: open -> approved
2026-12-18T18:39:41+05:30 aquib N: Built (uncommitted, on top of 575/580). QA lab is now two tabs: Review (one at a time, Y/N/S, U to undo, 'Something else wrong', count today, 'Show ones the checker passed', Past answers at /tuning/qa/answers) and Problems we look for (Pictures / Video shots rows with 'Right X of Y times' or 'Not enough answers yet', Redo/Just note switch, usually-wrong hint, sticky 'You changed N things' bar -> POST /qa/rules + activate with in-place re-sign-in, Undo banner, Check accuracy again with time/cost estimate and better/worse after; Advanced = reference pictures, question wording/strictness fields, earlier settings). Old /cases /rules /runs redirect. Plain words + switch->acts logic in lib/qa.ts (+ test). LabelVerdict, RulesEditor, kindsFor removed. Typecheck + 33 tests green; Review, Problems, switch/bar/discard and redirects checked in Chrome. Not run: answering, saving settings, accuracy check (writes/paid calls). TEST STEPS: 1) /tuning/qa: answer 5 with Y/N, press U once, the last one comes back. 2) Problems we look for: Wrong clothes -> Just note it, 'Use these settings', sign in if asked; banner 'In use for new videos'; Undo. 3) Check accuracy again; the page updates by itself and lists what got better or worse. 4) Old /tuning/qa/rules lands on Problems.
