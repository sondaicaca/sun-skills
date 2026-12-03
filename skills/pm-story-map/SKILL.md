---
name: pm-story-map
description: "user story map: backbone + cards + release slices + explicit MVP line"
---

# pm-story-map

Turn a feature or epic into a **complete user story map**: a left-to-right backbone of user activities, the steps under each, concrete user stories, and horizontal release slices with an explicit MVP line — plus a written MVP definition and its validation metric. The input is a rough feature idea; the output is a release plan a team can pull straight into a backlog.

> **Tier B — claude-sonnet.** Planning and structured construction. No financial or security reasoning.

**The job this skill exists to do well:** most story maps fail in one of two ways — they quietly become a feature checklist (every card starts with "build"), or they grow without limit because nobody draws the MVP line. Both produce a map that looks organized but answers nothing. This skill is opinionated about the *MVP conversation*: the backbone is always user goals in journey order, every story is phrased from the user's point of view, and the release slices are cut by **outcome** — each slice must let a real user finish their journey, even if imperfectly. If the map could have been drawn without knowing this specific feature's users and journey, it failed.

---

## When to use / when not to

**Use it** whenever someone needs to scope a release, define an MVP, organize an epic's stories into a sequence, or visualize a user journey before committing to a backlog — including casual phrasings like "what's the smallest version we can ship" or "help me plan the releases."

**Don't use it** for: splitting one oversized story into smaller ones (→ `pm-story-split` — though the map often surfaces which stories need it), writing the hypothesis that justifies the epic in the first place (→ `pm-epic-hypothesis`, which feeds this skill), or sketching UI flow screen-by-screen (→ `pm-storyboard`, which this skill feeds).

---

## Workflow

**Step 1 — Lock the brief.** Collect: feature/epic, primary persona, the journey (from X to Y), and any known constraints (deadline, team size, tech limits). If the persona or journey is missing and can't be safely inferred, ask one batched question, then proceed. Never stall — if a constraint is unknown, default to "none stated" and note it; the map still works, the MVP line is just less sharp.

**Step 2 — Build the backbone.** Walk the user journey in time sequence, as if explaining it to a new teammate. Each *activity* is a user goal, not a feature — "Find a meal plan," not "Build the catalog page." Arrange them left to right. This is the spine; everything else hangs off it.

**Step 3 — Explore the steps.** Under each activity, lay out the key tasks a user takes — including alternate paths, edge cases, and failure paths. Steps are still user actions, just finer-grained than activities.

**Step 4 — Write the stories.** Under each step, write specific user stories in the form *"As a [persona], I want [action], so that [outcome]."* One step usually carries 1–4 stories across releases.

**Step 5 — Slice for outcomes.** Draw the MVP line first: the smallest set of stories that still lets the persona complete the *whole journey* end to end. Then cut Release 2, Release 3 below it. Slice by outcome, never by feature completeness (see *Slicing craft*).

**Step 6 — Validate the slices.** For each slice, ask out loud: "Can the persona accomplish [the journey outcome] with just this slice?" If no, pull cards up. If a slice is bloated, push cards down. Write the MVP definition and its validation metric.

**Step 7 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a map that fails its own checklist.

---

## Map craft

### The backbone is goals, not features

The backbone is the part that goes wrong most often. The test for every backbone card: **could the user have this goal even if your product didn't exist?** "Decide what to eat this week" — yes, that's a real human goal. "Open the meal catalog" — no, that's your feature. If a card starts with *build*, *implement*, *create*, *add*, or names a screen, it's a feature hiding in the backbone. Rephrase it as the goal the feature serves.

Arrange activities in **time order**, left to right — the sequence the user actually moves through, not the order you'd build them in. A backbone in implementation order is the second-most-common failure; it reads fine in the workshop and falls apart in the first sprint because stories land under the wrong activity.

A good backbone is short — usually 4–8 activities for a feature, more only for a whole product. If you have fifteen, some are steps, not activities.

### Steps: where the alternate paths live

Steps are the tasks inside an activity. This is where you deliberately go looking for the unhappy paths — the "what if the user has no payment method," the "what if the delivery window is full." Those edge-case steps are what make the map honest. If every step is a happy path, the map is a brochure, not a plan.

### Stories: always from the user's chair

Every story uses *"As a [persona], I want [action], so that [outcome]."* The **so that** clause is not decoration — it's the test of whether the story belongs on the map at all. If you can't write a real user outcome, the story is probably a technical task and belongs in the team's breakdown, not the map.

Keep stories thin enough to slice. A story that can't fit entirely above or entirely below a release line is too big — flag it for `pm-story-split` rather than letting it straddle the MVP line.

---

## Slicing craft

### Slice by outcome, not by feature completeness — Patton's rule

This is the single rule that makes story mapping worth doing. A horizontal slice must let a user accomplish something valuable **end to end**, even if imperfectly.

> **Wrong slice:** "Build the frontend for all features, then the backend." — nothing is usable until both halves are done.
> **Right slice:** "User can complete the core journey with basic UI and a real backend." — usable on day one, polished later.

