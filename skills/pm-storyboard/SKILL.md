---
name: pm-storyboard
description: "6-frame concept storyboard for a stakeholder review"
---

# pm-storyboard

Turn a rough feature idea into a **complete 6-frame narrative storyboard** — a named character, a painful problem, real stakes, the feature appearing in use, the breakthrough, and the changed life after — written tight enough to read aloud in a concept review and land alignment in five minutes. The input is a feature and (ideally) who it's for; the output is a presentation-ready story a PM copies straight into a deck or doc.

> **Tier B — claude-sonnet.** Narrative construction and persona reasoning. No financial or security reasoning.

**The job this skill exists to do well:** most feature storyboards are thin because they're really just a spec in disguise — "the user has a problem, our feature solves it, now they're happy." That arc has no character, no genuine pain, and no evidence, so it persuades no one. This skill is opinionated about *dramatic truth*: every frame names a specific person feeling a specific emotion, Frames 2 and 3 are allowed to genuinely hurt, Frame 4 *shows the feature being used* rather than describing how it works, and Frame 5 carries concrete evidence the user can see. If the storyboard could have been written without knowing the actual feature — or if swapping the feature name wouldn't change a sentence — it failed.

---

## When to use / when not to

**Use it** whenever someone needs a feature, concept, or problem turned into a human story for alignment — stakeholder buy-in before committing to build, a concept review presentation, making an abstract feature tangible for a non-technical audience, or pressure-testing whether the team actually shares the same understanding of "the problem." Casual phrasings count: "make this land with execs," "show the before and after," "tell the story of this thing."

**Don't use it** for: writing the actual product requirements (→ `pm-prd` / `write-spec`), running the research that *establishes* the journey (→ `pm-discovery` / `user-research` — a storyboard validates or communicates a journey, it doesn't discover one), or a full pitch deck with market sizing and roadmap (→ `pm-pitch-deck`). The storyboard is one artifact, not the whole narrative.

---

## Workflow

**Step 1 — Lock the brief.** Collect: feature, character, audience, research basis. If the character is missing, don't stall — *name one* from the feature's obvious user, give them a role and a context, and flag it as an assumption ("Character assumed: Maya, finance manager — confirm or swap"). If there's no research basis, proceed anyway but mark the storyboard a *hypothesis to validate*, not a finding. Batch any genuinely blocking question into one ask, then proceed.

**Step 2 — Map the emotional arc first.** Before writing any frame, sketch the six emotion labels as a line: where it starts (usually neutral/calm), how far down Frames 2–3 go, and how high Frames 5–6 climb. The arc is the spine — if it's flat, the story won't land, and you fix that here, not after writing 6 frames.

**Step 3 — Write the painful half (Frames 1–3).** Establish the character in their normal world, introduce the obstacle, then make the stakes real. This half must genuinely hurt — see *Storyboard craft*. Resist the urge to rush to the solution.

**Step 4 — Write the redemptive half (Frames 4–6).** Introduce the feature *by showing it used*, deliver the breakthrough with concrete evidence, then show the changed life. Frame 4 never explains system mechanics.

**Step 5 — Write presenter notes.** Two or three lines per frame the PM can say aloud or anticipate — the question this frame answers, the objection it preempts, where to pause.

**Step 6 — Quality check.** Run the checklist below. If any line fails — flat arc, generic character, Frame 4 explaining mechanics, no evidence in Frame 5 — fix it before delivery. Never ship a storyboard that fails its own checklist.

---

## Storyboard craft

### The character is the whole game

"A user" is not a character; it persuades no one and aligns no one. A character is a *specific person*: name, role, organization size or context, and one detail that makes them real. "Maya, a finance manager at a 50-person startup who closes the books every month-end" beats "a finance user" because the audience can now picture her, and picturing her is what makes the pain feel like a real cost rather than an abstraction. Use the same character across all six frames — the story is one person's journey, not a montage. If you genuinely need two personas, run two storyboards; don't blend them.

### Frames 1–3 must earn the turn

