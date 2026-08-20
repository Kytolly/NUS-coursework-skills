# Reports And Presentations

Course instructions and rubrics override these defaults.

## Template Invariant

The template repositories below are read-only:

- Report: `D:\AAA-xqy\NUS\template\NUS-Report-Template-LaTex`
- Presentation: `D:\AAA-xqy\NUS\template\NUS-Latex-Beamer`

Create a new project inside the current course repository before copying template files. Verify the destination is inside the course repository and outside `D:\AAA-xqy\NUS\template`. Never author or compile in the template source.

Copy the minimum files required for an independently compilable project. Exclude `.git`, sample PDFs, screenshots, example archives, sample prose, sample figures, and author/course placeholders. Preserve attribution and license notices. Record the template path and current commit.

## LaTeX Report

The report template uses `main.tex`, `titlepage.tex`, `includes.tex`, `notation.tex`, `mybib.bib`, local style files, and required branding assets. Replace all sample problem text, authors, course metadata, citations, and figures.

Choose sections from the task and rubric rather than forcing the sample structure. A Computer Engineering report commonly needs the problem and constraints, theory or model, architecture, implementation, verification method, results, engineering trade-offs, limitations, contributions, and reproducibility details.

Every figure, table, equation, listing, waveform, and measurement needs a label, meaningful caption, in-text interpretation, and source when external. Keep units, parameters, code versions, and report claims aligned with actual evidence.

Validate with the template's default sequence unless the project changes the bibliography tool:

```text
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Render and inspect the final PDF. Resolve compilation errors, missing references, overflow, unreadable figures, stray template content, open questions, and draft comments.

## Beamer Presentation

The Beamer template uses `main.tex`, `sections/`, and the NUS logo. Replace sample title, author, institute, example sections, and images. In the copied project, `conslusion.tex` may be renamed to `conclusion.tex`; do not fix it in the template repository.

Build a presentation narrative rather than compressing report paragraphs:

`problem and constraints -> architecture or method -> implementation -> verification -> results -> trade-offs and conclusion`

Give each slide one job. Prefer legible architecture diagrams, timing diagrams, waveforms, test evidence, and result plots over dense prose. Design to the stated speaking time and reserve time for the most important evidence.

Validate with `xelatex main.tex`, then render and inspect the PDF for clipping, unreadable labels, broken references, unsupported media, and timing/slide-count mismatch. Do not allow unresolved note questions or authoring comments into the final deck.
