# One-Page Open-Book Exam Sheet

Use this mode only when the current exam rules permit a one-page reference sheet. Record the exact paper size, orientation, number of sides, printing/color restrictions, and allowed generation methods in `list.md`; official exam instructions override the sample template.

## Template Boundary

Use `D:\AAA-xqy\NUS\template\NUS-sheet` as a read-only layout sample. Its current `main.tex` demonstrates an A4 landscape, 8 pt, three-column layout with compact headings, lists, formulas, color roles, and Chinese support.

Do not read, summarize, migrate, or maintain `NUS-sheet\partmd`. Do not treat `partmd` or the sample `section/*.tex` content as course knowledge. The source of truth is the course's regular lecture, tutorial, and lab notes.

Create a new project such as `exam/<exam-id>-sheet/` inside the current course repository. Copy or adapt only the required layout mechanics and branding assets. Generate new section files from the course notes; do not edit the template repository.

## Build From Notes

1. Confirm exam coverage and sheet restrictions from `list.md` and current official sources.
2. Inventory covered concepts by linking to the regular notes. Resolve source conflicts and important open questions before compression.
3. Select information by exam usefulness: definitions that disambiguate, formulas with symbols, units, and conditions, short derivation cues, decision rules, procedures, comparisons, boundary cases, common mistakes, and compact debugging checks.
4. Preserve assumptions, units, sign conventions, timing conditions, and failure cases. Never save space by making a statement misleading.
5. Use cross-links and consistent notation to avoid duplication. Prefer compact tables, annotated diagrams, and decision flows when they encode relationships better than prose.
6. Include only verified knowledge. Do not insert guessed answers or unresolved annotation questions.
7. Compile, confirm the output obeys the exact page/side limit, and render at realistic print size to check legibility.

The sheet is a compressed view of maintained notes, not a replacement note system. When a missing explanation is discovered, improve the regular note first and then regenerate or update the sheet.

## Verification

Use `xelatex` by default for the sample's `ctex` support unless the copied project establishes another working engine. Verify:

- the PDF has the permitted page count and paper dimensions;
- no content is clipped, overlapping, or outside printable margins;
- minimum text and diagram labels remain readable when printed;
- formulas, subscripts, superscripts, units, and symbols render correctly;
- coverage matches the declared exam scope;
- no sample course content, placeholders, open questions, or template artifacts remain.
