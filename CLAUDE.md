# Retenta

A Polish → German learning setup with spaced repetition and Claude-written content.

- **Chosen path: Anki + Claude-generated content.** See [docs/concept.md](docs/concept.md)
  and [docs/concepts/anki-claude.md](docs/concepts/anki-claude.md).
- What lives here:
  - [`anki/note-types.md`](anki/note-types.md): note types, templates, styling;
  - [`claude-project/instructions.md`](claude-project/instructions.md): Claude Project instructions;
  - [`anki/samples/`](anki/samples/): sample TSV imports.
- The TSV format in `claude-project/instructions.md` must match the field order in
  `anki/note-types.md`. Change both together and update the samples.
- The other paths are parked: [standalone Android app](docs/concepts/standalone-app.md)
  and [Claude app as the tutor](docs/concepts/claude-chat.md). **Don't scaffold Android code.**
- Read the concept docs before starting any work.
- Language pair: **Polish → German**. Explanations for the learner in Polish.
- Learner level: **C1–C2 with grammar gaps.** Content targets gaps and advanced vocabulary, not basics.
- **Git:** commit and push directly to `main`. No feature branches or pull requests.
