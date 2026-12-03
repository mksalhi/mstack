---
name: figure-it-out
description: "Use for a large migration or ambitious multi-part change no playbook covers: design an auditable plan and hypothesis loop."
metadata:
  harness: "claude codex"
  platform: "darwin linux"
  scope: universal
---

# Figure it out

Open a todolist; first item: read `<mstack>/skills/principles/SKILL.md`.

## Phase A: Frame

- Write the full end-state first, every requested part working together; done is a falsifiable predicate on it.
- Name the invariant next to an ambitious target (behavior, test suite, callers): what must stay true so the push can't cheat.
- Scope in agent units (files, subagents, verification runs), never human days, and blockers. Aim at the whole goal; code is cheap, proof is not (`principles`).
- Distrust your first estimate: divide it by 30 and ask what would have to be true to hit that. Each blocker is a real constraint (keep), a step that only exists because building was slow (drop), or a missing check (build it in Phase B).
- Rigor: bias high for one-way doors.

Reversible work proceeds (Never block on the human, `principles`).

## Phase B: Design the workflow

Riskiest unknown first.
- Build the verification harness first; capture a pre‑change “old vs new” baseline.
- Run `architect` for one‑way‑door decisions; skip for settled mechanical work.
- Add steps to the todolist between Phase C and Phase D.
Run each under Phase C; log Phase D as steps land.

## Phase C: Run the loop

Per unit: hypothesis → smallest change → measure on the real artifact against the predicate; keep if it moved; else revert; verify before the next.
- Inspect the artifact, never a self‑report; suspect easy passes.
- Delegate + judge; if gaming, reset + harden; if the check is wrong, fix it in its own change (never route around).
- Verdicts: VERIFIED, NOT VERIFIED, INCONCLUSIVE.

## Phase D: Keep the audit trail

Log with `decision-log`.

## Phase E: Verify and hand back

Verify against the Phase A predicate. Turn repeats into a check, lint rule, or script (Encode lessons in structure, `principles`). Log each unit that stayed NOT VERIFIED in the repo's `IMPOSSIBLE.md` (prompt, context, failed check) so it reruns on the next model. Short of the target: prove the real ceiling with evidence (the measurement or wall that stops it), keep the verified win, and say so; never quietly shrink the goal.

Reply: the playbook, rigor level and why, the trail’s path, what is verified against the predicate, and what is still open.
