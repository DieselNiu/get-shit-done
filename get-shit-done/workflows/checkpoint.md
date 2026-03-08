<trigger>
Use this workflow when:
- User says "save progress", "checkpoint", "save state"
- User wants to pause and resume later
- Context window getting large and user wants to persist state
- User says "resume", "continue from checkpoint", "where was I"
</trigger>

<purpose>
One-file progress persistence. Save everything needed to resume in `.planning/checkpoint.md`.
No CLI tools, no YAML frontmatter, no multi-file state — just Markdown that AI can read.
</purpose>

<process>

<step name="parse_mode">
Determine save or resume from user intent or `$ARGUMENTS`.

- save/pause/empty → go to `save`
- resume/continue/restore → go to `restore`
</step>

<step name="save">
Collect from current conversation context:

1. **Current Task** — what are we doing right now, specifically
2. **Done** — what's been completed this session
3. **Remaining** — what's left to do
4. **Decisions** — key choices made and rationale
5. **Next Step** — the exact first action for the next session

Write `.planning/checkpoint.md`:

```markdown
# Checkpoint

**Saved:** {timestamp}

## Current Task
{specific description of current work}

## Done
- {completed item}

## Remaining
- {remaining item}

## Decisions
- {decision}: {reason}

## Next Step
{exact action to take when resuming}
```

Commit:
```bash
git add .planning/checkpoint.md && git commit -m "checkpoint: save progress"
```

Output:
```
✓ Checkpoint saved

To resume: /gsd:checkpoint resume
```
</step>

<step name="restore">
Read `.planning/checkpoint.md`.

If file doesn't exist:
```
No checkpoint found. Nothing to resume.
```

If file exists, present summary:
```
Restored from checkpoint ({date}):

  Task: {current task}
  Done: {X} items
  Remaining: {Y} items
  Next: {next action}

Continuing...
```

Then execute the "Next Step" described in the checkpoint.
</step>

</process>

<success_criteria>
- [ ] Save creates `.planning/checkpoint.md` with all 5 sections
- [ ] Save commits the file
- [ ] Resume reads file and restores context
- [ ] Resume identifies and starts next action
</success_criteria>
