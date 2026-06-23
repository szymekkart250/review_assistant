---
name: formatting-assessor
description: Assess the formatting and presentation quality of a scientific article using guidelines from guidelines/formatting-guidelines.md.
user-invocable: true
---

When the user invokes `/formatting-assessor` (or this task is called from the `article-review` pipeline), assess the paper's formatting and presentation.

## Inputs required

- Full article text (extracted via `pdftotext` or already in context).
- Guidelines file: read `{baseDir}/../../guidelines/formatting-guidelines.md` for formatting criteria and checklist.

## Output format

```markdown
### Formatting Assessment

| # | Item | Status | Notes |
|---|------|--------|-------|
| 1 | <formatting item> | ✅ Pass / ❌ Fail / ⚠️ Unclear / N/A | <brief note> |
| 2 | ... | ... | ... |

#### Notable Formatting Issues

<bulleted list of specific formatting problems with section/page references where identifiable>

**Summary:** <one paragraph overall assessment of the paper's presentation quality>
```

**Rules:**
- Every item in `guidelines/formatting-guidelines.md` must appear in the table.
- Use LaTeX notation (`$...$`) when referencing equations in the paper.
- If the guidelines file is still a placeholder, apply a default checklist: abstract present, sections clearly titled, figures/tables captioned, references formatted consistently, equations numbered, notation defined.
- Note conference/venue-specific formatting requirements only if they are mentioned in the paper itself (e.g., "submitted to NeurIPS 2025").
