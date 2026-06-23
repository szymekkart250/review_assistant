---
name: limitations-assessor
description: Identify and assess the limitations of a scientific article. Reads guidelines from guidelines/limitations.md.
user-invocable: true
---

When the user invokes `/limitations-assessor` (or this task is called from the `article-review` pipeline), produce a structured limitations assessment.

## Inputs required

- Full article text (extracted via `pdftotext` or already in context).
- Guidelines file: read `{baseDir}/../../guidelines/limitations.md` for depth, categories, and severity definitions.

## Output format

```markdown
### Limitations

#### Author-Acknowledged Limitations
<bulleted list of limitations the authors themselves state, with section references>

#### Unacknowledged Limitations
<bulleted list of limitations the reviewer identifies that the authors do not mention>

#### Severity Summary

| Limitation | Severity | Impact |
|------------|----------|--------|
| <short name> | High / Medium / Low | <one sentence> |
| ... | ... | ... |
```

**Rules:**
- Severity categories (High/Medium/Low or custom) come from `guidelines/limitations.md`. If the file is still a placeholder, use High/Medium/Low defaults.
- Use LaTeX for any mathematical content referenced when describing a limitation.
- Follow any additional instructions in `guidelines/limitations.md`.
