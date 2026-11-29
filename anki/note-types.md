# Anki note types

Create the three note types below once in Anki desktop (Tools → Manage Note Types → Add).
They sync to AnkiDroid. **Field order matters:** the TSV files from Claude fill
the fields in this order.

Claude writes `Audio` and `Mistakes` only via the TSV columns described below.
`Audio` is filled later by HyperTTS (or left empty, and TTS is used).
`Mistakes` is filled by you during review.

---

## 1. `Retenta PL-DE` (words and phrases)

Start from **Add: Basic**, rename it, then set the fields and templates.

### Fields (in this order)
| # | Field | Content |
|---|---|---|
| 1 | `Polish` | Polish word or phrase |
| 2 | `German` | German answer, **plain text only** (it's compared with your typed answer). Nouns with article: `der Tisch` |
| 3 | `Plural` | Nouns: `die Tische`. Empty otherwise |
| 4 | `Forms` | Irregular forms, e.g. `fährt, fuhr, ist gefahren`. Empty otherwise |
| 5 | `Example_DE` | Short example sentence in German |
| 6 | `Example_PL` | Its Polish translation |
| 7 | `Notes` | Short note in Polish (usage, false friends, case government) |
| 8 | `Audio` | `[sound:…]` from HyperTTS; empty means device TTS is used |
| 9 | `Mistakes` | Your wrong answers, typed in during review |

### Card 1: `PL → DE` (typed)
Front template:
```html
<div class="prompt">{{Polish}}</div>
{{type:German}}
```
Back template:
```html
<div class="prompt">{{Polish}}</div>
<hr id=answer>
{{type:German}}
<div class="audio">{{#Audio}}{{Audio}}{{/Audio}}{{^Audio}}{{tts de_DE:German}}{{/Audio}}</div>
{{#Plural}}<div class="detail">Pl. {{Plural}}</div>{{/Plural}}
{{#Forms}}<div class="detail">{{Forms}}</div>{{/Forms}}
{{#Example_DE}}<div class="example">{{Example_DE}} {{tts de_DE:Example_DE}}<br><span class="pl">{{Example_PL}}</span></div>{{/Example_DE}}
{{#Notes}}<div class="notes">{{Notes}}</div>{{/Notes}}
{{#Mistakes}}<div class="mistakes">Twoje błędy: {{Mistakes}}</div>{{/Mistakes}}
```

### Card 2: `DE → PL` (self-graded)
Front template:
```html
<div class="prompt">{{German}}</div>
<div class="audio">{{#Audio}}{{Audio}}{{/Audio}}{{^Audio}}{{tts de_DE:German}}{{/Audio}}</div>
```
Back template:
```html
{{FrontSide}}
<hr id=answer>
<div class="answer">{{Polish}}</div>
{{#Plural}}<div class="detail">Pl. {{Plural}}</div>{{/Plural}}
{{#Forms}}<div class="detail">{{Forms}}</div>{{/Forms}}
{{#Example_DE}}<div class="example">{{Example_DE}} {{tts de_DE:Example_DE}}<br><span class="pl">{{Example_PL}}</span></div>{{/Example_DE}}
{{#Notes}}<div class="notes">{{Notes}}</div>{{/Notes}}
{{#Mistakes}}<div class="mistakes">Twoje błędy: {{Mistakes}}</div>{{/Mistakes}}
```

---

## 2. `Retenta Cloze PL-DE` (grammar in sentences)

Start from **Add: Cloze**, rename it, then set the fields and templates.

### Fields (in this order)
| # | Field | Content |
|---|---|---|
| 1 | `Text` | German sentence with deletions: `Ich wohne bei {{c1::meiner}} Tante.` |
| 2 | `Polish` | Polish translation of the whole sentence (shown as a hint) |
| 3 | `Notes` | Grammar rule in Polish, short |
| 4 | `Mistakes` | Your wrong answers, typed in during review |

### Card: `Cloze` (typed)
Front template:
```html
<div class="prompt">{{cloze:Text}}</div>
<div class="pl">{{Polish}}</div>
{{type:cloze:Text}}
```
Back template:
```html
<div class="prompt">{{cloze:Text}}</div>
<div class="pl">{{Polish}}</div>
<hr id=answer>
{{type:cloze:Text}}
<div class="audio">{{tts de_DE:cloze:Text}}</div>
{{#Notes}}<div class="notes">{{Notes}}</div>{{/Notes}}
{{#Mistakes}}<div class="mistakes">Twoje błędy: {{Mistakes}}</div>{{/Mistakes}}
```
If TTS on the back reads the gap instead of the answer on your device, replace
`{{tts de_DE:cloze:Text}}` with `{{tts de_DE:cloze-only:Text}}` (reads only the answer).

---

## 3. `Retenta Idiom PL-DE` (idioms and fixed expressions)

For expressions you want to recall **whole**, where several variants can be correct.
These cards are **self-graded, not typed**: Anki's typed comparison accepts only one
exact answer, so it would mark valid variants as wrong. Say the idiom aloud (or write it
down), then compare with the main form and the listed variants.

Start from **Add: Basic**, rename it, then set the fields and templates.

### Fields (in this order)
| # | Field | Content |
|---|---|---|
| 1 | `Meaning_PL` | Polish equivalent idiom if one exists, otherwise a plain explanation, plus register |
| 2 | `Example_PL` | Polish sentence whose natural German translation uses the idiom (makes the prompt unambiguous) |
| 3 | `Idiom` | Main German form, dictionary style, objects as case questions: `wem reinen Wein einschenken` |
| 4 | `Variants` | Other correct forms, separated by `; `. Empty if none |
| 5 | `Example_DE` | German translation of `Example_PL`, using the idiom |
| 6 | `Notes` | Polish, short: register, origin, traps (a similar Polish idiom that means something else) |
| 7 | `Reverse` | Any text (e.g. `y`) to also create a DE → PL recognition card. Empty: recall card only |
| 8 | `Audio` | `[sound:…]` from HyperTTS; empty means device TTS is used |
| 9 | `Mistakes` | Your wrong versions, typed in during review |

### Card 1: `PL → DE` (recall, self-graded)
Front template:
```html
<div class="prompt">{{Meaning_PL}}</div>
{{#Example_PL}}<div class="pl">{{Example_PL}}</div>{{/Example_PL}}
<div class="hint">Cały idiom po niemiecku?</div>
```
Back template:
```html
{{FrontSide}}
<hr id=answer>
<div class="answer">{{Idiom}}</div>
<div class="audio">{{#Audio}}{{Audio}}{{/Audio}}{{^Audio}}{{tts de_DE:Idiom}}{{/Audio}}</div>
{{#Variants}}<div class="detail">Też poprawnie: {{Variants}}</div>{{/Variants}}
{{#Example_DE}}<div class="example">{{Example_DE}} {{tts de_DE:Example_DE}}</div>{{/Example_DE}}
{{#Notes}}<div class="notes">{{Notes}}</div>{{/Notes}}
{{#Mistakes}}<div class="mistakes">Twoje błędy: {{Mistakes}}</div>{{/Mistakes}}
```

### Card 2: `DE → PL` (recognition, only when `Reverse` is filled)
Front template (an empty front means Anki doesn't create the card):
```html
{{#Reverse}}
<div class="prompt">{{Idiom}}</div>
<div class="audio">{{#Audio}}{{Audio}}{{/Audio}}{{^Audio}}{{tts de_DE:Idiom}}{{/Audio}}</div>
{{/Reverse}}
```
Back template:
```html
{{FrontSide}}
<hr id=answer>
<div class="answer">{{Meaning_PL}}</div>
{{#Example_DE}}<div class="example">{{Example_DE}}<br><span class="pl">{{Example_PL}}</span></div>{{/Example_DE}}
{{#Notes}}<div class="notes">{{Notes}}</div>{{/Notes}}
```

### Rating the recall card
- **Good / Easy:** the main form or any listed variant, grammatically right.
- **Hard:** right idiom, but a word or form was off (e.g. a wrong case for the *wem* object).
- **Again:** couldn't recall it, or produced a different idiom.

A correct version that isn't listed counts as right. Add it to `Variants`.

---

## Styling (same for all note types)
```css
.card { font-family: system-ui, sans-serif; font-size: 22px; line-height: 1.4;
        text-align: center; color: #1a1a1a; background: #fafafa; padding: 0 12px; }
.card.nightMode { color: #e8e8e8; background: #1e1e1e; }
.prompt { font-size: 26px; margin: 12px 0; }
.answer { font-size: 26px; }
.detail { color: #555; margin-top: 6px; }
.example { margin-top: 14px; font-style: italic; }
.pl { color: #666; font-size: 18px; font-style: normal; }
.notes { margin-top: 14px; font-size: 17px; color: #444; }
.mistakes { margin-top: 14px; font-size: 17px; color: #b3261e; }
.hint { margin-top: 18px; font-size: 16px; color: #888; }
.nightMode .detail, .nightMode .pl, .nightMode .notes { color: #aaa; }
.nightMode .mistakes { color: #f2b8b5; }
```

## Deck options
- Enable **FSRS** (Deck options → Advanced → FSRS). Keep the default desired retention (0.90) to start.
- Leech threshold: keep the default (8). Leeches get the `leech` tag.

## Recording a mistake during review
When a typed answer is wrong and you want Claude to explain it:
1. **Flag the card red** (Ctrl+1 on desktop, flag menu in AnkiDroid).
2. Optionally **edit the note** and add what you typed to `Mistakes`, e.g. `mit den Bruder; mit meinen Bruder`.
3. Rate it as usual.

The weekly feedback loop is in [docs/concepts/anki-claude.md](../docs/concepts/anki-claude.md#feedback-loop).
