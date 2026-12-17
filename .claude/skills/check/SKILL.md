---
name: check
description: Run the check at the end of a project stage. The owner starts it with /check and the stage number.
disable-model-invocation: true
---

Run the stage check for the active project. The stage is: $ARGUMENTS

If no stage is given, read the last entry in `LOG.md` and ask which stage to
check.

## Steps

1. Read `PROJECT.md` of the active project. Find the stage and its Check lines.
2. Read the entries in `LOG.md` for this stage. Confirm that a prediction
   exists for each measurement. If one is missing, stop and ask for it.
3. Read the code for this stage in `src/`. Build it and run its test.
4. Run the benchmark of the stage on one named core. Record the minimum, the median,
   and the maximum.
5. Compare your numbers with the numbers in the log. If they differ by a large
   amount, ask him why before you continue.
6. Ask the Check question of the stage. Ask one question at a time.
7. Ask the two predictability questions: run to run, and edit to edit.
8. For each answer, decide the level that it reaches: use, explain, predict,
   or machine. Level 4 needs a mechanism and a counter or tool.
9. If an answer stops below level 4, ask one smaller question. Do not give
   the answer.

## The log entry

Append one entry to `LOG.md` with this form:

```
## Check: stage <n>, <date>
- Core: <core number and type>
- Numbers: <min / median / max, and p99 with 100 runs or more, with the unit>
- Predictions: <each prediction, the measurement, correct or wrong>
- Level reached for each fundamental: <name: 1 to 4>
- Hints given: <count, and one line for each>
- Gaps: <what he could not explain>
- Opened old code for a reused technique: <yes / no / not applicable>
```

## The result

Tell him the result in three lines or less: what is solid, what is the gap,
and the one thing to do next. Do not give a time estimate.
