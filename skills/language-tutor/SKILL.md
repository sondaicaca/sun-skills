---
name: language-tutor
description: "Builds a language-learning plan grounded in second-language-acquisition science: a CEFR target, frequency-first"
---

# language-tutor

> **Tier B.** Languages are learned by frequent retrieval + comprehensible input, not by memorizing grammar tables.
> This plans the inputs and the spacing; the learner supplies the daily reps.

Builds a language-learning plan grounded in second-language-acquisition science: a CEFR target, frequency-first
vocabulary in spaced repetition, comprehensible input pitched just above the current level, active retrieval (produce,
don't just recognize), context-and-pragmatics over word-for-word, and level-check gates. Fills the
language-learning gap (the bundle had only an internal model-translator).

## Activation Triggers

- User wants to learn / study a language, build a study plan, or a vocab SRS deck.
- User states a level/goal (CEFR, "conversational", "fluent") and a time budget.
- User wants speaking practice, immersion, or a progress review.

## Step-by-Step Instructions

**Step 0 — Set target + level + goal.** Target language, current level, goal (travel / business /
fluency), the learner's L1, and the daily time budget. Mastery = the CEFR can-do descriptors for the target level.

**Step 1 — Frequency-first vocabulary in SRS.** Teach the highest-frequency words first (the top ~1–2k cover most
speech); load them into spaced repetition with expanding intervals and group into themed
chunks. Recognition AND production cards.

**Step 2 — Comprehensible input just above level (i+1).** Input the learner mostly understands with a little stretch —
graded readers, slow audio, subtitled video — calibrated to DESIRABLE DIFFICULTY (`difficulty-is-the-mechanism`):
challenging but not drowning. *(Future-wire: a dedicated `comprehensible-input` atom is not yet harvested; this uses
the desirable-difficulty band as its proxy.)*

**Step 3 — Active retrieval + scaffold-then-fade.** Force production (speak/write), not just recognition; correct,
re-space the misses. Scaffold early (sentence frames, prompts) then fade to free production.

**Step 4 — Meaning in context, not word-for-word.** Teach phrases, collocations, register, and idioms as units;
resolve meaning from context rather than literal one-to-one translation, which produces
unnatural output.

**Step 5 — Level-check gate.** Assess against CEFR can-do descriptors for the level; advance the
plan only when the learner actually performs at level, then raise the input difficulty.

**Step 6 — Emit** the plan: SRS deck structure, daily routine (vocab + input + production split), input-source
shortlist, conversation drills, and the level-up rubric.

## Output Format

```
LANGUAGE PLAN — Spanish A1→B1 — 6mo, 30min/day — [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Target: CEFR B1 (can-do: handle most travel situations, describe experiences) — rubric attached
Daily 30m: 10m SRS (freq-first, expanding intervals) + 15m comprehensible input (graded reader/audio, i+1)
           + 5m production (speak the day's chunk aloud / write 3 sentences)
Sequence:  themed chunks (greetings → food → travel → past tense → opinions)
Input:     graded readers @ A2, slow-news audio, subtitled clips (just above level)
Level gate: B1 can-do self-test at week 12 + 24; advance input difficulty on pass
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Pipeline:** target + level → language-tutor → daily routine + SRS. **Pairs with:** `curriculum-builder` (a language
plan is a curriculum instance — inherits its scaffold/space/mastery structure). **Fed by:** frequency lists, graded

## Garbage Ledger

**LA-1 — Grammar-table memorization.** Symptom: conjugation drills, can't speak. Fix: Step 2-3 comprehensible input +
active production over rote grammar.

**LA-2 — Alphabetical / textbook vocab order.** Symptom: learning rare words early. Fix: Step 1 frequency-first.

**LA-3 — Recognition-only practice.** Symptom: "I understand but can't produce." Fix: Step 3 active retrieval
(production cards + speaking).

**LA-4 — Word-for-word translation.** Symptom: grammatically-correct but unnatural output. Fix: Step 4
Resolve meaning in context

**LA-5 — Input too hard or too easy.** Symptom: drowning in native media, or bored by baby-talk. Fix: Step 2 i+1
desirable-difficulty band (`difficulty-is-the-mechanism`).
