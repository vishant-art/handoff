---
name: handoff
description: Save the state of a long session so a fresh chat can continue without loss. Writes a copyable handoff prompt (git state, files touched, what was built, current task, dead ends, next steps, decisions), overwrites the project's short state file, and marks long work files with a RESUME FROM HERE line. Use for /handoff, "generate handoff", "save context", "we are running out of context", or offer it after 20+ turns of code work.
---

# Handoff

Long sessions end in one of two ways: the context fills up, or the user starts a new chat. Either way, whatever only lived in the conversation is gone. A handoff moves it into two places that survive: a prompt the user pastes into the next chat, and files on disk the next session reads first.

## When to use

- The user says `/handoff`, "generate handoff", "save context", or "start a new chat".
- After 20 or more turns that changed code or files. Offer once: "Want me to write a handoff before we run out of context?"
- Before any long background job, so a crash does not lose the plan.
- When you notice the conversation is long and tokens are being spent re-reading the same things. Say so and suggest a fresh chat with a handoff.

## Inputs you need

- Access to the repo (for git state) and the files touched this session.
- The project's state file, if it has one. If not, this skill creates it (see step 2).

## Method

### 1. Collect the facts, do not recall them

Run the commands rather than writing from memory:

```bash
git branch --show-current
git log --oneline -5
git status --short
```

List the files you read or edited, from the session, with one line on why each mattered.

### 2. Overwrite the state file

Keep one short state file per project or per client, for example `STATE.md` at the project root or `notes/<project>-STATE.md`. About 50 lines. Overwrite it every handoff. Do not append.

```markdown
# <project> state (updated 2026-01-15 18:40)

## Scope
What is ours to change. What is not (another team's code, a shared account's campaigns).

## Now
- Current task and how far it got.
- What is running in the background, and where its output goes.

## Last changes
- 2026-01-15: <change> (<file or id>), why.

## Do not retry
- <approach> failed because <reason>.

## Next
1. <first action for the next session>
2. ...

## Decisions
- <decision> (who decided, date). Do not reopen without new facts.
```

Long history (every change ever made, old experiments) goes in a separate history file linked from the state file, not in the state file itself.

Why: one team appended every session's notes to a single sprint file. It grew past 4,000 lines, every new session read a fraction of it, and current facts were buried under old ones. A short file that is overwritten always says what is true now.

### 3. Mark long work files with RESUME FROM HERE

If the session was writing a long research file, plan or log, put a marker line at the point the next session should start:

```markdown
## RESUME FROM HERE (2026-01-15 18:40)
Done: sections 1-4. Next: section 5, compare the three pricing pages. Sources still to read: <list>.
```

Remove the old marker when you add a new one. There is only ever one per file.

Why: a new session opening a 600-line research file starts at the top and re-does work. The marker sends it straight to the open part.

### 4. Write the handoff prompt

Output it as one copyable code block that starts with "Continue this session. Here is where we left off:".

```
Continue this session. Here is where we left off:

## Handoff (2026-01-15 18:40)

Read first: <state file path>, then <RESUME FROM HERE in research file path>.

### Git
- Branch: <branch>
- Recent commits: <last 5, one line each>
- Uncommitted: <files>

### Files touched
- <path>: <why it mattered>

### Built or fixed
- <item>

### Current task
<what was in progress, and the exact point it stopped>

### Dead ends (do not retry)
- <approach>: <why it failed>

### Next steps
1. <specific action>
2. ...

### Decisions made
- <decision>: <reason>. Do not revisit.

### Running in the background
- <job>, output at <path>, check with <command>.
```

### 5. Check it before handing over

- Every path in the prompt exists.
- Every "done" item was actually checked this session (a test run, a page loaded, a value read back). If not, label it "not verified".
- No secrets, tokens or passwords in the prompt or the state file.

## Rules and why

- **Facts from commands, not memory.** Your memory of git state after 40 turns is wrong more often than you think.
- **Overwrite the state file, never append.** A state file is the present. History goes elsewhere.
- **One RESUME marker per file.** Two markers means the next session picks the wrong one.
- **Dead ends are the most valuable part.** Without them the next session tries the same failed fix first.
- **Decisions carry a reason.** "Use Postgres" gets reopened. "Use Postgres: the host's free tier has it, decided by the owner on the 15th" does not.
- **No secrets.** The prompt gets pasted into chats and the state file gets committed.

## Common traps

- A handoff that lists what was done but not what is half-done.
- "Next steps: continue the work." Name the first action.
- Forgetting background jobs, so the next session starts a second copy.
- Writing the handoff after the context is already compressed, so details are already lost. Offer it early.

## Worked example

Example: a session spent 30 turns adding a CSV export to a reports page.

State file overwritten: scope (the reports module only; billing code belongs to another team), now (export works for the orders table, not for refunds), last change (added `exportCsv()` in `reports/export.ts`), do not retry (streaming the CSV through the API gateway timed out at 30 seconds on large stores), next (generate refunds export as a background job and email a link), decision (exports capped at 100,000 rows, owner agreed).

Research file `notes/export-limits.md` got a RESUME FROM HERE line before the section on other apps' row limits.

The handoff prompt pointed to both files, listed 3 commits and 2 uncommitted files, and named the background test run still writing to `test-output/export.log`.

## What good output looks like

- The state file, overwritten, under about 50 lines.
- A RESUME FROM HERE line in any long file still in progress.
- One copyable code block the user can paste into a new chat, which tells the next session what to read first.
