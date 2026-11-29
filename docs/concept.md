# Retenta — project handoff

Context carried over from the planning session.

## Concept
Language learning app with a SuperMemo-like spaced repetition core and Claude inside.
- Exercises: translation recall (own language -> target language and back), grammar exercises.
- No gamification. Pure learning: no streaks, XP or badges.
- Claude designs the material, the structure, and the order and variety of exercises.
- Voice chat with Claude as a tutor.
- The learner's progress and strong/weak points live in a Markdown memory, used mainly to generate new content.
- Platform: native Android (Kotlin). Later: a sync server with user auth, and desktop apps (Mac/Windows).
- Name: **Retenta** (Latin for "retained"). Repo: https://github.com/lukaszkalnik/retenta

## Key decisions
**Claude access**
- A third-party app can't let users sign in with their Claude Pro/Max subscription (check Anthropic's current terms).
- MVP: bring your own Anthropic API key. Store it in Android Keystore; the app calls the API directly.
- Later: the sync server holds the key, handles user auth and passes requests through.
- Model: Claude Opus 5.5 (`claude-opus-5-5`) by default. A cheaper model for bulk generation is the owner's call.
- Use structured outputs for grading and generation.
- Keep the system prompt and profile stable at the front of each request so prompt caching works.

**Storage**
- SQLite (Room) is canonical: cards, exercises, FSRS state, and an append-only review log.
- Markdown holds the learner model: `memory/profile.md`, `memory/weaknesses.md`, `memory/grammar/<topic>.md`.
- CSV is for import/export only (e.g. Anki).

**Spaced repetition**
- Use FSRS, not SM-2.
- FSRS owns *when*: scheduling comes only from review outcomes, and Claude never edits it.
- Claude owns *what*: new cards, rewriting cards that keep failing, re-teaching leeches.
- Each review records error tags (e.g. `grammar:dative`, `confusion:ser/estar`, `spelling`). Aggregating the tags regenerates `weaknesses.md`, so the memory is always derived from data.

**Grading**
- Deterministic first: normalization, alternative answers, typo and accent tolerance.
- If inconclusive, Claude returns JSON `{verdict, fsrs_rating, error_tags, explanation}`.

**Content generation**
- A planner call chooses the curriculum, next unit and exercise mix from the profile and statistics.
- A generator call produces exercise batches as typed JSON: translation, cloze, conjugation, reordering, error correction.
- Generate ahead in the background so a session never waits on the network.

**Voice**
- Android on-device speech-to-text and text-to-speech around a text conversation with Claude.
- After a conversation, mistakes are extracted into error tags and candidate cards.
- No pronunciation scoring in v1.

**Sync-ready design**
- UUIDs for every row and timestamps on every change.
- Append-only review log: FSRS state can be recomputed from it, so sync is a log merge.
- Memory Markdown files sync last-writer-wins plus a version number (they're regenerable).
- Server: Ktor + Postgres. Desktop: Compose Multiplatform, sharing the domain and FSRS code.

## MVP roadmap
1. One language pair, BYO key, translation cards in both directions with FSRS.
2. A Claude-generated starter deck and Claude-graded answers with error tags.
3. A generated Markdown memory that drives new card batches.
4. Grammar exercise types.
5. Voice tutor.
6. Sync server and desktop app.

## Open questions
- First language pair?
- Scaffold the project first, or write a fuller spec first?

## Next step
Scaffold the Android project (Kotlin, Compose, Room schema, FSRS module, Claude client for grading and generation), commit it, and push to `main`.
