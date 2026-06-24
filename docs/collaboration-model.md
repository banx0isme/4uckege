# Collaboration Model

This repository is built by two roles.

## Domain Owner

The domain owner understands the exam and owns all EGE-specific decisions:

- what the target score actually requires;
- which task lines matter for the selected track;
- what order of topics is pedagogically sane;
- what counts as a "gentleman's set" for 80+;
- how to interpret common mistakes;
- which materials are trustworthy enough;
- which unofficial practices are acceptable;
- which shortcuts are useful and which are harmful.

Codex must not overrule the domain owner on EGE methodics.

## Technical Owner

The technical owner structures the system:

- repository layout;
- source registry;
- onboarding flow;
- prompt architecture;
- retrieval policy;
- local state files;
- public README;
- reproducible setup;
- GitHub packaging;
- future automation paths.

The technical owner can propose curriculum structure, but those proposals remain draft until the domain owner approves them.

## Working Rule

Every EGE-specific artifact must have one of these statuses:

- `draft_by_technical_owner`
- `needs_domain_review`
- `approved_by_domain_owner`
- `rejected_by_domain_owner`
- `official_source`

## What Codex Should Do

Codex should:

- ask for domain clarification when EGE context is uncertain;
- mark assumptions explicitly;
- keep official sources separate from expert notes;
- keep user/domain-owner decisions in a reviewable file;
- avoid presenting generated curriculum as authoritative.

## Domain Review Artifacts

Use:

```text
docs/domain-decisions.md
docs/domain-review-checklist.md
curriculum/ege-profile-math-80-plus.yaml
```

The domain owner should approve or rewrite the curriculum before it is presented as a public study program.

