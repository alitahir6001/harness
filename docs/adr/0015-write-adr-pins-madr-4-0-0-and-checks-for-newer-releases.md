---
status: accepted
date: 2026-11-08
---
# write-adr pins MADR 4.0.0 and checks for a newer release before writing

## Context and Problem Statement
ADR-0013 adopted MADR 4.0, but the `write-adr` skill only said "MADR 4.0" and carried its own copy of the template, so nothing would notice a newer MADR release. A backfill in another repo also produced ADRs with `Neutral` consequences and chosen options that did not match their listed options (`.ai/history.md`, 2026-11-08 change log). How should the skill stay faithful to MADR?

## Considered Options
* Keep an unversioned "MADR 4.0" template with no release check (the skill before eaee151)
* Pin the template to MADR 4.0.0 and check the latest release before each write, asking the user before adopting a newer one

## Decision Outcome
Chosen option: "Pin the template to MADR 4.0.0 and check the latest release before each write, asking the user before adopting a newer one", because the user asked for it after the faulty backfill (`.ai/history.md`, 2026-11-08 change log). The check uses `gh api` with a `git ls-remote` fallback; if it fails, the skill uses the pinned template and says the check was skipped (`global-skills/write-adr/SKILL.md:14-25`). The same change added two rules from the 4.0.0 templates: quote the chosen option exactly as listed, and Consequences are Good or Bad only (`global-skills/write-adr/SKILL.md:58-59`).

### Consequences
* Good, because a new MADR release surfaces as a template diff for the user to accept or decline, not as silent drift.
* Good, because the two format rules make ADRs checkable against MADR without judgment calls.
* Bad, because each ADR session spends one network call, and a newer release blocks writing until the user decides.

## More Information
Evidence: eaee151 (2026-11-08, `global-skills/write-adr/SKILL.md`); `.ai/history.md`, 2026-11-08 change log (Class C user sign-off; fresh Haiku run in a scratch repo ran the release check before its first Write). The skill description dropped "4.0" (217 to 213 bytes, always loaded). Refines ADR-0013.