The single most common failure is a storyboard where all six frames are mildly positive — the problem is a minor inconvenience and the feature is a nice-to-have. If Frames 2 and 3 don't hurt, Frame 5 has nothing to be a relief *from*, and the whole thing reads as marketing.

- **Frame 1 — Main Character.** Establish normal. Where they are, what they're doing, their baseline emotional state (usually calm, focused, or routine). This frame is the contrast everything else is measured against, so keep it genuinely ordinary — no foreshadowing.
- **Frame 2 — Problem Emerges.** The character tries to do something and hits an obstacle — something is missing, broken, slow, or manual. Show the *attempt* and the *friction*, concretely. Emotion drops to frustrated, confused, or blocked.
- **Frame 3 — "Oh Crap" Moment.** The consequence of the problem becomes real and time-bound. Not "this is annoying" but "the board deck is due in an hour and the numbers don't reconcile." Name the stakes (what's lost) and the urgency (why now). Emotion bottoms out — stressed, desperate, or resigned. This is the lowest point of the arc; let it be low.

### Frame 4 shows, never explains

Frame 4 is where storyboards quietly turn back into specs. The rule: *show the user taking one action and the product responding* — do not explain how the system works. "She clicked one button and the expense re-routed itself to the right approver" is a storyboard frame. "The system uses a rules engine to evaluate routing conditions" is a spec sentence, and your stakeholders do not care. The audience needs to know what the *user does and sees*, because that's what they're being asked to align on. One action, introduced as discovery — curious, hopeful, relieved.

### Frame 5 needs evidence the user can see

The "Aha" moment fails when it's just "and it worked." A breakthrough the audience believes is one with *evidence* — something the character sees, hears, or completes. "The reconciliation screen showed all green, and the variance line read $0.00" is evidence; "she was happy" is not. Evidence is what makes the emotional payoff earned rather than asserted. Emotion peaks here — delighted, relieved, confident.

### Frame 6 is lasting value, not a repeat of Frame 5

Frame 6 jumps forward in time — days or weeks later — and shows the *changed steady state*. The test: name something the character now takes for granted that used to be hard. Not "she used the feature again" but "month-end close now takes her an afternoon instead of three days, and she stopped dreading it." This is what the audience remembers and what justifies the build. Emotion settles into satisfied, empowered, in control.

### Format discipline

- **3–5 sentences per frame, hard cap.** Visual narrative wins over text density; if a frame needs more, it's carrying two beats — split or cut.
- **One scene, one action, one emotion label per frame.** The emotion label is not decoration — it's the proof the frame lands. If you can't name the emotion, the frame is too abstract to be a story beat yet.
- **Concrete over abstract everywhere.** Numbers, names, named tools, real artifacts. "Three days" beats "a long time." "The board deck" beats "an important document."

### The emotional arc is a deliverable, not a byproduct

Render the six emotion labels as an explicit arc in the output so the PM (and the room) can see the shape at a glance. A healthy arc starts neutral, dips hard through Frames 2–3, lifts at 4, peaks at 5, and resolves high at 6. A flat arc — six similar emotions — is the diagnostic that the story has no dramatic truth, and it should be caught and fixed before delivery.

---

## Output format

Always deliver all five sections, in this order. Never deliver a frame list with bracketed placeholders in place of the full storyboard.

```
## STORYBOARD — [Feature Name]

### 1. BRIEF
Feature · Audience · Character (name, role, context) · Research basis (or "hypothesis — to validate")

### 2. STORYBOARD

**Frame 1 — Setup**
[3–5 sentences: setting + character + normal baseline]
Emotion: [label]

**Frame 2 — Problem Emerges**
[3–5 sentences: the attempt + the obstacle]
Emotion: [label]

**Frame 3 — "Oh Crap" Moment**
[3–5 sentences: consequence becomes real + stakes + urgency]
Emotion: [label]

**Frame 4 — Solution Appears**
[3–5 sentences: feature shown in use, one user action — no system mechanics]
Emotion: [label]

**Frame 5 — "Aha" Moment**
[3–5 sentences: it works + concrete evidence the user sees]
Emotion: [label]

**Frame 6 — Life After**
[3–5 sentences: changed steady state X days later + lasting value]
Emotion: [label]

### 3. EMOTIONAL ARC
[the 6 emotion labels rendered as a line, with a one-line read on the shape]

### 4. PRESENTER NOTES
[2–3 lines per frame: what to say, what objection it preempts, where to pause]

### 5. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"storyboard our new auto-categorization feature for the concept review next week"* — feature: auto-categorization of expenses; character: not given (assumed); audience: mixed; research basis: not given.

### 1. BRIEF
Feature: **Auto-categorization** — expenses are automatically assigned a GL category and routed to the right approver on submission, instead of being manually coded by finance.
Audience: mixed (execs + engineering + design at concept review).
Character: **assumed** — Maya, a finance manager at a 75-person SaaS startup, owns month-end close. *Confirm or swap before presenting.*
Research basis: **hypothesis — to validate.** No discovery cited; this storyboard is a journey to test with finance users, not a finding.

### 2. STORYBOARD

**Frame 1 — Setup**
It's the 2nd of the month. Maya, finance manager at a 75-person SaaS startup, sits down with her coffee and opens the expense queue. There are 340 expenses from last month waiting to be categorized and approved. This is routine — she blocks two days for it every month and has done so for two years.
Emotion: calm, routine

**Frame 2 — Problem Emerges**
She starts coding expenses one by one — picking a GL category from a dropdown, then figuring out which department head needs to approve each one. Half of them are ambiguous: a $400 charge labeled only "Amazon," a recurring SaaS tool she doesn't recognize, a travel expense with no project tag. For each one she has to Slack the submitter and wait. By lunch she's done 60 of 340.
Emotion: frustrated, bogged down

**Frame 3 — "Oh Crap" Moment**
It's now the 4th. The CFO needs the board deck numbers by end of day tomorrow, and the close can't finish until every expense is categorized and approved. Maya still has 180 expenses in limbo, a dozen submitters haven't replied, and two department heads are out. She's looking at a late night, and she knows the numbers she rushes through will have errors she'll be fixing next month.
Emotion: stressed, cornered

**Frame 4 — Solution Appears**
This month, when expenses come in, each one already has a category and an approver attached — assigned the moment it was submitted. Maya opens the queue on the 2nd and sees 340 expenses, 310 of them already categorized and routed. For the 30 the system wasn't sure about, it's flagged them and put them at the top. She clicks the first flagged one, picks a category, and the rest of that vendor's expenses update to match.
Emotion: curious, then relieved

**Frame 5 — "Aha" Moment**
By 11am on the 2nd, Maya's queue is empty. The approvals dashboard shows 310 expenses already moving to the right department heads without her touching them, and the 30 flagged ones resolved in under an hour. The "uncategorized" count — a number that used to sit in the hundreds for days — reads 0. She double-checks a sample of the auto-assigned categories against last month's manual ones; they match.
Emotion: confident, a little amazed

**Frame 6 — Life After**
It's three months later. Month-end close, the part Maya used to dread and block two days for, now takes her an afternoon. She spends the time she got back on the cash-flow forecast the CFO has wanted for a year. The board deck numbers go out on the 3rd, not the 5th, and she's stopped finding miscoding errors to clean up the following month. "Categorizing expenses" is no longer a thing she thinks about.
Emotion: in control, empowered

### 3. EMOTIONAL ARC
calm → frustrated → **stressed (low point)** → relieved → confident → **in control (resolved high)**
Read: healthy arc — a genuine dip through Frames 2–3 (the manual slog and the deadline crunch), a clear turn at Frame 4, and a resolution at Frame 6 that sits higher than the Frame 1 baseline. The story has a real before and after.

### 4. PRESENTER NOTES
- **Frame 1** — Set the scene fast; the point is just "this is normal and it's a known cost." Don't linger.
- **Frame 2** — This is where engineering will picture the rules problem; let them. The beat to land is *how much human waiting* the current flow has.
- **Frame 3** — Pause here. This frame is the cost of *not* building it. If the room doesn't feel the deadline pressure, the rest won't matter. Tie it to the board deck — execs feel that.
- **Frame 4** — Resist questions about *how* categorization works; redirect: "we'll cover the model in the spec — here the point is what Maya does, which is almost nothing." One action: she fixes a flag, similar expenses follow.
- **Frame 5** — The "uncategorized count reads 0" line is the proof point. Say the number. Pre-empt the accuracy objection with the sample-check sentence.
- **Frame 6** — This is the slide they'll remember. The forecast she now has time for is the strategic upside — name it. Close on "no longer a thing she thinks about."

### 5. QUALITY CHECK
- All 6 frames present and fully written, 3–5 sentences each ✅
- Character is named, specific, and the same person across all 6 frames ✅
- Frames 2 and 3 genuinely hurt — real friction, real deadline stakes ✅
- Frame 4 shows one user action, no system mechanics ✅
- Frame 5 carries concrete evidence Maya can see (empty queue, count = 0, sample check) ✅
- Frame 6 names a lasting changed state, not a repeat of Frame 5 ✅
- Every frame has exactly one emotion label; arc dips and resolves higher than baseline ✅
- Storyboard is feature-specific — swapping the feature name would break every frame ✅
- Research basis is honestly flagged as a hypothesis to validate ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full deliverable | Skill stopped at the frame structure / left bracketed placeholders | Step 6 forbids shipping placeholders — every frame written in full, 3–5 sentences |
| Storyboard could have been written without the specific feature | Generic arc ("user has problem, feature fixes it") instead of feature-specific detail | Every frame names concrete artifacts and actions tied to *this* feature; the swap test must break it |
| "A user" instead of a character | Persona skipped or left abstract | Name them, give a role + context + one real detail; if unknown, assume and flag |
| All 6 frames are mildly positive | Rushed past the pain to the solution | Frames 2 and 3 must genuinely hurt — real friction, time-bound stakes; the arc must have a low point |
| Frame 4 explains how the system works | Spec thinking leaked into the storyboard | Show one user action and the visible response; system mechanics belong in the PRD |
| Frame 5 is "and it worked" | No evidence | The breakthrough needs something the character sees, hears, or completes — name it |
| Frame 6 just repeats Frame 5 | No time jump, no steady-state | Jump forward; name something now taken for granted that used to be hard |
| No emotion labels, or six similar ones | Story has no dramatic arc | Every frame gets one label; render the arc; a flat arc means the story doesn't land — fix before delivery |
| Two personas blended into one journey | Trying to cover all users at once | One character per storyboard; run a second storyboard if needed |
| Storyboard presented as fact when it's a guess | Research basis not stated | Flag explicitly as a hypothesis to validate when no discovery backs it |

---

## Quality check

- All 6 frames are present and fully written (3–5 sentences each) — no placeholders, no outline.
- The character is named, specific (role + context + one real detail), and the *same person* in every frame.
- Frames 1–3 form a real descent: ordinary baseline → friction → time-bound stakes that genuinely hurt.
- Frame 4 shows one user action and the visible response — zero system-mechanics explanation.
- Frame 5 contains concrete evidence the character can see, hear, or complete — not just "it worked."
- Frame 6 jumps forward in time and names a lasting changed state distinct from Frame 5.
- Every frame has exactly one emotion label; the rendered arc dips at 2–3 and resolves higher than the Frame 1 baseline.
- The storyboard is feature-specific: swapping the feature name would break the sentences.
- Research basis is stated honestly — a finding if backed by discovery, a hypothesis to validate if not.

---

## Integration

**Standalone** — produces a complete, presentation-ready storyboard alone. Optionally:
- Fed by: `pm-discovery` / `user-research` (use a researched journey as the basis instead of a hypothesis) and `pm-personas` (use an established persona as the character).
- Feeds into: `pm-prd` / `write-spec` (the storyboard frames the problem the spec then details), `pm-pitch-deck` (drop the storyboard in as the narrative slides), and `ai-cinema-studio` (the 6 frames map onto a visual/video treatment).
</invoke>
