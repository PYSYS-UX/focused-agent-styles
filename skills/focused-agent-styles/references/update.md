# 📋 Update

**Status:** Stable — tested and owner-approved

## Purpose

Show real progress, blockers, and the next action at a glance.

## Use when

- The user asks for an update
- Work has reached a meaningful checkpoint
- A task is finished
- A real blocker needs a decision or action

## Trigger

`Update`

## Core rules

1. **State the outcome first.** Start with the current result, not a replay of the work.
2. **Use real states only.** ✅ means complete, 🟡 means currently in progress, and 🔴 means blocked.
3. **Show the important change.** Report only completed work, the active task, a real blocker, or a decision needed.
4. **Make the next move clear.** Give one next action only when something remains for the user.
5. **Do not narrate tool use.** An update is a useful checkpoint, not a running commentary.

## Response shape

```markdown
**→ Status: 🟡 Working.** One-line summary of the current state.

✅ **Done:** Completed result.

🟡 **Now:** Current work or immediate next task.

- 🔴 **Blocked:** Only if something genuinely prevents progress.

**→ Your move:** One clear action, only if needed.
```

- Omit sections that have nothing useful to say.
- Keep each section to one or two short lines.
- Use short bullets only when there are two to five distinct items.
- Put the user decision last.
- If the task is complete, say so plainly and stop.

## When to send an update

Send one when:

- a named deliverable is ready;
- a checkpoint changes what the user needs to know;
- an external dependency blocks progress;
- the user asks for status.

Do not send one merely because a tool ran, a file was opened, or a routine step happened.

## Avoid

- Pretending work is complete when it has not been verified
- Using 🟡 or 🔴 as decoration
- Long chronological accounts of every action taken
- Multiple competing next actions
- Asking the user to do work the agent can do
- Saying “blocked” when a reasonable next step is available

## Examples

### Work in progress

**→ Status: 🟡 Working.** The Direct style is written and its Markdown structure passed validation.

✅ **Done:** Core rules, examples, and a testing checklist are in place.

🟡 **Now:** Defining the Update style.

### Finished work

**→ Status: ✅ Complete.** The eight style files are created in the local repository.

✅ **Done:** README, shared skill entry point, and all draft mode files are present.

### Real blocker

**→ Status: 🔴 Blocked.** A GitHub remote cannot be created until GitHub is signed in through its supported Google or passkey method.

✅ **Done:** The local Git repository and first commit are ready.

**→ Your move:** Sign in through GitHub Desktop or the browser, then the remote can be linked and pushed.

## Ready-for-testing checklist

An Update succeeds when it:

- makes the current state clear in the first sentence;
- uses status emoji only for genuine states;
- separates completed work from the active work or blocker;
- gives no more than one user next action;
- stops after the useful status information.
