# Gentleman Set Start Diagnostic

Status: draft. Domain owner must approve task choice and scoring interpretation.

Purpose: quickly identify the learner's starting point across the core "джентльменский набор" lines before building the first study plan.

This diagnostic is source-based. Do not generate replacement tasks for it.

## Sources

Primary practice source:

- PDF: `materials/inbox/4ege_fipi_open_bank_profile_math_v5_2026-06-03.pdf`
- Extracted text: `materials/inbox/4ege_fipi_open_bank_profile_math_v5_2026-06-03.txt`
- Full practice index: `materials/by-topic/practice-index-fipi-open-bank-2026.md`

These are locators. When conducting the diagnostic, open the source task and show the learner the task from the source. Do not treat this file as a copied task bank.

## Mode

Default mode: diagnostic, not exam simulation.

Rules:

1. Run one task at a time.
2. Do not show the answer before the learner attempts the task.
3. Ask the learner to write reasoning, not only the final number.
4. If the learner is stuck, give at most one small hint and mark the task as hinted.
5. Record time, confidence, hints, and mistake type.
6. After all 12 tasks, update the learner state files and propose the first plan correction.

Recommended timing:

- Flexible mode for a zero-start learner: no hard cutoff, but record time per task.
- Exam-like mode later: 90-120 minutes for all 12 short-answer tasks.

## Diagnostic Set

Use one source task from each part 1 line.

| Step | EGE line | Task ID | Topic | Source locator | Text start | Answer source |
|---:|---:|---|---|---|---:|---|
| 1 | 7 | `Задача 7.1` | Вычисления и преобразования | `materials/by-topic/01_expressions/practice/fipi_open_bank_2026_07_expressions_transformations.md` | `1974` | answer section lines `21126-21205` |
| 2 | 6 | `Задача 6.1` | Уравнения 1 | `materials/by-topic/03_equations/practice/fipi_open_bank_2026_06_equations_1.md` | `1847` | answer section lines `21062-21125` |
| 3 | 8 | `Задача 8.1` | Производная и график | `materials/by-topic/05_functions_derivatives_integrals/practice/fipi_open_bank_2026_08_derivative_graph.md` | `2245` | answer section lines `21206-21269` |
| 4 | 11 | `Задача 11.1` | Анализ графика | `materials/by-topic/05_functions_derivatives_integrals/practice/fipi_open_bank_2026_11_graph_analysis.md` | `3364` | answer section lines `21433-21496` |
| 5 | 12 | `Задача 12.1` | Поиск экстремума | `materials/by-topic/05_functions_derivatives_integrals/practice/fipi_open_bank_2026_12_extremum_search.md` | `3637` | answer section lines `21497-21579` |
| 6 | 4 | `Задача 4.1` | Вероятность 1 | `materials/by-topic/06_probability_statistics/practice/fipi_open_bank_2026_04_probability_1.md` | `1473` | answer section lines `20930-21006` |
| 7 | 5 | `Задача 5.1` | Вероятность 2 | `materials/by-topic/06_probability_statistics/practice/fipi_open_bank_2026_05_probability_2.md` | `1724` | answer section lines `21007-21061` |
| 8 | 9 | `Задача 9.1` | Прикладная задача | `materials/by-topic/02_text_tasks/practice/fipi_open_bank_2026_09_applied_tasks.md` | `2496` | answer section lines `21270-21346` |
| 9 | 10 | `Задача 10.1` | Текстовая задача | `materials/by-topic/02_text_tasks/practice/fipi_open_bank_2026_10_text_tasks.md` | `3002` | answer section lines `21347-21432` |
| 10 | 1 | `Задача 1.1` | Планиметрия 1 | `materials/by-topic/07_geometry/practice/fipi_open_bank_2026_01_planimetry_1.md` | `185` | answer section lines `20727-20806` |
| 11 | 2 | `Задача 2.1` | Векторы | `materials/by-topic/07_geometry/practice/fipi_open_bank_2026_02_vectors.md` | `770` | answer section lines `20807-20846` |
| 12 | 3 | `Задача 3.1` | Стереометрия 1 | `materials/by-topic/07_geometry/practice/fipi_open_bank_2026_03_stereometry_1.md` | `882` | answer section lines `20847-20929` |

The order follows the current MVP logic: start with algebra/calculation and functions, then probability/text tasks, then geometry. This is intentional for a zero-start learner.

## Scoring

Use this diagnostic scoring in addition to the final answer correctness.

| Score | Meaning |
|---:|---|
| 2 | Correct without hint; reasoning is mostly clean. |
| 1 | Correct with a hint, or method is mostly right but has a local error. |
| 0 | Incorrect, no stable method, or task could not be started. |

Add tags where relevant:

- `arithmetic`
- `formula`
- `definition`
- `model`
- `graph`
- `geometry`
- `probability`
- `time`
- `attention`
- `unknown-theory`

## Required Session Output

After the diagnostic, write a compact report with:

1. line-by-line score;
2. exact recurring weak spots;
3. topics that can be skipped or shortened;
4. first two-week focus;
5. whether the learner should start from Stage 1 as planned or needs a pre-stage arithmetic/algebra block.

Then update:

- `state/diagnostic-report.md`
- `state/learner-profile.md`
- `state/study-plan.md`
- `state/student-journal.md`
- `state/error-log.md`
- `state/progress-log.md`
- `state/topic-mastery.md`

If the plan changes because of the diagnostic, also update:

- `state/plan-adjustments.md`

## Start Command For A New Thread

Use this in a new Codex thread after onboarding:

```text
Начинаем стартовую диагностику джентльменского набора.

Прочитай RULES.md, state/README.md, state/learner-profile.md, state/study-plan.md, state/topic-mastery.md, state/error-log.md, state/progress-log.md и diagnostics/gentleman-set-diagnostic.md.

Проведи диагностику строго по одному заданию за раз. Не показывай ответы до моей попытки. После диагностики обнови state-файлы и предложи первый учебный фокус.
```
