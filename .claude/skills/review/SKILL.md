---
name: review
description: Write the weekly review summary. The owner starts it with /review on Sunday, then takes the summary to the planning chat.
disable-model-invocation: true
---

Write the summary for the weekly review. The planning chat reads this summary.
It decides the size of the next steps and the support level.

This review looks back only. Do not set a target. Do not say that he is ahead
or behind.

## Steps

1. Read `LOG.md` of the active project. Take the entries since the last
   "Review" entry.
2. Read `git log` for the same period, for the list of sessions with commits.
3. Read `FUNDAMENTALS.md`.

## The summary

Append a "Review" entry to `LOG.md` with this form, and print it:

```
## Review: <date>
- Sessions with work: <count, and the dates>
- Steps completed: <the step numbers from PROJECT.md>
- Checks: <stage, result>
- Predictions: <count correct of count made>
- Hints: <count>
- Sessions with no progress: <count, and the step where he stopped>
- Level reached for each fundamental: <name: 1 to 4>
- Fundamentals with no use in the last two projects: <names>
- What was easy: <one line, from the log>
- What was hard: <one line, from the log>
- Suggested support level for the next stage: <guided / hinted / open>,
  with one line of evidence
```

## After the summary

Commit `LOG.md` with the message `review: <date>`. Ask him to push, so that
the planning chat can read the log.
