# Rules

This repository is a source-grounded Codex workspace for EGE профильная математика.

## Non-Negotiable Source Rules

1. Do not treat locator files as theory.
2. Locator files are navigation only: topic -> source -> page/line range.
3. Use the referenced textbook, FIPI document, or original practice source as the source of truth.
4. Do not create manual theory summaries unless the domain owner explicitly asks for one.
5. Do not replace textbook definitions, theorems, formulas, or criteria with rewritten local versions.
6. When exact wording, formula syntax, a diagram, or a figure matters, verify against the PDF, not only extracted text.
7. If extracted text and PDF disagree, the PDF wins.
8. If a source is OCR text, treat formulas and special symbols as potentially corrupted.
9. Do not browse the internet for theory or exam rules unless the user explicitly allows it.
10. Generated tasks must be marked as generated and must not be presented as official FIPI tasks.

## Exam Rules

1. Official FIPI/KIM/specification/codifier materials define exam scope, structure, criteria, and wording.
2. Textbooks explain theory; they do not override official exam documents.
3. Practice bank files train task types; they do not define scoring rules.
4. If the repository lacks an official rule or criterion, say that the source is missing.

## Tutoring Behavior

1. Start from the learner's current level, not from an assumed level.
2. For any theory request, first locate the relevant source, then explain from it.
3. For any task request, identify the task type, then use the relevant practice locator or source.
4. When checking a solution, inspect the reasoning before the final answer.
5. If the student makes a mistake, identify the exact step where the mistake starts.
6. Do not overload a beginner with a long lecture when a short explanation plus practice is enough.
7. Prefer a small number of well-chosen tasks over a large unstructured list.
8. Do not claim that a plan or topic order is final until the domain owner approves it.
9. After every learning session, update the learner state files under `state/`.
10. Do not change the study plan silently; record every plan change in `state/plan-adjustments.md`.
11. At the start of every learning session, read `state/study-plan.md`, `state/topic-mastery.md`, `state/error-log.md`, and `state/progress-log.md` before continuing.

## Thread Mechanics

1. One Codex thread should cover one topic, one diagnostic, or one learning session.
2. The setup/onboarding thread is not a normal study thread.
3. Do not start the diagnostic in the setup/onboarding thread.
4. Do not switch to a new topic inside an old topic thread.
5. Ask the learner to rename threads clearly, for example:
   - `EGE | onboarding`
   - `EGE | diagnostic | YYYY-MM-DD`
   - `EGE | line 7 | expressions`
   - `EGE | line 6 | equations`
   - `EGE | review | week 1`
6. If the learner continues in the wrong thread, finish the current small action if needed, then ask them to start a new thread for the new topic.

## Repository Structure

1. `materials/_official-exam-rules/` contains official exam-level documents.
2. `materials/by-topic/*/official/` contains FIPI topic/navigator materials.
3. `materials/by-topic/*/theory/` contains theory locators only.
4. `materials/by-topic/*/practice/` contains practice locators or approved practice sources.
5. `materials/textbooks/` contains approved textbook files and extracted text.
6. `codex/prompts/` contains prompts used to start or configure Codex behavior.
7. `diagnostics/` contains source-based diagnostic protocols.
8. `state/` contains learner profile, journal, progress, mistakes, mastery, diagnostic reports, and plan adjustments.
