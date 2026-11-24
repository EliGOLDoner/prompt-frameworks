# Example 2: Design a conversational experience on an LLM

**Role:** Conversational product designer
**Goal:** Research and prototype how people interact with an embedded assistant, define what "good" looks like between the user and the agent or tools, and share it with teams outside design.

## The flow

| Stage | Question you are answering | Framework |
| :-- | :-- | :-- |
| 1. Research | What do users try to do, and where do they get stuck? | CRISPE |
| 2. Journey | What is the human-to-agent flow? | RISE |
| 3. Voice | How should the assistant sound and respond? | COSTAR |
| 4. Acceptance | What counts as a correct or acceptable response? | TAG |
| 5. Handoff | How do other teams build on this? | RACE |
| 6. Review | Is it working? | CLEAR |

## Stage 1: Research synthesis with CRISPE
```
Capacity/Role: You are a conversation design researcher.
Insight: [Paste interview notes, transcripts or support logs.]
Statement: Identify the top user intents, the moments of friction and
the points where users lose trust in the assistant.
Personality: Analytical and evidence-based. Quote the source for each finding.
Experiment: Give three alternative ways to group these intents so I
can compare them.
```

**Check:** Does each theme trace to real evidence? Discard any that do not.

## Stage 2: Journey mapping with RISE
```
Role: You are a conversation designer.
Input: [Paste the top intents from Stage 1.]
Steps: For each intent map: user trigger, assistant response, possible
clarifying question, tool or data the assistant needs, success state,
failure and recovery.
Expectation: A table per intent that I can turn into a prototype flow.
```

## Stage 3: Voice and response design with COSTAR
```
Context: An assistant embedded in [platform] helping users with [task].
Objective: Draft responses for the flows above.
Style: Clear and direct.
Tone: Calm, helpful, never overconfident.
Audience: [Who they are and what they already know.]
Response: Short replies with a next-step suggestion. Say so when the
assistant is unsure or lacks access.
```

**Prototype tip:** Test the same flow with two tones and compare how users react.

## Stage 4: Acceptance criteria with TAG
This is the back-and-forth between the human, the agent and its tools.

```
Task: Define acceptance criteria for the [intent] flow.
Action: Write criteria in the form "Given / When / Then" covering:
correct answer, missing information, tool failure, unsafe or
out-of-scope requests, and handoff to a human.
Goal: Criteria an engineer can test and a designer can review.
```

**Check:** Each criterion should be pass/fail. Rewrite any that need opinion to judge.

## Stage 5: Share with teams outside design using RACE
Package your design intent so others can build with it. This might be a shared prompt library, an agent configuration or a tool server your team maintains.

```
Role: You are a design-to-engineering liaison.
Action: Turn our conversation design into a handoff package.
Context: [Paste flows, voice guide and acceptance criteria.]
Expectation: A one-page summary, a list of intents with their
criteria, the tools or data each flow needs, and open questions
for engineering and product.
```

Ask engineering which delivery route fits their setup. Your design rules (voice, criteria, flows) should live in one versioned place so everyone builds from the same source.

## Stage 6: Review with CLEAR
Run the CLEAR checks on transcripts from testing. Ask: where did the assistant break its own rules, and which rule was unclear?

## What to save
- Intent list and journey tables
- Voice guide as a reusable COSTAR block
- Acceptance criteria per flow
- The handoff package template

## Where time shifts
Less time rewriting copy by hand, more time on research evidence, edge cases and shared criteria with other teams.
