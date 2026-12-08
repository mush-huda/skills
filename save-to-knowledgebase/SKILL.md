---
name: save-local-knowledgebase
description: Saves or updates markdown notes in the personal knowledge base at ~/workspace/local_knowledgebase, checks for existing docs, and updates INDEX.md. Use when the user asks to save knowledge, add to the local knowledgebase, store an explanation as a note, or agrees to save after explain-me.
---

# Save to local knowledgebase

Root: `~/workspace/local_knowledgebase`. Notes live in topic folders; `INDEX.md` at the root lists every file.

## Before writing

1. Read `INDEX.md` and list existing `###` sections and files.
2. Deduplication: Search the KB for the same topic (INDEX blurbs, filenames, and a quick content grep on likely keywords from the note title).
3. If a close match exists, tell the user the path and ask: **update** that file, **create a new** file, or **skip**.

Do not overwrite an existing file until the user confirms an update.

## Choose folder and filename

- Prefer an existing section and folder that already match the topic (e.g. `TrueFoundry/`, `Raisin Agent Marketplace/`).
- If nothing fits, ask the user input for the name of the new folder (provide suggestions).
- Create a new `### Section title` in `INDEX.md`.
- Ask user input for the name of the new file (together with your suggestion). Follow the following convension for your suggestion: kebab-case, `.md` only.
- Create the file.

## Note content

- Use clear markdown headings; keep the same tone as the source (often an explain-me write-up).
- At the top, always add a `##Summary`. The summary should be short and concise.
- Avoid adding ** symbols because they get difficult to read.
- Link paths or URLs you relied on when relevant.

## Update INDEX.md

For each note, add or refresh one bullet under the right `###` section:

```markdown
- `filename.md`: One sentence describing what the note covers
```

- New section: add `### Title`, then bullets; remove `_No documents yet._` under that section if present.
- After an update, change the blurb only if the note’s scope changed.

## After saving

Tell the user the file path and which INDEX section was updated.
