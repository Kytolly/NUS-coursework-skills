# Assessments And Projects

## Assessment Workflow

1. Read the complete brief, rubric, provided data/code, announcements, and course AI policy.
2. Move deadlines, weights, formats, submission rules, and allowed collaboration into `list.md`.
3. Decompose each task into given information, required output, constraints, assumptions, and evidence expected by the rubric.
4. Link each task to the relevant course notes before solving it. Flag missing prerequisite knowledge.
5. Produce a reviewable plan before implementation or final prose.
6. Keep derivations, design decisions, key intermediate results, and failed approaches that materially explain the final choice.
7. Verify the result and map every rubric item to visible evidence.
8. Complete a submission audit covering files, reproducibility, citations, individual contribution, and required AI disclosure.

For code, test normal, boundary, and failure cases. For hardware or embedded work, also check reset behavior, clock and timing assumptions, overflow, resource limits, concurrency, interfaces, and differences between simulation and physical hardware. For experimental work, record configuration, versions, parameters, seeds when relevant, raw results, units, and uncertainty.

Do not fabricate execution or silently repair a questionable assumption. Ask for student confirmation on method choice, important assumptions, interpretation of results, and final submission claims.

## Project Workflow

Maintain traceability:

`requirement -> design decision -> implementation -> test -> evidence`

Use milestones with observable completion conditions. Address hardware/software boundaries, interface contracts, integration order, unit/simulation/board/system testing, performance and resource budgets, version control, team ownership, and a demo fallback proportional to project risk.

Keep implementation, experiment records, report claims, and presentation claims consistent. A polished report is not evidence that code ran or hardware worked.

## Suggested Course Layout

Adapt to an existing repository rather than reorganizing it without need:

```text
course/
|-- list.md
|-- notes/
|   |-- lecture/
|   |-- tutorial/
|   `-- lab/
|-- assessments/
|   `-- <assessment-id>/
|       |-- report/
|       |-- code/
|       |-- figures/
|       `-- results/
|-- project/
|   |-- requirements.md
|   |-- design.md
|   |-- experiments.md
|   `-- contribution-log.md
`-- presentations/
```
