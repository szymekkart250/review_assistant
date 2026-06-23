---
name: confidence-grader
description: Self-assess reviewer confidence for the current article using the scale defined in guidelines/confidence-scale.md.
user-invocable: true
---

When the user invokes `/confidence-grader` (or this task is called from the `article-review` pipeline), produce a self-assessment of how confident you are in the review.

## Inputs required

- Full article text (extracted via `pdftotext` or already in context).
- Scale file: read `{baseDir}/../../guidelines/confidence-scale.md`.

## Output format

```markdown
### Reviewer Confidence

**Confidence:** X/Y

<self-assessment paragraph — 2–3 sentences explaining your confidence level. Note which areas of the paper you feel expert in, which are outside your core expertise, and whether the paper references highly specialized techniques, datasets, or domain knowledge that limits certainty.>
```

**Rules:**
- `X` and `Y` come from `guidelines/confidence-scale.md`. Do not invent a scale.
- Be honest: a lower confidence score is informative, not a failure.
- If the scale file is still a placeholder, write `SCALE NOT CONFIGURED`.