The MVP slice cuts *across the whole backbone*, taking the thinnest viable story from each activity — the "walking skeleton." It's ugly and minimal, but a user can walk the entire journey. Release 2 thickens it; Release 3 thickens it more. You are slicing the map **horizontally**, never carving off a vertical column of fully-finished activities.

### Drawing the MVP line

Ask the forcing question: *"What is the minimum this persona needs to accomplish their goal — the actual goal, not a fragment of it?"* Then:

| If a slice... | Do this |
|---|---|
| ...skips an activity entirely (user can't get through) | Pull a thin story from that activity up into the MVP |
| ...is bloated with nice-to-haves | Push the polish stories down to R2 |
| ...contains a story that can't fit fully above the line | Flag it for `pm-story-split`, then re-slice |
| ...has no story under an activity in *any* release | The backbone card may be wrong — re-check it's a real goal |

Constraints (deadline, team size) sharpen the line: a 3-week deadline with two engineers means the MVP slice is genuinely thin. Note the constraint next to the line so the trade-off is visible.

### The MVP definition is prose, not a slice

The slice shows *what's in*; the MVP definition says *what it proves*. Write one or two sentences naming what the user can accomplish, plus the **validation metric** — the observable signal that tells you the MVP worked. "70% of new users reach first delivery within 10 minutes" is a metric; "users like it" is not.

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline or a bare table in place of the full package.

```
## Story Map: [Feature / Epic Name]

### 1. BRIEF
User (persona) · Journey (from X to Y) · Known constraints · Assumptions made

### 2. BACKBONE
[Activity 1] → [Activity 2] → [Activity 3] → ...
(one line per activity confirming it is a user goal, not a feature)

### 3. STORY MAP
| Activity 1 | Activity 2 | Activity 3 | ... |
|---|---|---|---|
| Step 1.1   | Step 2.1   | Step 3.1   |     |
| Story A (MVP) | Story C (MVP) | Story E (MVP) | |
| Story F (R2)  | Story G (R2)  | Story H (R2)  | |
| Story J (R3)  |               | Story K (R3)  | |
(stories phrased "As a [persona], I want…, so that…")

### 4. RELEASE SLICES
MVP — [what the user can do end-to-end]
Release 2 — [what it adds]
Release 3 — [what it adds]

### 5. MVP DEFINITION
[1-2 sentences: what the persona can accomplish with the MVP slice]
[Validation metric: the observable signal that the MVP worked]

### 6. OPEN QUESTIONS
[unknowns, assumptions to confirm, stories flagged for pm-story-split]

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"build a user story map for a meal-kit subscription app's onboarding-to-first-delivery flow"* — feature: meal-kit onboarding; persona: inferred as a busy first-time subscriber; journey: inferred as "from downloading the app to receiving their first box"; constraints: none stated.

## Story Map: Meal-Kit Onboarding → First Delivery

### 1. BRIEF
**User:** Priya, a busy first-time subscriber who wants dinner sorted without grocery trips.
**Journey:** From installing the app to receiving and cooking her first delivered box.
**Known constraints:** None stated — MVP line drawn for "smallest journey that proves the model," not against a fixed deadline.
**Assumptions made:** Persona and journey were inferred from the feature name (no persona supplied); single primary persona; payments and a delivery network already exist as platform capabilities.

### 2. BACKBONE
[Discover the service] → [Choose a meal plan] → [Set up the account] → [Schedule the first delivery] → [Receive the box] → [Cook the first meal]

- *Discover the service* — a real user goal (deciding whether this solves her problem), not a feature.
- *Choose a meal plan* — her goal of matching meals to her diet and household; not "build the catalog."
- *Set up the account* — her goal of becoming a customer; not "implement auth."
- *Schedule the first delivery* — her goal of getting food when she'll be home.
- *Receive the box* — her goal of actually getting the goods in hand.
- *Cook the first meal* — the goal the whole product exists to serve; the journey isn't done until this happens.

### 3. STORY MAP

| Discover the service | Choose a meal plan | Set up the account | Schedule the first delivery | Receive the box | Cook the first meal |
|---|---|---|---|---|---|
| **Step:** Learn what it is | **Step:** Pick diet & portions | **Step:** Create login | **Step:** Pick delivery slot | **Step:** Track the box | **Step:** Follow the recipe |
| As Priya, I want to see sample menus on the landing screen, so that I can judge if the food fits me. *(MVP)* | As Priya, I want to choose a diet (omnivore / veggie) and a 2- or 4-person size, so that the meals match my household. *(MVP)* | As Priya, I want to sign up with email + password, so that I can save my plan. *(MVP)* | As Priya, I want to pick a delivery day from available slots, so that the box arrives when I'm home. *(MVP)* | As Priya, I want a confirmation with the delivery date, so that I know when to expect it. *(MVP)* | As Priya, I want step-by-step recipe cards in the app, so that I can cook without guessing. *(MVP)* |
| As Priya, I want to read a 30-second "how it works" explainer, so that I understand the commitment. *(R2)* | As Priya, I want to swap individual meals in my box, so that I avoid ingredients I dislike. *(R2)* | As Priya, I want to sign up with Apple/Google, so that it's faster. *(R2)* | As Priya, I want to set a recurring weekly slot, so that I don't re-pick every week. *(R2)* | As Priya, I want live driver tracking on delivery day, so that I'm not caught out. *(R2)* | As Priya, I want to rate the meal after cooking, so that future boxes improve. *(R2)* |
| As Priya, I want to see reviews from people like me, so that I trust it. *(R3)* | As Priya, I want AI plan suggestions based on a taste quiz, so that I don't have to browse. *(R3)* | | As Priya, I want to pause or skip a week in two taps, so that travel doesn't waste a box. *(R3)* | As Priya, I want to leave delivery instructions, so that the box is left safely. *(R3)* | As Priya, I want video cooking guidance, so that harder recipes feel doable. *(R3)* |

### 4. RELEASE SLICES
**MVP** — Priya can go from seeing sample menus, to picking a diet and portion size, to creating an account, to choosing a delivery slot, to getting a confirmation, to cooking her first meal from in-app recipe cards. The entire journey is walkable, basic but real.
**Release 2** — Thickens every activity: an explainer for trust, meal swaps for control, social login for speed, recurring slots, live tracking, and a post-cook rating loop.
**Release 3** — Reduces friction and adds delight: social proof, an AI taste quiz that replaces manual browsing, pause/skip for life events, delivery instructions, and video cooking guidance.

### 5. MVP DEFINITION
With the MVP slice, a first-time subscriber can complete the full onboarding-to-first-delivery journey — discover, choose, sign up, schedule, receive, and cook — using basic UI and the real fulfillment backend. It proves the core question: *will someone go from install to a cooked meal without dropping out?*
**Validation metric:** ≥ 60% of users who finish account setup receive and cook a first box within 14 days (measured by an in-app "I cooked this" tap on a recipe card).

### 6. OPEN QUESTIONS
- Persona was inferred — confirm "busy first-time subscriber" is the real primary user, or whether the team is targeting an existing-customer re-onboarding flow instead.
- "Pick diet & portions" (MVP) bundles diet *and* household size *and* allergy handling once allergies are considered — flag for `pm-story-split` before sprint.
- Is a delivery network a given, or does the MVP need a manual fulfillment fallback? This decides whether "Schedule the first delivery" hides a hard dependency.
- Payment is assumed to be a platform capability and is not on the map — confirm, or add a "Pay for the plan" activity to the backbone.

### 7. QUALITY CHECK
- All 7 sections present and fully written ✅
- Every backbone card is a user goal, not a feature — none start with "build/implement" ✅
- Backbone is in user-journey time order, not build order ✅
- Every story uses "As a [persona], I want…, so that…" with a real outcome ✅
- An MVP line is drawn, and the MVP slice spans the whole backbone (walking skeleton) ✅
- Each slice lets the persona finish the journey end-to-end ✅
- MVP definition includes a concrete, observable validation metric ✅
- Oversized/straddling stories flagged for `pm-story-split` ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full deliverable | Skill stopped at the backbone or a bare table | Step 7 forbids shipping an outline — produce all 7 sections fully written, including stories, slices, and the MVP definition |
| Map becomes a feature list | Cards start with "build"/"implement" or name screens | Every backbone and step card must be a user *goal or action* — apply the "could the user have this goal without your product?" test |
| No MVP line drawn | Slicing step skipped; map grows unbounded | Draw the MVP line first in Step 5 — it is the forcing function the whole skill exists for |
| Backbone in implementation order | Cards arranged by what's easy to build | Arrange strictly in user-journey time order; build order is the team's problem, not the map's |
| Slice carved vertically (one finished activity) | Slicing by feature completeness, not outcome | Cut horizontally — the MVP slice takes a thin story from *every* activity so the journey stays walkable |
| Stories with no "so that" outcome | Technical tasks smuggled onto the map | If you can't write a real user outcome, it's not a story — move it to the team's task breakdown |
| Story straddles the MVP line | Story too large to fit one slice | Flag for `pm-story-split` and re-slice once it's broken down |
| MVP defined as "users like it" | No observable validation metric | The MVP definition must name a measurable signal — a percentage, a count, a time |

---

## Quality check

- All 7 sections present and fully written — backbone, full story map table, slices, MVP definition, open questions.
- Every backbone card is a user goal, not a feature or a screen name.
- Backbone activities are in user-journey time order.
- Every story is phrased "As a [persona], I want…, so that…" with a genuine user outcome.
- An explicit MVP line exists, and the MVP slice spans the entire backbone (walking skeleton, not a vertical column).
- Each release slice lets the persona complete the journey end-to-end.
- The MVP definition includes a concrete, observable validation metric.
- Any oversized or line-straddling story is flagged for `pm-story-split`.
- The map references this feature's actual persona and journey — it could not have been written for a generic product.

---

## Integration

**Standalone** — produces a complete story map package alone. Optionally:
- Fed by: `pm-epic-hypothesis` (a confirmed epic → map its stories).
- Feeds into: `pm-story-split` (large or line-straddling stories → split them), `pm-storyboard` (MVP slice → sketch the screen flow).
- Workshop format: can be run as part of `pm-workshops-suite`.
</invoke>
