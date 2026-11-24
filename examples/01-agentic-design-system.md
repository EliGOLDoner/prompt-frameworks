# Example 1: Build an agentic design system from scratch

**Role:** Product designer working inside a complex system
**Goal:** Create foundational libraries first, then build components on top of them, with AI agents helping at each layer.

## The idea
Work in layers. Each layer's output becomes **Context** for the next layer.

| Layer | What you produce | Framework |
| :-- | :-- | :-- |
| 0. Plan | Scope, principles, success criteria | ROSES |
| 1. Foundations | Tokens: color, type, spacing, motion | RISE |
| 2. Rules | Naming, usage and accessibility rules | TRACE |
| 3. Components | Specs per component, with states | CARE |
| 4. Review | Gaps, inconsistencies, fixes | CLEAR |

## Step 1: Plan with ROSES
Use it to decide what you are building and why before any tokens exist.

```
Role: You are a senior design systems lead.
Objective: Define the scope and principles for an agentic design system
that AI agents and designers can both use to produce consistent UI.
Scenario: [Describe your platform, teams, tools and constraints.]
Solution: A short charter with principles, in-scope and out-of-scope
items, and success criteria.
Steps: List the phases in order, with the output of each phase.
```

**Check:** Are the success criteria measurable? Save the charter. It becomes shared Context for everything below.

## Step 2: Foundations with RISE
Foundations are process-driven, so RISE fits.

```
Role: You are a design tokens specialist.
Input: [Paste your charter, brand notes and existing styles.]
Steps: 1) Audit existing values. 2) Propose a token structure
(primitive, semantic, component). 3) Define naming conventions.
4) Flag conflicts.
Expectation: A token table with name, value, purpose and usage note,
readable by both humans and agents.
```

**Check:** Could an agent pick the right token from the name and purpose alone? If not, tighten the descriptions.

## Step 3: Rules with TRACE
Rules need detail, so use TRACE.

```
Task: Write usage rules for the foundation tokens.
Request: Cover when to use each token, when not to, and accessibility
limits such as contrast.
Action: Produce rules as clear do/don't statements.
Context: [Paste the token table and charter.]
Example: [Paste one rule written the way you like it.]
```

**Why this matters for agents:** An agent follows explicit rules far better than implied taste. Write the rules as if the reader has no context.

## Step 4: Components with CARE
Now build each component from your foundations. Repeat per component.

```
Context: We have the token set and rules above. Components must use
only these tokens.
Action: Specify a [Button] component.
Result: Anatomy, variants, states (default, hover, focus, disabled,
error), token mapping, accessibility notes and usage guidance.
Example: [Paste a finished component spec as the model.]
```

**Check:** Does every value map to a token? Any hard-coded value is a defect.

## Step 5: Review with CLEAR
After each layer, review before moving on.

```
Review this output against the CLEAR checks:
Concise: anything redundant?
Logical: does the order make sense?
Explicit: any vague or implied rules?
Adaptive: will this work for other products and themes?
Reflective: what is missing or risky?
List fixes in priority order.
```

## What to save
- The charter, token table and rule set in your repo
- Your best component spec as the CARE Example for future components
- The review checklist as a reusable prompt

## Where time shifts
You spend **less time** on repetitive spec writing and **more time** on principles, rules and review. Those are the parts that decide whether the system holds together.
