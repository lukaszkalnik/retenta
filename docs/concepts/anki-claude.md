# Path 2: Anki + Claude-generated content (chosen)

The chosen path, see the [overview](../concept.md). Setup files:
- [`anki/note-types.md`](../../anki/note-types.md): note types, card templates, styling, deck options;
- [`claude-project/instructions.md`](../../claude-project/instructions.md): instructions to paste into the Claude Project;
- [`anki/samples/`](../../anki/samples/): sample TSV files to test the import.

Claude writes the cards and Anki does everything else: FSRS scheduling (built
in since Anki 23.10 and in AnkiDroid), sync via AnkiWeb, typed answers, cloze and audio.

## Workflow
1. Create a Claude Project, e.g. "Deutsch". Its instructions define the note type,
   the TSV column order, tag conventions and the German conventions below.
2. Ask in a chat inside the Project, e.g. "20 cloze cards on Konjunktiv I in reported speech".
   At C1–C2 the first step is a short grammar diagnostic; its gaps go into Claude's memory and drive the batches.
3. Claude returns a TSV file (or a code block to save as `.tsv`).
4. Import it into Anki desktop (File → Import) or AnkiDroid. If the audio is
   generated outside Anki, import a `.apkg` instead, built locally from the TSV and the audio files.
5. Sync. Study on the phone.

## Note types
Three note types, defined in full in [`anki/note-types.md`](../../anki/note-types.md):
- **`Retenta PL-DE`** for words and phrases. Fields: `Polish`, `German`, `Plural`, `Forms`,
  `Example_DE`, `Example_PL`, `Notes`, `Audio`, `Mistakes`. Cards: **PL → DE** (typed, `{{type:German}}`)
  and **DE → PL** (self-graded, with audio).
- **`Retenta Cloze PL-DE`** for grammar in sentences, e.g. `Ich wohne bei {{c1::meiner}} Tante.`
  Fields: `Text`, `Polish`, `Notes`, `Mistakes`. Typed cloze (`{{type:cloze:Text}}`), one deletion per note.
- **`Retenta Idiom PL-DE`** for idioms recalled whole, where several variants can be right.
  Self-graded (not typed): the back shows the main form plus accepted `Variants`. Optional DE → PL card.

The TSV files use Anki's file headers (`#notetype`, `#deck`, `#guid column`, `#tags column`),
so import needs no manual field mapping. Each note has a stable id (`plde-…`) as its GUID.

German conventions for Claude's output:
- Nouns always with the article: `der Tisch`, `die Lampe`, `das Buch`.
- Plural in its own field: `die Tische`.
- Nouns capitalised, other words lower case. `ß` and umlauts written as such.
- Verbs: infinitive plus irregular forms where relevant (`fahren, fährt, fuhr, ist gefahren`).
- One meaning per card. Examples at the learner's level.
- Tags: `topic::…`, `grammar::dative`, `level::A2`, so cards can be filtered and reported on.

## Audio
- **Zero setup:** `{{tts de_DE:German}}` in the card template. Uses the device's
  own TTS voice, with no files and nothing to sync. Quality depends on the device.
- **High quality:** the **HyperTTS** add-on (Anki desktop) generates audio files for
  existing notes with one of these services:
  - Azure: very good neural German voices, with a free tier;
  - ElevenLabs: the most natural, paid;
  - Google Cloud TTS: good, with a free tier.
- **Free alternatives:**
  - edge-tts: Microsoft's neural voices for free, but unofficial; it could break at
    any time and is for personal use only;
  - Piper: fully offline, lower quality.
- Recorded audio is stored in the collection, syncs to AnkiDroid and plays offline.

## Feedback loop
Anki doesn't store what you typed, only the rating (Again/Hard/Good/Easy), date,
interval and time per review. So the loop combines Anki's data with mistakes you record yourself.

**During review**
- When a typed answer is wrong and you want an explanation: **flag the card red**
  (Ctrl+1 on desktop, flag menu in AnkiDroid).
- Optionally edit the note and add what you typed to the `Mistakes` field. That gives Claude
  your actual wrong answer, and the card shows it on the back from then on.

**Weekly (Anki desktop, ~1 minute)**
1. In the browser, search one of:
   - `flag:1`: cards you flagged;
   - `rated:7:1`: cards rated Again in the last 7 days;
   - `prop:lapses>=3` or `tag:leech`: cards that keep failing.
2. Select all → **Notes → Export Notes** → *Notes in Plain Text*, with tags included.
3. Upload the file to the Claude Project: "Explain my mistakes." Claude groups them by cause,
   explains each in Polish, and offers new cards (mostly cloze) for the weakest groups.
4. Import the new cards. Suspend cards Claude replaced. Remove the red flag from the cards you've covered (Ctrl+1 again).
5. Ask Claude to record the main weak points in memory.

**Later, if the weekly export feels tedious:** a small script (via the AnkiConnect add-on, or
reading the collection file while Anki is closed) could write a Markdown report: cards rated
Again this week, lapse counts, tags grouped by topic, and the `Mistakes` field.

## Missing compared with the standalone app
- Typed answers are matched exactly: a missing umlaut, `ss` for `ß` or a typo
  shows as wrong, and you rate yourself anyway.
- No error tags per review, so no automatic weakness report. The loop above is manual.
- Import is a few steps (save file → import → sync), not a share from Claude.
- No custom exercise types beyond what card templates can do (e.g. no word reordering
  without add-ons).
