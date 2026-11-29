# Path 2: Anki + Claude-generated content

One of three paths under evaluation, see the [overview](../concept.md).

Claude writes the cards and Anki does everything else: FSRS scheduling (built
in since Anki 23.10 and in AnkiDroid), sync via AnkiWeb, typed answers, cloze and audio.

## Workflow
1. Create a Claude Project, e.g. "Deutsch". Its instructions define the note type,
   the TSV column order, tag conventions and the German conventions below.
2. Ask in a chat inside the Project, e.g. "30 cards on two-way prepositions, A2".
3. Claude returns a TSV file (or a code block to save as `.tsv`).
4. Import it into Anki desktop (File → Import) or AnkiDroid. If the audio is
   generated outside Anki, import a `.apkg` instead, built locally from the TSV and the audio files.
5. Sync. Study on the phone.

## Note type
One note type, "Retenta PL-DE", with fields such as:
`Polish`, `German`, `Article`, `Plural`, `Example_DE`, `Example_PL`, `Notes`, `Audio`.

Card templates:
- **PL → DE (typed):** front shows `Polish`, `{{type:German}}` asks for typed input.
- **DE → PL:** front shows `German` (with audio), back shows `Polish`.
- **Cloze:** a separate cloze note type for grammar, e.g.
  `Ich wohne bei {{c1::meiner}} Tante.` with a hint field.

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
Anki tags leeches automatically. Now and then (e.g. weekly):
1. Search `tag:leech` or `prop:lapses>=4` in the browser and export or copy the notes.
2. Paste them into the Claude Project: "These keep failing. Write easier or
   differently framed cards, and more practice for the grammar behind them."
3. Import the new cards. Suspend or delete the old ones.

## Missing compared with the standalone app
- Typed answers are matched exactly: a missing umlaut, `ss` for `ß` or a typo
  shows as wrong, and you rate yourself anyway.
- No error tags per review, so no automatic weakness report. The loop above is manual.
- Import is a few steps (save file → import → sync), not a share from Claude.
- No custom exercise types beyond what card templates can do (e.g. no word reordering
  without add-ons).
