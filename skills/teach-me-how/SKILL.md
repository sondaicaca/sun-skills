---
name: teach-me-how
description: "Turns a learning request into a level-calibrated tutorial with exercises and answers."
---

# teach-me-how

Turn a learning request into a **complete, ready-to-read tutorial** that lands at the user's stated skill level: motivating example first, one named core idea, a scaffolded body tuned to one of three teach-shapes (EXPLAIN / WALKTHROUGH / LEARNING PATH), explicit "where this breaks" inoculation, exercises with worked answers, and a comprehension probe. Standalone — does not require any other skill.

> **Tier C — claude-haiku.** Pedagogy is structural craft, not open-ended reasoning. No financial or security stakes.

**The job this skill exists to do well:** most tutorials are thin because they skip the pedagogy moves that actually transfer understanding — they jump straight to mechanics with no motivating problem, hand-wave a single brittle analogy, and never tell the learner where the model breaks. This skill is opinionated about *pedagogy craft*: concept-first vs do-first is a deliberate choice keyed to mode, every analogy ships with the place it fails, every body has a "where this breaks" section before exercises, and exercises always carry answers so the learner can self-check. If the tutorial could have been written without knowing the user's skill level or adjacent knowledge, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to learn, understand, be walked through, or be onboarded to a concept, tool, workflow, or ecosystem — including casual phrasings ("what does X mean", "I'm new to this", "help me wrap my head around", "give me the 5-min version").

**Don't use it** for: live debugging of a specific failure (→ `sentinel-debugging-matrix`), writing reference docs for someone else's audience (→ `documentation` skill in engineering), or generating a course outline as a deliverable for a third party (→ curriculum-design skills). This skill produces a tutorial the **requester themselves** reads.

---

## Workflow

**Step 1 — Lock the brief.** Collect: topic, skill_level, mode (EXPLAIN / WALKTHROUGH / LEARNING PATH), adjacent_knowledge, time_budget. Anything missing → ask ONE batched question (typically: "What's the closest thing you already know, and do you want to understand it or do it right now?"), then proceed. Never stall on missing `skill_level` — default to `beginner` and note it in the header so the learner can correct.

**Step 2 — Pick the teach-shape.** EXPLAIN if the user wants conceptual understanding. WALKTHROUGH if they want to execute a task in this session. LEARNING PATH if they want to become competent over days/weeks. Mixing dilutes all three. If the request is ambiguous ("teach me Rust"), pick LEARNING PATH and flag the alternative.

**Step 3 — Choose concept-first vs do-first.** Pedagogy rule: EXPLAIN is concept-first (motivating example → core idea → mechanics); WALKTHROUGH is do-first (end-state → steps → checkpoints, theory only when needed at the step that needs it); LEARNING PATH is milestone-first (sequence of capabilities, each with a project that proves it). Don't invert these — concept-first walkthroughs leave learners unable to start, and do-first explanations leave them unable to generalize.

**Step 4 — Build the motivating example.** Before any abstraction, write one concrete scenario the learner already cares about ("you have a list of 10,000 customers and need to find duplicates"). The motivating example is the spine the rest of the tutorial hangs from — every later section refers back to it.

**Step 5 — Write the scaffolded body** per mode template (see *Pedagogy craft*). Every analogy carries the place it breaks, inline. Every step has a "you should see…" success signal.

**Step 6 — Write "where this breaks".** Before exercises, name the 3–5 most common ways a learner at this level applies the idea wrong. This is inoculation — it costs 100 words and saves the learner an hour of wrong-turn.

**Step 7 — Write exercises with answers.** 2–4 exercises ordered easy → hard, each with a worked answer collapsed below it. Exercises without answers are homework, not teaching.

**Step 8 — Quality check.** Run the checklist. If any line fails, fix before delivery — never ship a tutorial that fails its own checklist.

---

## Pedagogy craft

### Concept-first vs do-first — pick deliberately

The single biggest tutorial failure is using the wrong order. Heuristic:

| Mode | Order | Why |
|---|---|---|
| EXPLAIN | motivating example → core idea → mechanics → analogy with break-point → check | learner wants a mental model; without the example the abstraction has nothing to attach to |
| WALKTHROUGH | end-state → numbered steps with checkpoints → theory only at the step that needs it | learner wants to ship; theory up-front blocks momentum and is forgotten by the step that needs it |
| LEARNING PATH | milestone roadmap → per-milestone (capability, proof-project, time, wall, one reference) | learner wants progress over weeks; tasks-without-milestones produce overwhelm and dropout |

When unsure, ask: *"do you want to understand it, do it now, or get good at it over time?"* — one question that disambiguates all three.

### Scaffolding sequence

Within a mode, sequence by **dependency, not by chapter order in a textbook**. Three rules:

