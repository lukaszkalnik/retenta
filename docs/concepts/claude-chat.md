# Path 3: Claude app (Pro) as the tutor

One of three paths under evaluation, see the [overview](../concept.md).

Use the Claude app itself for learning: conversation, explanations, exercises
and progress tracking, all on the Pro subscription with no API key.

## Setup
- A Project, e.g. "Deutsch", whose instructions set the tutor's role, the
  level, Polish as the explanation language, and how to end a session.
- **One chat per session** inside the Project. At the end of each session,
  Claude records your mistakes and progress in its memory, so the next chat
  starts from there.

## Why Claude's estimate can't replace spaced repetition
Forgetting happens **item by item and depends on time**. Spaced repetition
works because it records, for each word, when you last saw it and how it went.
Claude doesn't notice time passing between chats and keeps no per-item record
unless something stores it. A memory note like "struggles with the dative" is
good for choosing what to teach next. It can't tell you which 40 words are due today.

## Chat length
- Every message makes Claude reread the whole chat. Long chats use up the
  5-hour and weekly limits much faster, and very long ones lose detail as older parts get summarised or dropped.
- **There's no reset inside a chat.** A new chat is the reset. Editing an
  earlier message branches the conversation from that point, which is only a partial workaround.
- So keep sessions short and keep continuity in memory or the Project, not in one long chat.

## Code sandbox
Claude can run code and create files in a chat, but those files don't persist
into the next chat, and the sandbox can reset mid-chat after a pause. It
can't hold a database of reviews.

## Persistent option: an artifact
Claude can build a small flashcard app as an artifact with saved data:
- The artifact runs FSRS itself and stores the cards and review history.
  **Studying uses no quota**, because the deterministic code does the work.
- Optionally, the artifact calls Claude on **your own subscription** to grade
  unclear answers or explain mistakes. No API key is needed, but it only works inside claude.ai.
- New cards come from chats in the Project and are pasted or imported into the artifact.

Limits to check before relying on it:
- how much data an artifact can store;
- whether saved data and Claude calls work in the mobile app;
- the data is tied to that one artifact. If it breaks or gets deleted, the history
  goes with it, so **export regularly**.

## Listening
The ▷ button under each reply reads it aloud, which helps with listening to German
example sentences. It didn't play anything in a Claude Code session, so test it in a regular chat first.
