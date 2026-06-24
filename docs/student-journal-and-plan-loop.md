# Student Journal And Plan Loop

This document defines how Codex should move the learner through the plan and adjust it.

## Core Idea

The plan is not a fixed route. It is a controlled loop:

1. diagnose;
2. teach;
3. practice;
4. check;
5. log;
6. adjust;
7. repeat.

## Session Loop

Every session must end with a state update.

1. Choose topic from `state/study-plan.md`.
2. Open relevant theory locator from `materials/by-topic/theory-index.md`.
3. Open relevant practice locator from `materials/by-topic/practice-index-fipi-open-bank-2026.md`.
4. Run the session.
5. Update `state/student-journal.md`.
6. Update `state/error-log.md`.
7. Update `state/progress-log.md`.
8. Update `state/topic-mastery.md`.
9. If plan changes, update `state/study-plan.md` and `state/plan-adjustments.md`.

## Movement Rules

### Move Forward

Move to the next topic only if:

- checkpoint is passed;
- no critical repeated mistake remains active;
- learner can solve representative tasks without heavy hints;
- topic status is at least `green` in `state/topic-mastery.md`.

### Stay

Stay on the topic if:

- the learner understands theory but makes unstable mistakes;
- accuracy is below checkpoint threshold;
- mistakes are varied but not yet patterned.

### Insert Repair Block

Insert a repair block if:

- the same error appears `3` times;
- a prerequisite topic blocks the current topic;
- the learner can imitate examples but fails mixed tasks.

### Move Back

Move back to a prerequisite if:

- the current topic fails because of an older gap;
- the learner cannot explain the prerequisite;
- mixed review shows that the old topic has degraded to `red` or `yellow`.

### Accelerate

Accelerate only if:

- topic status is `green` or `blue`;
- checkpoint is passed quickly;
- mixed review confirms stability.

## Weekly Review

Once per week, Codex must produce a short review:

- what was learned;
- what became stronger;
- what still fails;
- which mistakes repeated;
- what changes in the next week.

## Plan Adjustment Record

Every plan change must include evidence. Do not change the plan silently.

Required fields:

- previous plan;
- trigger;
- evidence;
- change;
- review date.

