# Gentleman Set Track

Status: draft. Domain owner must approve.

This is the internal MVP track for bringing the learner's standard EGE profile math tasks to automatic performance.

## Source Basis

Primary source:

- `materials/_official-exam-rules/fipi_2026_math_self_prep_recommendations.txt`

Relevant source facts:

- EGE 2026 profile math KIM has 19 tasks in two parts.
- Part 1 contains 12 short-answer tasks.
- FIPI describes tasks `1-4, 6-8` as basic level and tasks `5, 9-12` as increased level.
- FIPI recommends thematic repetition and gives topic-to-task mappings.
- Part 2 contains 7 extended-answer tasks.
- Lines `13, 15, 16` are algebra/calculus extended-answer tasks of increased difficulty.
- Lines `14, 17` are geometry extended-answer tasks and should come after stable part 1 geometry.

## Definition For This Repository

In this repository, "джентльменский набор" means:

1. Full automatic performance on part 1: tasks `1-12`.
2. First high-yield extension: tasks `13`, `15`, `16`.
3. Geometry extension: tasks `14`, `17`, only after part 1 geometry is stable.
4. Advanced/optional extension: tasks `18`, `19`, after the automatic core is stable.

This is not an official FIPI term.

## Automation Criteria

A line is considered automatic only if the learner:

- solves representative tasks without theory lookup;
- can explain the method briefly;
- reaches at least `90%` accuracy in blocked practice;
- reaches at least `85%` accuracy in mixed practice;
- average solution time is stable and realistic for exam conditions;
- repeated mistakes are not active in `state/error-log.md`.

## Base Order

### Stage 0: Diagnostic

Purpose:

- identify current arithmetic, algebra, geometry, and probability gaps;
- create learner profile;
- mark initial statuses in `state/topic-mastery.md`.

Practice lines:

- sample from `1-12`;
- do not start extended-answer training yet.

Diagnostic protocol:

- `diagnostics/gentleman-set-diagnostic.md`

### Stage 1: Calculation And Algebra Engine

Goal:

- remove calculation and transformation friction.

Main lines:

- `7`: computations and transformations;
- `6`: equations;
- support for `9`, `11`, `12`, `13`, `15`.

Theory locators:

- `materials/by-topic/01_expressions/theory/algebraic_expressions_locator.md`
- `materials/by-topic/03_equations/theory/equations_locator.md`

Practice locators:

- `materials/by-topic/01_expressions/practice/fipi_open_bank_2026_07_expressions_transformations.md`
- `materials/by-topic/03_equations/practice/fipi_open_bank_2026_06_equations_1.md`

### Stage 2: Functions And Derivative Short Answer

Goal:

- make graph/derivative/extremum tasks automatic.

Main lines:

- `8`: derivative and graph;
- `11`: graph analysis;
- `12`: extremum search.

Theory locator:

- `materials/by-topic/05_functions_derivatives_integrals/theory/functions_derivatives_integrals_locator.md`

Practice locators:

- `materials/by-topic/05_functions_derivatives_integrals/practice/fipi_open_bank_2026_08_derivative_graph.md`
- `materials/by-topic/05_functions_derivatives_integrals/practice/fipi_open_bank_2026_11_graph_analysis.md`
- `materials/by-topic/05_functions_derivatives_integrals/practice/fipi_open_bank_2026_12_extremum_search.md`

### Stage 3: Probability

Goal:

- make probability tasks automatic.

Main lines:

- `4`: probability 1;
- `5`: probability 2.

Theory locator:

- `materials/by-topic/06_probability_statistics/theory/probability_statistics_locator.md`

Practice locators:

- `materials/by-topic/06_probability_statistics/practice/fipi_open_bank_2026_04_probability_1.md`
- `materials/by-topic/06_probability_statistics/practice/fipi_open_bank_2026_05_probability_2.md`

### Stage 4: Text, Applied, And Financial Models

Goal:

- learn to translate conditions into equations/models quickly.

Main lines:

- `9`: applied tasks;
- `10`: text tasks;

Support line:

- `16`: financial/text extended task, trained fully after part 1 automation.

Theory locators:

- `materials/by-topic/02_text_tasks/official/fipi_2026_text_tasks.txt`
- `materials/by-topic/03_equations/theory/equations_locator.md`

Practice locators:

- `materials/by-topic/02_text_tasks/practice/fipi_open_bank_2026_09_applied_tasks.md`
- `materials/by-topic/02_text_tasks/practice/fipi_open_bank_2026_10_text_tasks.md`
- `materials/by-topic/02_text_tasks/practice/fipi_open_bank_2026_16_financial_tasks.md`

### Stage 5: Geometry Part 1

Goal:

- make standard geometry short-answer lines automatic.

Main lines:

- `1`: planimetry 1;
- `2`: vectors;
- `3`: stereometry 1.

Theory locators:

- `materials/by-topic/07_geometry/theory/planimetry_locator.md`
- `materials/by-topic/07_geometry/theory/stereometry_locator.md`

Practice locators:

- `materials/by-topic/07_geometry/practice/fipi_open_bank_2026_01_planimetry_1.md`
- `materials/by-topic/07_geometry/practice/fipi_open_bank_2026_02_vectors.md`
- `materials/by-topic/07_geometry/practice/fipi_open_bank_2026_03_stereometry_1.md`

### Stage 6: Mixed Part 1 Automation

Goal:

- solve tasks `1-12` in mixed order without topic labels.

Rules:

- every session includes mixed short-answer practice;
- every repeated error goes to `state/error-log.md`;
- if a line falls below threshold, return to blocked practice for that line.

### Stage 7: First Extended-Answer Extension

Goal:

- add high-yield part 2 lines after part 1 is stable.

Main lines:

- `13`: equation with root selection;
- `15`: inequality;
- `16`: financial/text extended task.

Practice locators:

- `materials/by-topic/03_equations/practice/fipi_open_bank_2026_13_equations_2.md`
- `materials/by-topic/04_inequalities/practice/fipi_open_bank_2026_15_inequalities.md`
- `materials/by-topic/02_text_tasks/practice/fipi_open_bank_2026_16_financial_tasks.md`

### Stage 8: Geometry Extension

Goal:

- add geometry part 2 only after geometry part 1 is stable.

Main lines:

- `14`: stereometry 2;
- `17`: planimetry 2.

Practice locators:

- `materials/by-topic/07_geometry/practice/fipi_open_bank_2026_14_stereometry_2.md`
- `materials/by-topic/07_geometry/practice/fipi_open_bank_2026_17_planimetry_2.md`

### Stage 9: Advanced Optional

Main lines:

- `18`: parameters;
- `19`: nonstandard tasks.

These are not part of the initial automation MVP.

## Plan Correction Rule

Use `docs/student-journal-and-plan-loop.md`.

Do not move to the next stage only because the calendar says so. Move when evidence in `state/topic-mastery.md`, `state/error-log.md`, and `state/progress-log.md` supports it.
