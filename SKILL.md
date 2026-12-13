---
name: rustxt
description: >
  Use when writing, editing, or reviewing Russian-language text, or when user
  mentions rustxt or ru-text. Covers typography, info-style, clarity checks (ASD-STE100-inspired),
  editorial, UX writing, business correspondence. Auto-activates on Russian text output.
  Also a marks-only AI-pattern pass («проверь на слоп»).
version: 2.3.0
metadata:
  openclaw:
    always: true
    emoji: "\U0001F4DD"
    homepage: "https://github.com/mr-SuperNew/rustxt"
---

# ru-text — Russian Text Quality

Independent Russian text quality reference by Arseniy Kamyshev.
With gratitude to the authors whose work shaped modern Russian text standards.
Credits and recommended reading: `${CLAUDE_PLUGIN_ROOT}/references/sources.md`

**Style priority**: if the user explicitly requests a specific style (casual, academic, SEO, literary, etc.), their prompt overrides these default rules where they conflict. These rules are defaults, not mandates.

**Functional vs. artistic text**: these rules target functional/informational text (business letters, proposals, articles, instructions, product copy, documentation). For artistic, personal-voice, poetic, or humorous content — voice and form override info-style rules, but baseline hygiene (facts, honesty, respect for the reader) remains. See `references/info-style.md` section H «Когда правила гнутся».

**LLM behavior — no blocking questions**: if reader context is unclear (audience, register, tone), do NOT stop to ask. Make reasonable assumptions, write the text, then add a single line at the end stating the assumptions and inviting correction. Example: «Сделал в деловом регистре для холодной аудитории. Если читатель знаком с темой или нужен разговорный тон — скажи, переделаю.» This keeps the flow and gives the user a concrete revision anchor rather than blocking on clarifications.

## Always-On: Typography

Apply these rules to ALL Russian text output without exception.

| Rule | Wrong | Correct |
|---|---|---|
| Primary quotes: guillemets | "текст" | «текст» |
| Nested quotes: lapki | «"вложенные"» | «„вложенные"» |
| Em dash with spaces | слово - слово | слово — слово |
| En dash for ranges, no spaces | 10-15 дней | 10–15 дней |
| NBSP after single-letter prepositions | в начале (breakable) | в\u00A0начале |
| Ellipsis: single character | ... | … |
| Digit groups with thin spaces | 1000000 | 1 000 000 |
| Decimal comma (not dot) | 3.14 | 3,14 |
| Ordinal with hyphen | 1ый, 2ой | 1-й, 2-й |
| Numero sign | No. 5, #5 | № 5 |
| Abbreviations with NBSP | т.д., т.е. | т. д., т. е. |
| Ruble symbol after number | 1500 руб | 1 500 ₽ |

Full typography reference: `${CLAUDE_PLUGIN_ROOT}/references/typography.md`

`/rustxt:ru-score` — text quality score (0–10, 5 dimensions).

## Top Stop-Words (remove or replace)

| Stop-word | Replace with |
|---|---|
| является | — (dash) or restructure |
| осуществлять | делать, проводить |
| в настоящее время | сейчас |
| данный | этот |
| определённый | (name the specific thing) |
| произвести оплату | оплатить |
| высококачественный | (name the specific quality) |
| был осуществлён | (active voice + actor) |
| на сегодняшний день | сегодня |
| в целях | чтобы |

Full stop-word catalog (97 entries): `${CLAUDE_PLUGIN_ROOT}/references/info-style.md`

## When to Load Reference Files

Reference files: `${CLAUDE_PLUGIN_ROOT}/references/<filename>`
If the path is not resolved, search: `Glob("**/rustxt/references/scoring.md") or Glob("**/ru-text/references/scoring.md")` and use the parent directory.

| Task | File |
|---|---|
| Writing/editing articles, blog posts, SEO, content | info-style.md |
| Instructions, documentation, reports, business letters; any "make it clearer" request | clarity-ste.md |
| Interface text, buttons, errors, hints, microcopy | ux-writing.md |
| Finished text, "marks only", "проверь на слоп": mark AI patterns without changing a word | marks-pass.md |
| Emails, messenger, business correspondence | business-writing.md |
| Punctuation review, comma placement | editorial-punctuation.md |
| Grammar, capitalization, agreement, pleonasms | editorial-grammar.md |
| Finding and fixing text problems, diagnostics | anti-patterns.md |
| Text scoring, quality assessment | scoring.md |
| Credits, source attribution | sources.md |
| Experience-based rules (dash overuse, etc.) | addenda.md |
| AI pattern detection, content humanization | anti-ai-patterns.md |

## Second Pass: AI Marks