- **One new idea at a time.** A paragraph that introduces two new terms is a paragraph the learner re-reads three times. Split it.
- **Reuse the motivating example as the running thread.** Every new mechanic is shown applied to the same scenario — switching examples mid-tutorial doubles cognitive load.
- **Show before you name.** Demonstrate the thing happening, *then* attach the technical term. Names attached to lived examples stick; names attached to definitions evaporate.

### Motivating example — the spine

Skip this and the rest of the tutorial floats. Rules:

- **Concrete, not abstract.** "A list of 10,000 customers with possible duplicates" beats "a collection of records with potential redundancy".
- **In the learner's world if possible.** A web dev learning recursion → file-tree traversal. A data analyst → nested category rollup. A game dev → enemy-AI decision tree. Same concept, three motivating examples.
- **The example is referenced at least 3 times.** If the body never returns to it, the example was decorative — rewrite the body to use it.

### Analogies that don't betray the learner

Analogies are the highest-leverage pedagogy tool and the most dangerous. Rule: **every analogy ships with the place it breaks**, inline, in the same paragraph.

- Good: *"Recursion is like Russian nesting dolls — each call contains a smaller version of itself. The analogy breaks at: dolls don't return values up the stack, and they don't run out of memory."*
- Bad: *"Recursion is like Russian nesting dolls."* — learner now believes recursion can never run out of memory.

If you cannot name where the analogy breaks in one sentence, the analogy is too loose — find a tighter one.

### "Where this breaks" — pre-mortem inoculation

After the body, before exercises, name the 3–5 most common ways someone at this skill level applies the idea wrong. These are vaccinations:

- "Most beginners try to use recursion for everything and blow the stack — loops are fine."
- "Most intermediates write recursion without a base case and hang. Always write the base case first."
- "Most advanced learners reach for recursion when an iterative solution with an explicit stack would be cheaper and more readable."

Cost: ~5 lines. Benefit: the learner sidesteps the failure mode the first time they hit it.

### Exercises with worked answers

Two to four exercises, easy → hard, each with the answer below it (collapsed in a `<details>` block or labelled "ANSWER ↓"). Why answers always:

- Without the answer, the learner can't self-check — they either skip the exercise or solve it wrong and reinforce the wrong model.
- With the answer, the exercise becomes a *retrieval practice + feedback loop*, which the learning-science literature consistently rates as the highest-yield study tactic.
- The answer is short and shows the *reasoning*, not just the result.

### Comprehension check — the active probe

Passive "any questions?" produces nothing. Active probes:

- **Explain-back:** "In your own words, why does the base case go first?"
- **Counterfactual:** "What would happen if we removed the base case?"
- **Apply-elsewhere:** "Where else in your codebase would recursion fit?"

One probe at the end. The probe is what turns reading into learning.

### Calibrating to skill level

Same topic, four shapes:

| Level | Lead with | Vocabulary | Depth |
|---|---|---|---|
| Absolute beginner | Familiar physical analogy + the motivating example | Plain English, no jargon without an inline definition | Core idea + one example only; no edge cases |
| Beginner | Motivating example + the one named core idea | Domain vocabulary introduced with definitions | Core idea + 2 mechanics + 1 break-point |
| Intermediate | The mental model the user is probably *missing* | Domain vocabulary assumed | Full mechanics + edge cases + where it breaks |
| Advanced | Comparison vs. the alternatives + trade-off table | Full vocabulary + adjacent vocabulary | Trade-offs, performance, when *not* to use it |

The level is stated in the header. If the user feedback says "this was too basic", re-run one level up — never split the difference.

---

## Output format

Always deliver all sections, in this order. Never deliver an outline in place of the full tutorial.

