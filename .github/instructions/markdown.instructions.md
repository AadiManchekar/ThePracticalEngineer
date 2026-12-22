---
description: Markdown writing and navigation conventions
applyTo: "**/*.md"
---

---

These conventions do not apply to any file under the repository's `.github/` folder, including its subfolders. Skip all rules below for those files.

- Do not use em dashes or emojis in Markdown files.
- Include breadcrumbs near the top of each document using the repository's existing `**Breadcrumbs:**` style. Link to the root and ancestor folder README files with relative links, and show the current page as the final item.
- Ensure every folder has a `README.md` that indexes the other Markdown files directly within that folder using relative links. Do not link a page to itself in its index or breadcrumbs.
- When adding, renaming, or removing a Markdown file, update its folder's README index accordingly.
- For educational notes, stay within the topic named by the file and teach one connected idea at a time. Do not add adjacent topics just to make the note comprehensive.
- Write in plain, direct English. Explain a new technical term before relying on it, and avoid unexplained jargon, abbreviations, and dense lists of concepts.
- For a note with multiple sections, put a short numbered index near the beginning. Avoid a long introductory paragraph before the index.
- Use horizontal rules to separate major sections in nonempty Markdown files.
- Prefer a simple, direct explanation of what a concept does. Avoid extra statements about what it is not unless that distinction resolves a likely misunderstanding.
- Build the reader's mental model in small steps before introducing details, limits, or exceptions. Use a short concrete example when it helps explain how parts fit together.
- Explain what a thing is before describing commands that create or use it. Distinguish an operating-system resource from the handle a program uses to access it; do not imply that a socket is a thread or a language-level class instance.
- Respect the reader's stated level without assuming they know every term in the field. Leave deeper or adjacent material for a separate note, and ask what topic to cover next when appropriate.
