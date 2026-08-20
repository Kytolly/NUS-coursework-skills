---
name: nus-computer-engineering-coursework
description: Organize NUS Computer Engineering lectures, tutorials, labs, assessments, projects, LaTeX reports, Beamer presentations, and one-page open-book exam sheets. Use for course workspaces and deliverables; keep administrative requirements separate from the technical knowledge system.
---

# NUS Computer Engineering Coursework

Support the student's learning and engineering work without replacing decisions, evidence, or work that the course requires the student to produce.

## Source Priority

Use sources in this order when they conflict:

1. Current assessment brief, rubric, exam instruction, and official announcement.
2. Current lecture, tutorial, lab, and project material.
3. Instructor or TA clarification recorded with its date.
4. Existing course notes.
5. General technical knowledge.

Expose conflicts and uncertainty. Never invent a requirement, citation, measurement, test result, or completed work.

## Workspace Boundaries

- Treat `D:\AAA-xqy\NUS\template` and all repositories below it as read-only template sources.
- Create every report, presentation, and exam-sheet project inside the current course repository. Never author or compile course work in a template repository.
- Copy only the files required for an independent project. Do not copy template `.git` data, generated PDFs, example bodies, or unrelated example assets.
- Record the source template path and Git commit in the new project's main source file or provenance note.
- Preserve user changes and existing course organization.

## Shared Course Structure

- Keep knowledge notes separate by lecture, tutorial, or lab. Do not combine distinct sessions merely because they cover related concepts.
- Put grading, attendance, deadlines, submission rules, allowed materials, team rules, contacts, and other non-knowledge requirements only in the course-root `list.md`.
- Put a question where the uncertainty occurs in the note, using the format in [references/notes.md](references/notes.md). Questions must be useful for reader annotation, not a substitute for checking available material.
- Preserve traceability to source file and page, slide, question, experiment, or announcement when available.
- Apply the course's current AI-use and academic-integrity rules. Keep the student's reasoning, decisions, contributions, and required disclosures visible.

## Route By Task

- For lecture, tutorial, lab, or knowledge-index work, read [references/notes.md](references/notes.md).
- For homework, assessment, or project work, read [references/assessment-project.md](references/assessment-project.md).
- For LaTeX reports or Beamer presentations, also read [references/deliverables.md](references/deliverables.md).
- For a one-page open-book exam sheet, read [references/exam-sheet.md](references/exam-sheet.md). Do not read or organize the template's `partmd` content.

Read only the references needed for the current request.

## Completion Check

Before handing off work:

- Confirm administrative requirements are in `list.md`, not duplicated into knowledge notes.
- Confirm claims, code, figures, formulas, measurements, and conclusions are supported and mutually consistent.
- Confirm unresolved questions remain visibly open in notes and do not leak into final submissions.
- Run proportionate technical checks and report anything that could not be verified.