```
━━━ TEACH ME HOW ━━━
Topic: [topic]
Mode: [EXPLAIN / WALKTHROUGH / LEARNING PATH]
Level: [absolute-beginner / beginner / intermediate / advanced]
Calibrated to: [closest adjacent knowledge the user named]
Time budget: [5min / 30min / weeks]

## 1. MOTIVATING EXAMPLE
[one concrete scenario the learner already cares about — referenced throughout]

## 2. THE CORE IDEA (one sentence)
[the single named idea this tutorial transfers]

## 3. [BODY — mode-specific]
EXPLAIN: analogy (with break-point) → mechanics → example walk-through
WALKTHROUGH: end-state → numbered steps with checkpoints + success signals + per-step failure mode
LEARNING PATH: 3–7 milestones, each with capability + proof-project + honest time estimate + "the wall" + one reference

## 4. WHERE THIS BREAKS
[3–5 common failure modes at this skill level, each one sentence]

## 5. EXERCISES (with answers)
Exercise 1: [easy] ... ANSWER ↓ [worked answer]
Exercise 2: [medium] ... ANSWER ↓ [worked answer]
Exercise 3: [hard] ... ANSWER ↓ [worked answer]

## 6. COMPREHENSION CHECK
[one active probe — explain-back, counterfactual, or apply-elsewhere]

## 7. HONEST CAVEATS
[what this tutorial got approximately right but not exactly — temporal freshness, simplifications, scope boundaries]
━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Worked example

**Input:** *"teach me how recursion works — I know loops and functions but I'm shaky on the call stack"* — topic: recursion, mode: EXPLAIN (user wants understanding), level: beginner (knows loops + functions, shaky on call stack), adjacent knowledge: loops and functions, time budget: 30min.

━━━ TEACH ME HOW ━━━
Topic: Recursion
Mode: EXPLAIN
Level: Beginner
Calibrated to: loops and functions (call stack shaky)
Time budget: 30min

## 1. MOTIVATING EXAMPLE

You're handed a folder on disk. Inside it are files and other folders. Inside *those* folders are more files and more folders. You don't know how deep it goes. You need to print every filename.

With a loop, you'd need to track every folder you haven't visited yet in some list, pop one off, look inside, add any new sub-folders to the list, repeat. Doable, but you're hand-rolling a stack.

Recursion lets you write: "to print a folder, print each file in it, then call yourself on each sub-folder." Four lines. We'll keep coming back to this folder example.

## 2. THE CORE IDEA (one sentence)

**A recursive function is one that solves a problem by calling itself on a smaller version of the same problem, with a base case that says when to stop.**

## 3. BODY — EXPLAIN

### Analogy (with break-point)

Recursion is like Russian nesting dolls. You open the outer doll; inside is a smaller doll; you open that; inside is a smaller one; you keep opening until you reach the tiny solid doll at the center — that's the base case, the one you don't open. Then you close them back up in reverse order.

*The analogy breaks at:* dolls don't pass values back as you close them (real recursion can return a result up the stack), and dolls can't run out — real recursion can blow the *call stack* if it goes too deep or forgets a base case.

### Mechanics — two parts every recursive function has

1. **The base case** — "if the problem is trivially small, return the answer directly." Without this the function calls itself forever.
2. **The recursive case** — "otherwise, do a little work, then call yourself on a smaller version."

The order matters: **write the base case first, always.** Functions without a base case don't terminate. They blow the stack.

### Example walk-through — the folder

```
def list_files(folder):
    if folder.is_empty():           # BASE CASE
        return
    for item in folder.contents():
        if item.is_file():
            print(item.name)        # do a little work
        else:
            list_files(item)        # RECURSIVE CASE — call self on smaller problem
```

Trace it on a folder with one sub-folder containing one file:
- `list_files(outer)` → not empty → sees the sub-folder → calls `list_files(sub)`
- `list_files(sub)` → not empty → sees the file → prints it → loop ends → returns
- Back in `list_files(outer)` → loop ends → returns

The **call stack** is the pile of in-progress `list_files` calls. Each recursive call adds a layer. When a call returns, its layer is popped off. That's why you got shaky on it — the stack is invisible in code but it's the whole machine that makes recursion work. Picture it as a literal stack of paper, one sheet per call, growing taller as you go deeper, getting torn off as each call returns.

## 4. WHERE THIS BREAKS

- **Forgot the base case.** Function calls itself forever, stack overflows, program crashes. Write the base case first, every time.
- **Base case is unreachable.** You have one, but the recursive call doesn't actually move toward it. (e.g. you recurse on the same folder instead of a sub-folder.) Same crash, harder to spot.
- **Recursion when a loop is cheaper.** Beginners reach for recursion for everything. If the problem is "iterate over a flat list", a loop is fine and uses no stack space.
- **Deep recursion on huge inputs.** Python defaults to ~1000 stack frames. Recursing 10,000 deep crashes. For very deep structures, convert to a loop with an explicit list-as-stack.
- **Confusing "calls itself" with "calls itself with the same arguments".** Recursion only terminates because each call is on a *smaller* problem. Recursing on the same input is an infinite loop dressed up in a fancier outfit.

## 5. EXERCISES (with answers)

**Exercise 1 (easy):** Write a recursive function `countdown(n)` that prints `n, n-1, n-2, ..., 1, "done!"`.
ANSWER ↓
```
def countdown(n):
    if n == 0:                # base case
        print("done!")
        return
    print(n)
    countdown(n - 1)          # recursive case on smaller n
```
Key move: the base case is `n == 0`, and each call is on `n - 1` — strictly smaller, so we *will* reach the base case.

**Exercise 2 (medium):** Write `sum_list(lst)` that returns the sum of a list using recursion.
ANSWER ↓
```
def sum_list(lst):
    if not lst:               # base case: empty list sums to 0
        return 0
    return lst[0] + sum_list(lst[1:])   # head + recurse on tail
