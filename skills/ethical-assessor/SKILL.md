---
name: ethical-assessor
description: Assess the ethical aspects of a scientific article using a checklist defined in guidelines/ethical-checklist.md.
user-invocable: true
---

When the user invokes `/ethical-assessor` (or this task is called from the `article-review` pipeline), assess the paper against an ethical checklist.

## Inputs required

- Full article text (extracted via `pdftotext` or already in context).
- Checklist file: read `{baseDir}/../../guidelines/ethical-checklist.md` for the list of items to check.

## Output format

```markdown
### Ethical Assessment

| # | Item | Status | Notes |
|---|------|--------|-------|
| 1 | <checklist item> | ✅ Pass / ❌ Fail / ⚠️ Unclear / N/A | <brief note> |
| 2 | ... | ... | ... |

**Summary:** <one paragraph summarizing the ethical standing of the paper and any concerns>
```

**Rules:**
- Every item in `guidelines/ethical-checklist.md` must appear in the table. Do not skip items.
- Use ✅ when the paper explicitly or clearly satisfies the item, ❌ when it clearly fails, ⚠️ Unclear when evidence is insufficient, and N/A when the item does not apply to this type of work.
- If the checklist file is still a placeholder, output `CHECKLIST NOT CONFIGURED` and skip the assessment.
- Note any concerns that are not covered by the checklist in the Summary paragraph.
