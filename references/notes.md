# Course Notes

Use this workflow for lectures, tutorials, labs, and knowledge indexes.

## Separate Sessions

Create one note per actual teaching session, normally under `notes/lecture/`, `notes/tutorial/`, or `notes/lab/`. Use stable names such as `lecture-01-introduction.md`.

When one session has multiple source files, combine them into one note only when dates, titles, or course context show that they are parts of the same session. Preserve part boundaries as headings and cite every source file. Never merge two distinct sessions into one note.

## Extract Knowledge, Not Slide Text

Organize each note around the engineering reasoning chain when relevant:

`problem -> model -> assumptions and constraints -> method -> implementation -> verification -> interpretation -> limitations`

Capture:

- definitions, variables, units, formulas, derivations, and validity conditions;
- data flow, control flow, state transitions, timing, interfaces, and failure behavior;
- algorithms, complexity, memory, concurrency, and implementation constraints;
- hardware/software responsibilities and integration assumptions;
- latency, throughput, power, area, memory, accuracy, reliability, and cost trade-offs;
- simulation, measurement, test setup, observed results, and sources of error;
- instructor emphasis, common mistakes, and links to tutorials, labs, assessments, or projects.

Do not copy decorative slides, biographies, schedules, or grading rules into the knowledge note. Route those items to `list.md` when actionable.

## Inline Questions For Annotation

Place a question immediately after the relevant paragraph:

```markdown
> [!QUESTION] Q-<course>-<session>-<number>
> **Context:** Why this issue matters here.
> **Question:** One specific, answerable question.
> **Status:** Open
> **Reader annotation:**
```

Use questions for a missing derivation, unstated assumption, ambiguous interface, conflict between sources, unexplained experimental result, or an important claim that still needs verification. First answer anything that is already resolvable from the supplied material. Change `Status` and add the answer when the reader resolves a question; do not erase useful decision history.

## `list.md`

Maintain one course-root `list.md` for non-knowledge requirements. Use only sections that have content:

```markdown
# Course Requirements

## Assessments
- [ ] <item>
  - Weight:
  - Deadline:
  - Submission:
  - Required artifacts:
  - Status:
  - Source:
  - Last verified:

## Attendance
- Requirement:
- Absence procedure:
- Penalty:
- Source:

## Exam Rules
- Coverage:
- Allowed materials:
- Sheet constraints:
- Source:

## Project And Team Rules
- Team:
- Milestones:
- Individual contribution evidence:

## Open Administrative Questions
- [ ] Question:
  - Asked to:
  - Answer:
  - Status:
```

Do not infer blank values. Mark missing information as `Not stated` or an open administrative question, with its impact.

## Quality Check

Check that the note is independently understandable, source-linked, technically correct, and distinct from adjacent session notes. Update a knowledge index only with links and concept relationships; do not duplicate full explanations there.
