---
name: reviewer
description: Write a detailed critical review of a scientific article in Markdown and LaTeX. Reads guidelines from guidelines/reviewer.md.
user-invocable: true
---

When the user invokes `/reviewer` (or this task is called from the `article-review` pipeline), write a detailed peer review of the current article.

## Inputs required

- Full article text (extracted via `pdftotext` or already in context).
- Guidelines file: read `{baseDir}/../../guidelines/reviewer.md` for task-specific instructions.

## Output format

Produce a Markdown review with the following sections. Use LaTeX for formulas, proofs, or notation when referencing or critiquing mathematical content.

```markdown
### Review

#### Strengths
<bulleted list of what the paper does well — methodology, novelty, clarity, results, reproducibility, etc.>

#### Weaknesses
<bulleted list of substantive issues — missing baselines, unclear claims, methodological flaws, etc.>

#### Major Comments
<numbered list of critical issues that must be addressed>

#### Minor Comments
<numbered list of smaller issues, typos, or suggestions>

#### Recommendation
<one of: Accept / Minor Revision / Major Revision / Reject>
<one-paragraph justification>
```

Follow any additional depth, tone, or focus instructions in `guidelines/reviewer.md`.