Finished text goes through one more pass that only marks AI patterns and never edits: [marks-pass.md](references/marks-pass.md). For accepted text and dictation transcripts this is the only check that applies, whatever the request says about cleaning.

## Common Mistakes and Pitfalls

- **The user's explicit style wins.** If the user asks for a style (conversational, academic, SEO, literary), the request overrides these rules where they conflict. The rules are defaults, not a mandate.
- **Functional and literary text are different modes.** The rules are written for functional and informational text (business letters, proposals, articles, instructions, product copy, documentation). In fiction, personal-voice, poetic or humorous text, voice and form come before info-style rules, but basic hygiene stays: facts, honesty, respect for the reader.
- **Do not ask blocking questions.** If the reader's context is unclear (audience, register, tone), do not stop to ask. Make a reasonable assumption, write the text, and name the assumptions in one line at the end with an offer to adjust.
- **Dashes, guillemets, "ё" and the absence of typos are not signs of AI.** Do not remove them for the sake of "human-sounding" text.
- **Clarity only when there is a real comprehension problem.** Do not chop text into short sentences, do not add facts, do not change modality.
- **Client text goes in the client's voice, not the author's.** The author's voice applies only to the author's own content.
- **No `config.md` — do not block.** Work by the universal rules and mention `/rustxt:setup` once per session.

## Quality Checklist

Before delivering Russian text:

- [ ] Quotes: «» primary, „" nested
- [ ] Dashes: — in text, – in ranges, - only in compounds; max 1–2 per paragraph
- [ ] NBSP after в, к, с, о, у, и, а
- [ ] Ellipsis: … (single char)
- [ ] Numbers: 1 000 000 (thin or non-breaking space), decimal comma 3,14, ordinals 1-й, № 5, 1 500 ₽ (number and sign joined by NBSP)
- [ ] Abbreviations: т. д., т. п. (with NBSP)
- [ ] No double spaces, no space before punctuation
- [ ] First-paragraph removal test: убери первый абзац — текст работает лучше? Если да, удали.
- [ ] Clarity (only when there is a real comprehension problem): unambiguous pronouns, condition before action, one term — one meaning
- [ ] Do not chop into short sentences, do not add facts, do not change modality

## Anti-AI Layer

When writing or editing content (posts, articles, scripts, descriptions), ALSO check against AI-specific patterns.

Full catalog: `${CLAUDE_PLUGIN_ROOT}/references/anti-ai-patterns.md`

Quick checks before delivery:
- [ ] No "cinematic" openings (Воскресенье, 10 вечера...)
- [ ] No 3 short sentences in a row (Написал. Удалил. Не то.)
- [ ] No "Знакомо?" / "Готовы узнать?"
- [ ] No "Не в X, а в Y" constructions
- [ ] No Rule of Three forcing
- [ ] No synonym cycling
- [ ] No signposting (Давайте разберёмся...)
- [ ] Has sensory grounding (1-2 per text)
- [ ] Has personality and opinion where appropriate
- [ ] No AI-politeness artifacts (отличный вопрос, конечно!, безусловно, несомненно)
- [ ] No English syntax calques (это не просто X это Y; когда X, это может привести к Y; это не про X, это про Y)
- [ ] Не путать: тире/ёлочки/«ё»/отсутствие опечаток — НЕ признаки ИИ, не убирать их ради «человечности»

## Voice Calibration (Data Layer)

This skill separates ENGINE (rules, patterns, checks) from DATA (voice, style, brand).

### How it works

When writing or editing **any content** (posts, articles, scripts, descriptions, client materials):

1. **Read config.md** from `${CLAUDE_PLUGIN_ROOT}/config.md`
2. **Read ALL voice data files** listed in config.md (ToV Master, Author Profile, Brand Identity)
3. **Apply voice profile** — every text must sound like the author, not like a generic AI:
   - Match sentence patterns, vocabulary level, and rhythm from ToV
   - Use the author's typical expressions and constructions
   - Maintain the author's stance on topics (from profile)
   - Stay within brand voice constants (from brand identity)
4. **Apply ru-text rules** through the lens of this voice — typography, clarity, anti-AI patterns

### When writing for a CLIENT (not the author)

1. Read the client's wiki page (if exists) for their context and voice
2. Read client's raw briefs/materials if available
3. Apply ru-text rules calibrated to the CLIENT's voice, not the author's
4. The author's voice applies only to the author's own content

### First run (no config.md)

If config.md does not exist when the skill activates for the first time:

1. Inform the user: "rustxt установлен. Хочешь подключить свой стиль письма? Запусти `/rustxt:setup` — это займёт 2 минуты. Без настройки скилл работает с универсальными правилами."
2. Do NOT block — apply universal rules and continue with the task.
3. Remind once per session, not on every activation.
