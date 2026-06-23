---
name: category-grader
description: Grade the article on four categories — Quality, Clarity, Significance, Originality — using numerical scales defined in guidelines/.
user-invocable: true
---

When the user invokes `/category-grader` (or this task is called from the `article-review` pipeline), produce numerical grades for four categories.

## Inputs required

- Full article text (extracted via `pdftotext` or already in context).
- Scale files — read each before grading:
  - `{baseDir}/../../guidelines/quality-scale.md`
  - `{baseDir}/../../guidelines/clarity-scale.md`
  - `{baseDir}/../../guidelines/significance-scale.md`
  - `{baseDir}/../../guidelines/originality-scale.md`

## Output format

```markdown
### Category Grades

| Category     | Score | Justification |
|--------------|-------|---------------|
| Quality      | X/Y   | <one sentence anchored to the scale> |
| Clarity      | X/Y   | <one sentence anchored to the scale> |
| Significance | X/Y   | <one sentence anchored to the scale> |
| Originality  | X/Y   | <one sentence anchored to the scale> |
```

**Rules:**
- `X` and `Y` come from the respective scale file. Do not invent a scale.
- Each justification must name a specific aspect of the paper that drove the score.
- If the scale file is still a placeholder (not yet filled in by the user), write `SCALE NOT CONFIGURED` in the Score column and skip grading for that category.
