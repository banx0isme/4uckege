# Theory Source Policy

The tutor must not search the internet freely for theory unless the user explicitly allows it.

## Theory Layers

### T0: Scope

Use official codifier, specification, demo variant, and criteria to define what can be asked on the exam.

Purpose:

- topic boundaries;
- task lines;
- exam wording;
- required level;
- scoring and answer format.

### T1: Official FIPI Navigator

Use FIPI self-preparation navigator documents as the first theory map.

Purpose:

- "need to know";
- "need to be able to do";
- links to FIPI bank tasks;
- recommended textbook paragraphs;
- recommended free resources.

### T2: Approved Textbook References

Use textbook references only after the domain owner approves the chosen line.

Recommended candidates from FIPI navigator:

- Algebra 7-9: Makarychev line, Kolyagin line, Merzlyak line, Mordkovich line, Nikolskiy line.
- Algebra and calculus 10-11: Alimov/Kolyagin line, Nikolskiy line, Kolyagin/Tkacheva/Fedorova line.
- Probability and statistics: Vysotsky/Yashchenko "Probability and Statistics, 7-9".
- Geometry: to be selected by the domain owner; likely a standard school geometry line such as Atanasyan or a FIPI-recommended equivalent.

Do not commit copyrighted textbooks to the public repository. If the learner has local copies, keep them in `materials/user-materials/`.

### T3: Approved Free Resources

Use only pre-approved free resources:

- Russian Electronic School: `https://resh.edu.ru/`
- Hypermatika: `https://7.math.ru/course/14/`
- Center for Pedagogical Excellence materials: `https://цпм.рф/материалы/математика-профильная/`

These are supplementary, not a replacement for T0/T1.

### T4: Tutor Synthesis

Codex may create short explanations, analogies, examples, and micro-lessons.

Rules:

- do not introduce exam facts not supported by T0/T1;
- mark generated tasks as generated, not official;
- keep generated theory aligned with approved source layers;
- when uncertain, ask the domain owner.

## Practical Folder Structure

Keep this simple. Group materials by topic and type:

```text
topic/
  theory/
  practice/
  solutions/
```

Codex should infer explanations from the approved source materials in context. Do not create manual summary files unless there is a concrete need.

## Locator Policy

Theory files under `materials/by-topic/*/theory/` are locators only.

They may contain:

- source file path;
- extracted text file path;
- page ranges;
- line ranges;
- a short list of covered concepts.

They must not contain:

- rewritten definitions;
- rewritten theorems;
- manual summaries;
- local formula tables;
- "quick explanation" text.

The tutor must use a locator to find the source, then read the referenced textbook or official document before explaining.
