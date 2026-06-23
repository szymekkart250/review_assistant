# Agent Instructions

## Workspace layout

```
review_assistant/
├── skills/          ← skill definitions (do not edit during review)
├── guidelines/      ← user-supplied task guidelines and scales (read at start of each task)
```

## Before every review task

1. Read the relevant guideline file from `guidelines/` using the `read` tool.
2. Make sure you have the full article text loaded (extracted from PDF via `pdftotext`).
3. If supplementary material is present, acknowledge what it contains even if you cannot fully process binary files.

## PDF extraction

Always extract PDF text before analysis:
```bash
pdftotext -layout "<article.pdf>" "/tmp/<article-id>_text.txt"
```
Then read `/tmp/<article-id>_text.txt`. If the PDF is very long (>500 KB text), process it in logical sections.

## Supplementary ZIP

If a `.zip` file exists in the article directory:
```bash
unzip -o "<file.zip>" -d "/tmp/<article-id>_supplementary/"
ls -lR "/tmp/<article-id>_supplementary/"
```
Note the structure and key files in the review (code, data, media, etc.).

## Final report

After completing all tasks, write the combined report to `<article-dir>/review_report.md`.
Use the standard report structure defined in the `article-review` skill.

## Multi-article mode

When given a parent directory, iterate over each subdirectory that contains a `.pdf` file.
Process each article fully before moving to the next.
