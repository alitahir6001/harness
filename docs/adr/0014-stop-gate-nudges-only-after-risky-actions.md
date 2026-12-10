---
status: accepted
date: 2026-11-08
---
# Stop gate nudges only after risky actions

## Context and Problem Statement
ADR-0010 and ADR-0011 shipped the stop gate as provisional, pending a kill-test on live use. In v1.1 any edit or Bash call marked the turn, so almost every turn ended in a nudge. The kill-test sampled 10 live nudges and found 1 real catch, while nudges cost 15.3% of input-side tokens (`.ai/history.md`, 2026-11-08 change log). Keep the gate as is, narrow it, or remove it?

## Considered Options
* Remove the gate (the kill-test's failure outcome, ADR-0010)
* Keep v1.1: any edit or Bash call marks the turn
* v1.2: only risky actions mark the turn (secrets, destructive commands, `git push`, writes to home dotfiles)

## Decision Outcome
Chosen option: "v1.2: only risky actions mark the turn (secrets, destructive commands, `git push`, writes to home dotfiles)", because a replay of the 129 v1.1 nudges (16 transcripts, main-thread tool calls only) still fires on 47, including both nudges that caught a real problem, and skips 82, saving 33.1M of 52.0M input-side tokens (64%) (`.ai/history.md`, 2026-11-08 change log). The rule is the pure function `is_risky()` in `.claude/hooks/stop_gate.py`; routine calls log `skip` and write no flag (`decide()`, same file). The nudge text and the global registration are unchanged (ADR-0010, ADR-0011).

### Consequences
* Good, because about two thirds fewer nudges at the replayed rate, with the observed real catches kept.
* Good, because `is_risky()` is pure and covered by unit tests (0dbdaca; 25 tests pass, rerun 2026-12-07).
* Bad, because a script that writes global config without naming the path (e.g. `.claude/hooks/install_global.py`) gets `skip`, not a nudge (`.ai/history.md`, 2026-11-08 change log).
* Bad, because the risky set is a hand-written regex list: work outside it is never checked, so misses must be found by sampling `skip` lines in the marker log (`.ai/handoff.md`, Next recommended step).

## More Information
Evidence: ef67b64 (2026-11-08, `stop_gate.py` v1.2); 0dbdaca (tests); `.ai/history.md`, 2026-11-08 change log (Class C user sign-off, replay numbers, fresh Haiku runs: a `notes.txt` write logged `skip` with no nudge, a `.env` write logged `mark` then a nudge and a verifying Read). Settles the provisional status of ADR-0010 and ADR-0011: the gate stays, narrowed. Related: ADR-0010, ADR-0011.
