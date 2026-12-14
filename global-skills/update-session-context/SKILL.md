---
name: update-session-context
description: Save this session's state so the next one can resume. Rewrites .ai/handoff.md, adds one entry to .ai/history.md, then checks CLAUDE.md, rules.md and backlog.md and proposes edits for the user to approve. Use at a task boundary or when the user says to wrap up, update the session files, populate handoff, or save state before stopping. Keywords: wrap up, end of session, update .ai, populate handoff, save state, session handoff.
disable-model-invocation: true
---

# update-session-context

Save **this session's** work so a cold session can resume: log it, check the standing files, rewrite the handoff. Manual and side-effecting. Run it at a task boundary or when the session has run long — not after every task, and not only at the bitter end.

## Precondition
- If `.ai/` doesn't exist, stop and tell the user to run `create-session-context` first.

## How to write
- **Write files directly.** After writing, give only a 2–4 line summary of what changed per file. Do NOT echo full file contents back into the conversation.

## Step 1: add one entry to `.ai/history.md`

Do this before touching the handoff: Step 3 overwrites it, and where `.ai/` is gitignored the old text is gone for good.

- Read the current handoff, then only the top of `history.md`. Insert directly under the header, above every older entry. **Newest first, never at the bottom.** Don't edit older entries.
- `## YYYY-MM-DD (session N): <topic>`, then 3-5 lines: what changed, why, how it was verified. Put in what `git log` can't show: decisions, the user's calls, measurements. Link commits and ADRs instead of retelling them.
- Cover anything in the old handoff that Step 3 will drop and someone might ask about later.
- Already logged this session? Extend that entry. Nothing finished since the last entry? Skip this step.
- No `history.md`? Create it with a `# History` header.

## Step 2: check the other three files. Propose, don't write

| File | Propose an edit only if, this session |
|---|---|
| `./CLAUDE.md` | a line in it became false, or you hit a permanent trap that will bite again |
| `.ai/rules.md` | a rule in it became wrong, or the user set a new one that passes the admission test below |
| `.ai/backlog.md` | a parked item got finished or dropped, or the user put something off |

- `CLAUDE.md` is usually in context already. For the other two, grep for the files, commands and features this session touched instead of reading them whole.
- **At most 3 proposals, corrections before additions.** Each one: the file, old line -> new line, and what happened this session that makes it needed. Can't name the event? Don't propose it. More than 3 matches? List the rest as `Left over: ...` in one line; never drop one silently.
- **No match is the normal result.** Say "CLAUDE.md, rules, backlog: nothing to change" and move on.
- Admission test for a new rule: it applies to ANY change in this project, isn't a general engineering principle (that goes in `~/.claude/CLAUDE.md`), isn't subsystem depth (that goes in a project skill), and breaking it costs real money, data, or something the user can't undo.

Why a yes is required: across 56 past wrap-ups that could write freely, `CLAUDE.md` was edited **109 times** against a contract that said "durable, permanent facts only," and the rules file 27 times. Stated limits didn't hold; an approval does.

## Step 3: rewrite `.ai/handoff.md`

**OVERWRITE it.** Rewrite in place, never append like a log. If Step 2 found anything, add one Open threads bullet, `Proposed, not applied: ...`, with every edit written out in full (file, old line -> new line) and any leftovers. The next session can't see this chat, so never write "see chat".

```
# Handoff — live state snapshot
## Last updated
<date + session N>
## Current state
<3 sentences max: what is true right now>
## Active task
<what / why / the numbered steps left, marked [ ] [~] [x] [!], owner agent|user>
## Open threads
<max 5 bullets>
## Next recommended step
<one line>
## Out of scope
<one line>
```

**Cap: 8 KB.** Cap in BYTES, not lines — a line cap on paragraph-length entries is no cap at all (that's how one project's rules file reached 57 KB against a "200 line" limit). If it won't fit, cut the oldest open thread.

**Do NOT write "Changed files this session."** `git log` and `git diff` answer it for free and can never go stale.

## Step 4: report and ask

Give the summary, then number the proposals, name any leftovers, and ask which to apply. On a yes, write only the approved ones. Then cut everything the user answered, yes or no, from the `Proposed, not applied` bullet; delete the bullet once it's empty.

**`.ai/current-task.md`** is the legacy layout. Don't create one; fold its content into handoff's Active task section.

## When to run

**At a task boundary or when the session has run long — not at session end.** Measured: wrap-ups in light sessions cost ~5,700 output tokens versus ~11,200 in heavy ones, and the gap survives controlling for how much work the session contained. A wrap-up written while you can still see the work is also more accurate than one reconstructed from a 275k-token session.

## Do not
- Do not run after every task.
- Do not write to `CLAUDE.md`, `rules.md` or `backlog.md` without the user's yes to that specific edit.
- Do not echo full file contents into the conversation.
- Do not exceed the 8 KB cap.

## See also
- `create-session-context` — scaffolds these files for a new project.
- `get-session-context` — reads these files at the start of a new session to orient on where things left off.
