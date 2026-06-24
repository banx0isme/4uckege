# Architecture

This project is a Codex-native study workspace, not a custom app.

## Core Idea

Instead of building a Telegram bot, backend, database, and UI, we use Codex itself as the runtime:

```text
Repository
  -> Codex bootstrap prompt
  -> onboarding
  -> source registry
  -> curriculum
  -> learner profile
  -> study sessions
  -> progress and error logs
```

## Components

### 1. Bootstrap Prompt

`codex/prompts/START_HERE.md` tells Codex how to initialize the workspace.

### 2. Source Registry

`materials/sources/` stores trusted source metadata. The source registry should prefer links and metadata over bundled copyrighted PDFs.

### 3. User Materials

`materials/user-materials/` is ignored by policy unless the user explicitly adds files. This folder may contain textbooks, notes, scans, teacher methodics, or local PDFs.

### 4. Curriculum

`curriculum/` stores track definitions. The first track is `ege-profile-math-80-plus`.

### 5. Onboarding

`onboarding/student-onboarding.md` defines the initial question flow. The tutor must complete it before starting the program.

### 6. Learner State

Codex should create local state files during a study run:

```text
state/learner-profile.md
state/study-plan.md
state/progress-log.md
state/error-log.md
state/session-notes/
```

These files are learner-specific and should not be committed by default.

## Retrieval Strategy

Use a simple layered retrieval policy:

1. Official exam rules and criteria.
2. Official FIPI learning guidance.
3. User-provided materials.
4. User progress and error log.
5. External materials only if explicitly allowed.

For the first open-source version, full vector RAG is optional. Codex can search local files directly. A later version can add embeddings and a local vector index.

## Why This Pivot Works

The hard part is not the chat interface. The hard part is:

- source discipline;
- onboarding;
- reliable curriculum;
- error analysis;
- adaptation;
- repeatable study sessions.

This repository focuses on those parts first.

