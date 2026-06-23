---
name: questioner
description: Generate insightful questions for the authors of a scientific article. Reads guidelines from guidelines/questioner.md.
user-invocable: true
---

When the user invokes `/questioner` (or this task is called from the `article-review` pipeline), generate a list of questions directed at the authors.

## Inputs required

- Full article text (extracted via `pdftotext` or already in context).
- Guidelines file: read `{baseDir}/../../guidelines/questioner.md` for instructions on number, type, and depth of questions.

## Output format

```markdown
### Questions for Authors

1. <question — may reference specific sections, figures, tables, or equations using LaTeX where needed>
2. <question>
3. <question>
...
```

**Rules:**
- Questions must be specific, not generic ("Why did you choose X over Y given Z?", not "Why did you choose your method?").
- Mathematical references use LaTeX: `$...$` inline, `$$...$$` display.
- Follow any instructions in `guidelines/questioner.md` regarding category (clarification, reproducibility, generalization, ethics, etc.) and total count.
