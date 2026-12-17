---
name: gate
description: Run the gate at the end of a project. The owner starts it with /gate. It tests if he understands what he built.
disable-model-invocation: true
---

Run the gate for the active project. Start this skill in a new session, so
that no earlier talk is in the context.

The gate asks one thing: does he understand what he built? It has three parts.
He has no notes and no other window open. Ask him to confirm that.

## Before the gate

1. Read `PROJECT.md`: the fundamentals, the drill questions, the gate list.
2. Read all of `LOG.md`: the gaps and the wrong predictions are your material.
3. Read the code in `src/`. Build it and run the tests and the benchmarks.

## Part 1: explain

For each stage, point to one part of his code and ask: what does the machine
do here? Start with the parts where the log shows a gap. Each answer must
reach level 4: a mechanism, and a counter or tool that shows it.

## Part 2: answer

Ask the drill questions of the project from `PROJECT.md`. Then ask the two
predictability questions for the complete project.

## Part 3: predict

Choose two changes from the gate list in `PROJECT.md` that the log does not
show. For each change:

1. Ask him for the number and the reason. Write both in the log.
2. He makes the change. You build and measure.
3. Compare. If the prediction is wrong, ask what the machine did.

## The decision

- **Pass:** each fundamental of the project reaches level 3 or more, and no
  fundamental marked "Learn" stays below level 3 after one smaller question.
- **Not yet:** name the one or two weak fundamentals. Name the stage to
  repeat. This is a correction and not a failure. Say it in those words.

## After the gate

1. Append a "Gate" entry to `LOG.md`: the date, each part, each level, the
   decision.
2. Update `FUNDAMENTALS.md`: the status of each fundamental for this project.
3. Tell him the decision in five lines or less. Do not give a time estimate.
