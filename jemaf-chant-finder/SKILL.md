---
name: jemaf-chant-finder
description: Use this skill to find hymn numbers from jemaf.fr (JEM, AF, ATG collections). Provide a list of hymn titles, and the skill will return the corresponding numbers or clearly indicate if a hymn is not found.
---

# Find Hymn Numbers on jemaf.fr

## Instructions

This skill searches for hymn numbers in the **JEM** (J'aime l'Éternel), **AF** (Ailes de la Foi), or **ATG** (À Toi la Gloire) collections on [jemaf.fr](https://jemaf.fr).

### Input
Provide a **list of hymn titles** to search for.

### Process
For each hymn title:
1. Perform a web search on jemaf.fr using the **exact title** in quotes.
2. Look for results with titles matching patterns like JEM\d+, AF\d+, or ATG\d+.
3. If found, extract the hymn number. If multiple matches exist, select the most relevant one.
4. If not found, explicitly state: **"Not found on jemaf.fr"**.

### Output Format
Return a markdown list with clear results:
```markdown
- Hymn Title 1 → **JEM123**
- Hymn Title 2 → **AF456**
- Hymn Title 3 → **Not found on jemaf.fr**
```

## Search Tips
- Use **exact match** with quotes: `"Hymn Title" site:jemaf.fr`.
- If exact search fails, try without quotes or with variations of the title.
- Manually verify results if needed to confirm the match.
- Supported collections: **JEM**, **AF**, **ATG**.

## Example
**Input:**
```
C'est par la grâce que nous venons
Sa grâce est plus grande
Devant le trône
```

**Output:**
```markdown
- C'est par la grâce que nous venons → **JEM563**
- Sa grâce est plus grande → **Not found on jemaf.fr**
- Devant le trône → **JEM739**
```
