---
name: summarizer
description: Summarize a scientific article in Markdown and LaTeX. Reads guidelines from guidelines/summarizer.md.
user-invocable: true
---

When the user invokes `/summarizer` (or this task is called from the `article-review` pipeline), produce a structured summary of the current article.

## Inputs required

- Full article text (extracted via `pdftotext` or already in context).
- Guidelines file: read `{baseDir}/../../guidelines/summarizer.md` for task-specific instructions.

## Output format

Produce a Markdown summary with the following sections. Include LaTeX (`$...$` or `$$...$$`) for all mathematical notation found in the paper.

```markdown
### Summary

#### Abstract
<concise restatement of the abstract in your own words>

#### Contributions
<bulleted list of the paper's stated and implicit contributions>

#### Methodology
<description of the approach, model, algorithm, or experimental design>

#### Results
<key quantitative and qualitative findings; use LaTeX for formulas/metrics where appropriate>

#### Conclusion
<main takeaways and implications stated by the authors>

#### Supplementary Material
<what the supplementary material contains, if present; otherwise: "Not provided.">
```

Follow any additional length, depth, or focus instructions in `guidelines/summarizer.md`.
