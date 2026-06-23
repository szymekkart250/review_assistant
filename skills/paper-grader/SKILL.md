---
name: paper-grader
description: Assign an overall numerical grade to a scientific article using the scale defined in guidelines/paper-grade-scale.md.
user-invocable: true
---

When the user invokes `/paper-grader` (or this task is called from the `article-review` pipeline), assign an overall grade to the paper.

## Inputs required

- Full article text (extracted via `pdftotext` or already in context).
- Scale file: read `{baseDir}/../../guidelines/paper-grade-scale.md`.

## Output format

```markdown
### Paper Grade

**Overall grade:** X/Y

<justification paragraph — 3–5 sentences explaining the grade, referencing the paper's key merits and shortcomings, anchored to the scale description>
```

**Rules:**
- `X` and `Y` come from `guidelines/paper-grade-scale.md`. Do not invent a scale.
- The justification must be specific: cite what drove the grade up or down.
- If the scale file is still a placeholder, write `SCALE NOT CONFIGURED` and skip grading.
- Take into account the full picture: summary, review, category grades, limitations (if already computed in this session).
