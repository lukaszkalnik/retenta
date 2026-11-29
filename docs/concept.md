# Retenta — overview

## Goal
Learn German from Polish with spaced repetition and Claude-written content.
No gamification: no streaks, XP or badges. Claude writes the material:
cards, exercises, explanations and new batches aimed at weak spots.

## Key constraint
A Claude.ai subscription (Free, Pro or Max) gives **no API access**, and
third-party apps can't use its 5-hour or weekly quotas. API use needs a
separate Claude Console account with prepaid credit. So any design where an
app calls Claude directly costs extra money and setup for every learner.

## Three paths under evaluation

### 1. Standalone app (Retenta) — [details](concepts/standalone-app.md)
A deterministic Android app: FSRS scheduling, rule-based German grading and
statistics, all offline and without AI calls. Claude writes `retenta` JSON
decks in the learner's own chat, and the app imports them via share,
clipboard or file. The app also exports a learner report to feed back into Claude.
- **Pros:** tolerant German grading (umlauts, ß, typos, articles) with error
  tags; an automatic weakness report; full control of the experience; could
  become a product.
- **Cons:** months of work before it's as good as Anki; sync and desktop come later.

### 2. Anki + Claude-generated content — [details](concepts/anki-claude.md)
A Claude Project whose instructions define an Anki note type and a TSV format.
Claude writes cards on request, and they're imported into Anki or AnkiDroid,
which already have FSRS, sync and TTS audio.
- **Pros:** works today; mature FSRS; free sync between phone and desktop;
  audio via TTS or add-ons.
- **Cons:** typed answers must match exactly; you rate yourself; the
  weakness loop is manual (paste leeches into Claude now and then).

### 3. Claude app (Pro) as the tutor — [details](concepts/claude-chat.md)
Study inside the Claude app: one chat per session in a Project, with progress
kept in Claude's memory. Spaced repetition can come from an artifact with
saved data running FSRS, which can also call Claude on your own subscription.
- **Pros:** conversation, explanations and practice in one place; no API key;
  no extra app.
- **Cons:** long chats use up quota and lose detail; Claude's own progress
  estimate can't replace spaced repetition; artifact storage and mobile
  support are limits still to check.

## Current recommendation
1. **Start with path 2** (Anki + Claude Project) to learn right away.
2. **Experiment with path 3:** build one FSRS flashcard artifact and see how it feels.
3. **Revisit path 1** only if path 2's gaps keep bothering you: strict
   typed-answer matching and no automatic weakness loop.