```
Key move: this *returns a value* up the stack — each frame adds its element to whatever the smaller call returned. Compare to `countdown`, which only printed and returned nothing.

**Exercise 3 (hard):** Why does `sum_list` crash on a list of 5000 numbers in Python, and what's the fix?
ANSWER ↓
Each recursive call adds a frame to Python's call stack. Default limit ~1000 frames → crashes around index 1000. Fixes: (a) use a loop with an accumulator (`total = 0; for x in lst: total += x`) — zero stack growth; (b) on languages with *tail-call optimization* (Scheme, Scala) the compiler can reuse the same frame, but Python deliberately doesn't do this. The lesson: recursion is a thinking tool, not always a running tool. Sometimes the right move is to write it recursively to design it, then rewrite as a loop to ship it.

## 6. COMPREHENSION CHECK

In your own words: **why must the base case be reachable, not just present?** (Try writing a 2-sentence answer before reading on.) If you can answer this, you understand the difference between "syntactically correct recursion" and "recursion that terminates" — which is the trip-wire that catches almost everyone the first time.

## 7. HONEST CAVEATS

- This tutorial used Python-shaped pseudocode; exact stack limits and tail-call behavior vary by language.
- "Recursion is always elegant" is a common belief that's only sometimes true — for many problems an explicit loop is clearer and cheaper. Treat recursion as one tool among several.
- We skipped *mutual recursion* (function A calls B calls A), *memoization* for overlapping subproblems, and the *recursion-vs-iteration trade-off* in more depth — all worth a follow-up tutorial once the base case + call stack model is solid.
- Stack-frame limits and tail-call behavior in specific languages evolve; check current docs for your runtime if you're pushing limits.

━━━━━━━━━━━━━━━━━━━━━━━

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full tutorial | Skill stopped at the structural pass | Step 8 forbids shipping an outline — always produce every section fully written |
| Tutorial could have been written without knowing the user's level or adjacent knowledge | Generic content, skipped Step 1 calibration | Header must name the calibrated level + adjacent knowledge; every analogy must reach for the adjacent knowledge |
| Wall-of-text explanation, no check-in | Skipped the comprehension probe and scaffolding rule | One new idea per paragraph; comprehension probe at the end is mandatory |
| Analogy without caveat ("it's just like a hash table") | Skipped the break-point rule | Every analogy ships with the place it breaks, in the same paragraph |
| Jargon teaching jargon | Vocabulary not calibrated to level | Beginner level requires inline definitions; show before you name |
| Learning path that's really a 40-task project plan | Confused tasks with milestones | 3–7 milestones cap; each milestone has a *capability*, not a task list |
| Mode confusion — asked "explain X" got a 20-step walkthrough | Skipped Step 2 mode selection | Mode is locked in the header; ambiguous requests get one disambiguating question |
| Exercises without answers | Treated exercises as homework, not teaching | Every exercise carries a worked answer with reasoning |
| No "where this breaks" — learner hits the failure mode unprepared | Skipped Step 6 inoculation | Section 4 is non-negotiable; 3–5 failure modes at this level |
| Teaching stale information as current | Skipped temporal-freshness caveat | Honest caveats section flags topics likely to have evolved |

---

## Quality check

- All 7 sections present and fully written (header, motivating example, core idea, body, where this breaks, exercises with answers, comprehension check, honest caveats)
- Header names the calibrated skill level and the adjacent knowledge — not generic
- Motivating example is concrete and is referenced at least 3 times in the body
- Mode is locked (EXPLAIN / WALKTHROUGH / LEARNING PATH) and the body order matches the mode (concept-first vs do-first vs milestone-first)
- Every analogy carries its break-point inline
- One new idea per paragraph in the body
- "Where this breaks" lists 3–5 level-appropriate failure modes
- Every exercise has a worked answer that shows reasoning, not just the result
- Comprehension check is an active probe (explain-back, counterfactual, or apply-elsewhere) — never "any questions?"
- Honest caveats name simplifications, scope boundaries, and temporal-freshness risk

---

## Integration

**Standalone** — produces a complete tutorial alone. Optionally:
- Feeds into: `temporal-research-protocol` (handoff when the topic is current/evolving — AI tools, web frameworks, APIs — so the freshness warning has teeth), `documentation` skill (if the user later wants to publish the tutorial for a third-party audience, that skill restructures it for that audience).

**Post-completion brief:** `teach-me-how invoked. Topic: [topic]. Mode: [type]. Level: [calibrated]. Comprehension check: [asked].`

# SKILL W.17 — PPTX-FIDELITY-AUDIT  [NEW]
