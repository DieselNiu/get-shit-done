---
name: gsd:checkpoint
description: Save or restore progress checkpoint — one file, instant resume
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
---

<objective>
Save current work progress to `.planning/checkpoint.md`, or restore from it.

- `/gsd:checkpoint` or `/gsd:checkpoint save` → write checkpoint
- `/gsd:checkpoint resume` → read checkpoint and continue
</objective>

<process>

**Step 1: Parse mode**

Check `$ARGUMENTS`:
- If empty, "save", or "pause" → go to **Save**
- If "resume", "continue", or "restore" → go to **Resume**

---

**Save:**

Gather current state from conversation context and recent work:

1. What task is in progress right now
2. What's done, what's not
3. Key decisions made
4. What to do next

Write to `.planning/checkpoint.md`:

```markdown
# Checkpoint

**Saved:** [current date/time]

## Current Task
[What we're working on right now — be specific]

## Done
- [completed item 1]
- [completed item 2]

## Remaining
- [remaining item 1]
- [remaining item 2]

## Decisions
- [key decision and why]

## Next Step
[Exact action to take when resuming — specific enough for a fresh session]
```

Then commit:

```bash
git add .planning/checkpoint.md && git commit -m "checkpoint: save progress"
```

Confirm:

```
✓ Checkpoint saved to .planning/checkpoint.md

To resume: /gsd:checkpoint resume
```

---

**Resume:**

```bash
cat .planning/checkpoint.md
```

Read the file, then present a brief summary:

```
Restored from checkpoint ([date]):

  Task: [current task]
  Done: [X] items
  Remaining: [Y] items
  Next: [next action]

Continuing from where we left off...
```

Then proceed with the "Next Step" action described in the checkpoint.

</process>

<success_criteria>
- [ ] Save: `.planning/checkpoint.md` written with all sections filled
- [ ] Save: committed to git
- [ ] Resume: checkpoint read and context restored
- [ ] Resume: next action clearly identified
</success_criteria>
