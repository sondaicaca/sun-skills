---
name: curriculum-builder
description: "Designs a course, learning path, or education-app structure from learning-science first principles: define mastery"
---

# curriculum-builder

> **Tier B.** A curriculum is only as good as its learning science. The default failure is content dumped in
> presentation order; this builds it in LEARNING order — backward from the objective, scaffolded, spaced, mastery-gated.

Designs a course, learning path, or education-app structure from learning-science first principles: define mastery
objectives, chunk to working-memory limits, lead novices with worked examples then fade the scaffolding, space and
interleave retrieval practice (embracing desirable difficulty), and gate progression on demonstrated mastery rather

## Activation Triggers

- User wants a course, syllabus, lesson plan, learning path, study plan, or education-app structure.
- User wants a spaced-repetition / practice schedule or a training/onboarding program.
- A topic needs to be sequenced for a learner of a stated level.

## Step-by-Step Instructions

**Step 0 — Backward design: define mastery FIRST.** State the learning objectives and how mastery is *measured* before designing any content. Capture the learner's prior knowledge and the time budget.
Everything downstream serves the objective.

**Step 1 — Chunk + sequence.** Break content into chunks that fit working memory;
sequence simple→complex with each chunk building on the last. Introduce ONE new concept at a time

**Step 2 — Scaffold then fade.** For novices lead with WORKED EXAMPLES, then
move to guided practice, then independent problems — the scaffold space retrieve fade arc. Examples go IN for
beginners and come OUT as competence grows.

**Step 3 — Space + interleave retrieval.** Schedule practice with expanding intervals and
interleave topics rather than blocking them. Lean into DESIRABLE DIFFICULTY (`difficulty-is-the-mechanism`): retrieval
that feels harder per-rep builds durable memory — `forgetting-improves-learning` (#50) is the paradox that makes
spacing work. Don't optimize for the comfortable re-read.

**Step 4 — Mastery-gate progression.** Insert formative checks; advance only on demonstrated mastery
(render verdict per objective), not on elapsed time. A failed check loops back to targeted practice, not forward.

**Step 5 — Assemble the artifact.** Module map + objective per module + spaced practice schedule + retrieval sets +
mastery rubric. For an app: lessons → SRS deck → progress tracker → adaptive review queue.

**Step 6 — Emit** the curriculum with objectives, sequence, schedule, practice, and mastery gates. Mark assumptions
about the learner's starting level.

## Output Format

```
CURRICULUM — Beginner Python — 6 weeks — [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Mastery objective: write + debug a 50-line script using functions, loops, files (rubric attached)
Module map:  W1 values/vars → W2 control flow → W3 functions → W4 collections → W5 files → W6 project
Scaffold:    W1-2 worked examples → W3-4 guided → W5-6 independent (fade)
Practice:    SRS schedule (d1/d3/d7/d14), interleaved; desirable-difficulty retrieval, not re-reading
Mastery gate: end-of-module check ≥80% to advance; fail → targeted review loop
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Pipeline:** topic + learner level → curriculum-builder → (language-tutor for languages | app build). **Pairs with:**
`deeptutor-*` skills (tutoring delivery), `language-tutor` (a language course is a curriculum instance). **Fed by:**

## Garbage Ledger

**ED-1 — Content in presentation order, not learning order.** Symptom: a textbook dump. Fix: Step 0 backward design
from the mastery objective.

**ED-2 — Cognitive overload.** Symptom: five new concepts per lesson, learner drowns. Fix: Step 1
chunk to fit working memory + `respect-the-cognitive-budget` — one new idea at a time.

**ED-3 — Massed re-reading mistaken for learning.** Symptom: cram + re-read, fast forgetting. Fix: Step 3
space the repetitions + `difficulty-is-the-mechanism` (retrieval practice, expanding intervals).

**ED-4 — Unguided discovery for novices.** Symptom: "figure it out" with no examples → overload. Fix: Step 2 worked
examples first, then fade.

**ED-5 — Time-based progression.** Symptom: advance because the week ended, not because of mastery. Fix: Step 4
render verdict mastery gate.
