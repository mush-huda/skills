---
name: save-note
description: Saves or updates markdown notes in the user's personal knowledge base, checks for existing notes to avoid duplicates, and keeps an INDEX.md up to date. Use when the user asks to save knowledge, add to their notes or knowledge base, store an explanation or research summary as a note, or agrees to save after an explanation.
---

# Save note

Notes live in topic folders inside the user's knowledge base directory. An `INDEX.md` at the root lists every note.

## Find the knowledge base

- Use `NOTES_DIR` from the environment (if set), or the directory the user has configured or named (in a rule, in the request, or earlier in the chat).
- If none is set or known, ask where to store notes on first use. Suggest a default such as `~/notes` or `./docs`.
- Remember the answer for the rest of the session.

## Before writing

1. Read `INDEX.md` and list the existing `###` sections and files.
2. If `INDEX.md` does not exist yet, offer to initialize the folder and create a starter `INDEX.md` (see the format below). Wait for the user to agree before creating anything.
3. Deduplication: search the knowledge base for the same topic (INDEX blurbs, filenames, and a quick content search on likely keywords from the note title).
4. If a close match exists, tell the user the path and ask: **update** that file, **create a new** file, or **skip**.

Do not overwrite an existing file until the user confirms an update.

## Choose folder and filename

- Prefer an existing section and folder that already match the topic (e.g. `architecture/`, `databases/`, `auth/`).
- If nothing fits, ask the user for the new folder name and the new file name in a single confirmation step. Offer suggestions for both. Follow this convention for file names: kebab-case, `.md` only.
- Create a new `### Section title` in `INDEX.md` for a new folder.
- Create the file after the user confirms.

## Note content

- Use clear markdown headings. Keep the same tone as the source (e.g., an explanation or research summary).
- At the top, always add a `## Summary`. Keep it short and concise.
- Keep formatting clean and avoid overusing **bold** text in body paragraphs.
- Link paths or URLs you relied on when relevant.

## Update INDEX.md

For each note, add or refresh one bullet under the right `###` section:

```markdown
- `filename.md`: One sentence describing what the note covers
```

- New section: add `### Title`, then bullets. Remove `_No documents yet._` under that section if present.
- After an update, change the blurb only if the note's scope changed.

Starter `INDEX.md` for a first run:

```markdown
# Knowledge base index

### Section title

_No documents yet._
```

## After saving

Tell the user the file path and which INDEX section was updated.
