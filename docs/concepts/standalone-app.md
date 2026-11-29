# Path 1: Standalone app (Retenta)

One of three paths under evaluation, see the [overview](../concept.md).

Retenta (Latin for "retained") is a spaced repetition app for language learning.
The app is **fully deterministic**: scheduling, grading and statistics run
on-device with no network and no AI calls. **Claude writes the content
outside the app.** The learner asks Claude for cards and exercises in their
normal Claude chat, using their own subscription, and imports the result
into Retenta in a couple of taps.

- Repo: https://github.com/lukaszkalnik/retenta
- First language pair: **Polish → German** (UI and prompts in Polish, target German).
- Platform: native Android (Kotlin, Compose). Later: desktop (Compose Multiplatform) and optional sync.

## Why this shape
- A Claude.ai subscription (Free/Pro/Max) gives no API access. API use needs a
  separate, prepaid Console account, and third-party apps can't use the
  subscription's quotas. Asking learners for an API key and credit is a barrier.
- Claude is good at writing material, and the learner already has Claude.
  The app doesn't need to call it.
- A deterministic core is predictable, works offline, costs nothing to run and is easy to test.

## Principles
- No gamification: no streaks, XP or badges.
- No network needed for studying. No accounts in v1.
- Every review outcome comes from the learner's input and fixed rules, never from a model.
- Content is plain, versioned, human-readable data the learner owns.

## The loop
1. **Export a learner report.** The app writes a short Markdown summary from
   its own data: level, active topics, the weakest error tags, leeches and
   recently mastered items. It also lists the ids and fronts of existing
   cards, so Claude doesn't repeat them.
2. **Prompt Claude.** The app copies a ready prompt to the clipboard: the deck
   format spec, the learner report and a request (e.g. "30 new cards on
   two-way prepositions"). The learner pastes it into Claude.
3. **Import.** Claude replies with one fenced `retenta` code block or a
   downloadable `.retenta.json` file. The learner imports it by:
   - sharing the text or file to Retenta (Android share target),
   - "Paste from clipboard" in the app (it finds the code block in the pasted reply),
   - opening a `.retenta.json` file.
4. **Preview and validate.** The app shows what will be added or updated,
   flags errors (bad schema, duplicate ids, empty answers) and imports only
   on confirmation.
5. **Study.** FSRS schedules the cards and the learner reviews them.
6. Repeat from step 1 when the learner wants new material.

A later option: publish the format spec and prompt as a **Claude skill**, so
the learner can say "Retenta: 20 cards on Perfekt with sein" without pasting
the spec each time.

## Deck format (`retenta` v1, JSON)
One document holds deck metadata and a list of items. Every item has a stable,
author-chosen `id` (e.g. `de-dativ-prep-mit-01`), so re-importing an updated
deck updates the content and keeps the review history.

```json
{
  "format": "retenta",
  "version": 1,
  "deck": { "id": "de-a2-praepositionen", "title": "Przyimki z celownikiem",
            "source_lang": "pl", "target_lang": "de", "tags": ["grammar:dative"] },
  "items": [
    { "id": "de-dativ-prep-mit-01", "type": "translation",
      "front": "Jadę z moim bratem.",
      "answers": ["Ich fahre mit meinem Bruder."],
      "accept": ["Ich fahre mit meinem Bruder"],
      "directions": ["pl->de", "de->pl"],
      "back_answers": ["Jadę z moim bratem.", "Jadę z bratem."],
      "note": "mit + Dativ: mein → meinem (r. męski)",
      "tags": ["grammar:dative", "prep:mit"] },
    { "id": "de-dativ-cloze-02", "type": "cloze",
      "text": "Ich wohne bei {{c1::meiner}} Tante.",
      "hint": "bei + Dativ, die Tante", "tags": ["grammar:dative"] },
    { "id": "de-konj-fahren-03", "type": "conjugation",
      "lemma": "fahren", "form": "Präsens, 3. Sg.", "answers": ["fährt"],
      "tags": ["verb:strong", "umlaut"] },
    { "id": "de-order-04", "type": "reorder",
      "tokens": ["ich", "gestern", "bin", "ins Kino", "gegangen"],
      "answers": ["Gestern bin ich ins Kino gegangen.", "Ich bin gestern ins Kino gegangen."],
      "tags": ["syntax:v2"] },
    { "id": "de-fix-05", "type": "error_correction",
      "text": "Ich helfe den Mann.", "answers": ["Ich helfe dem Mann."],
      "tags": ["grammar:dative", "verb:helfen"] }
  ]
}
```

Item types in v1: `translation`, `cloze`, `conjugation`, `reorder`,
`error_correction`. Each type produces one or more **cards** (e.g. one per
translation direction, one per cloze deletion).

Also supported: CSV import/export (Anki-compatible: front, back, tags) and full JSON export of decks plus history.

## Grading (deterministic)
1. Normalize: trim, collapse whitespace, Unicode NFC, ignore final punctuation.
2. Compare against `answers` + `accept`.
3. Tolerance rules, each recorded as an error tag when it applies:
   - umlaut / ß spelled out (`ae`, `oe`, `ue`, `ss`) → accepted, tagged `spelling:umlaut`;
   - wrong case of a capitalized German noun → accepted, tagged `spelling:capitalization`;
   - edit distance ≤ 1 on long words → "almost", tagged `spelling:typo`;
   - wrong article or ending where the correct one is known (der/die/das, -em/-en) →
     wrong, tagged from the item's tags (e.g. `grammar:dative`).
4. The learner can always override the automatic result ("I was right" / "I was wrong"),
   and picks the FSRS rating (Again / Hard / Good / Easy). The app suggests one from the result and response time.
5. Self-graded mode (show answer, rate yourself) for cards that don't suit typed answers.

## Spaced repetition
- FSRS, with the default parameters at first. Later, optimize the parameters on-device from the review log.
- Leech detection (e.g. 8 lapses) marks a card for rewriting. The next learner report
  lists leeches so Claude can write easier or differently framed versions.

## Storage
- SQLite via Room is canonical: decks, items, cards, FSRS state, and an append-only review log
  (card, timestamp, rating, typed answer, result, error tags, duration).
- FSRS state can be recomputed from the review log.
- UUIDs and change timestamps on every row, so a later sync is a log merge.
- Imported items keep their author `id` plus a content hash. Re-importing an item with changed content
  updates it and keeps its history. A substantial change can optionally reset the card.

## Learner report (generated Markdown)
Built only from the database, e.g.:
- profile: language pair, estimated level, active decks, cards learned / due / mature;
- weaknesses: top error tags with lapse rate and examples of wrong answers;
- leeches: item ids with the learner's typical wrong answers;
- recently mastered topics;
- existing item ids per tag (to avoid duplicates).

## Out of scope for v1
- Any in-app calls to Claude or other models.
- Voice tutor and pronunciation.
- Accounts, sync server.

## Roadmap
1. Android scaffold: Room schema, FSRS module, study screen with translation cards (pl↔de), deterministic grading.
2. `retenta` v1 import (share target, clipboard, file) with preview and validation; prompt and report export.
3. Remaining item types: cloze, conjugation, reorder, error correction.
4. Statistics screen and leech handling; CSV/Anki import and export.
5. Claude skill for the deck format; FSRS parameter optimization.
6. Desktop app and optional sync. Possibly a BYO-key mode later, as an option that isn't required.

## Open questions
- Starter content: ship a small built-in Polish → German deck, or start empty with the prompt flow?
- Should Claude's reply carry a deck-level `version` to tell updates from new batches?
