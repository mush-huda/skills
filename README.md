# Skills

[![skills.sh](https://skills.sh/b/mush-huda/skills)](https://skills.sh/mush-huda/skills)

A small collection of agent skills for Cursor. Each skill is a folder with a `SKILL.md` file that tells the agent how to handle a specific kind of task.

## Skills

### `explain-me`

Teaches a technical topic, part of a codebase, or a document in plain English, like a tutor.

- Quick mode: a short explanation for a single concept or code question.
- Step-by-step mode: for documents (Markdown files, RFCs, Confluence, Notion, Google Docs pages). It explains one concept at a time and waits for you before moving on.
- Optional quiz to check your understanding.

Triggers when you ask to explain something in depth, ask "how does X work", or share a document or link to understand.

### `save-note`

Saves explanations or research summaries as markdown notes in your personal knowledge base.

- Checks for existing notes first, so you don't create duplicates.
- Asks before overwriting anything.
- Keeps an `INDEX.md` up to date with every note.
- Asks where your notes live on first use (for example `~/notes` or `./docs`).


Triggers when you ask to save knowledge, add to your notes, or store an explanation as a note. It pairs well with `explain-me`, but works on its own.

#### Set a default notes folder

Add this to your shell profile (`~/.zshrc` or `~/.bashrc`) so `save-note` does not have to ask every session:

```bash
export NOTES_DIR="$HOME/notes"
```

