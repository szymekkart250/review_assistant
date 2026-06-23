---
name: article-review
description: Run the full scientific article review pipeline on one article directory or a parent directory of multiple articles. Produces a review_report.md in each article directory.
user-invocable: true
---

When the user invokes `/article-review <path>`, perform the following pipeline:

## Step 1 — Discover articles

Use bash to determine whether `<path>` is a single article directory or a multi-article parent:
```bash
find "<path>" -maxdepth 2 -name "*.pdf" | sort
```

- If only one PDF is found directly in `<path>`, treat `<path>` as a single article.
- If PDFs are found in subdirectories of `<path>`, process each subdirectory as a separate article.

## Step 2 — For each article directory

### 2a. Extract PDF text
```bash
pdftotext -layout "<article-dir>/<file>.pdf" "/tmp/<article-id>_text.txt"
wc -l "/tmp/<article-id>_text.txt"
```
Read `/tmp/<article-id>_text.txt`. If it is very long, read it in sections: abstract + intro first, then methods, results, discussion, conclusion, appendix.

### 2b. Handle supplementary ZIP (optional)
If a `.zip` file exists in the article directory:
```bash
unzip -o "<article-dir>/<file>.zip" -d "/tmp/<article-id>_supplementary/"
ls -lR "/tmp/<article-id>_supplementary/"
```
Note the key files found (e.g., code language, datasets, media formats).

### 2c. Load all guidelines
Read each file in `{baseDir}/../../guidelines/` using the `read` tool. These files contain user-defined task instructions and scales.

### 2d. Run review tasks sequentially

Execute each task in order, keeping results in memory:

1. **Summarizer** — follow instructions in `guidelines/summarizer.md`
2. **Reviewer** — follow instructions in `guidelines/reviewer.md`
3. **Category Graders** — apply scales from `guidelines/quality-scale.md`, `guidelines/clarity-scale.md`, `guidelines/significance-scale.md`, `guidelines/originality-scale.md`
4. **Questioner** — follow instructions in `guidelines/questioner.md`
5. **Limitations Assessor** — follow instructions in `guidelines/limitations.md`
6. **Paper Grader** — apply scale from `guidelines/paper-grade-scale.md`
7. **Confidence Grader** — apply scale from `guidelines/confidence-scale.md`
8. **Ethical Assessor** — apply checklist from `guidelines/ethical-checklist.md`
9. **Formatting Assessor** — apply checklist from `guidelines/formatting-guidelines.md`

## Step 3 — Compile and write the final report

Write the complete report to `<article-dir>/review_report.md` using this template:

```markdown
# Review Report: <Paper Title>

**Article ID:** <article directory name>
**Date:** <current date in YYYY-MM-DD>
**Reviewer model:** <model name>

---

## 1. Summary

<output of summarizer task>

---

## 2. Review

<output of reviewer task>

---

## 3. Category Grades

| Category     | Score | Justification |
|--------------|-------|---------------|
| Quality      | X/Y   | ...           |
| Clarity      | X/Y   | ...           |
| Significance | X/Y   | ...           |
| Originality  | X/Y   | ...           |

---

## 4. Questions for Authors

<output of questioner task>

---

## 5. Limitations

<output of limitations assessor task>

---

## 6. Paper Grade

**Overall grade:** X/Y

<justification paragraph>

---

## 7. Reviewer Confidence

**Confidence:** X/Y

<self-assessment>

---

## 8. Ethical Assessment

<checklist output from ethical assessor>

---

## 9. Formatting Assessment

<checklist output from formatting assessor>
```

After writing the file, confirm the path to the user.

## Notes

- All free text uses GitHub-flavored Markdown. Mathematical expressions use LaTeX: `$...$` inline, `$$...$$` display.
- If the PDF text extraction fails (scanned PDF), note this in the report and attempt OCR via `tesseract` if available.
- For multi-article runs, repeat Steps 2–3 for each article before moving on.
