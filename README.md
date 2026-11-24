# Prompt Frameworks Guide

How to pick a framework and use it yourself, with no one walking you through it.

## How to use a framework on your own

1. **Name the job.** Write one sentence: "I need ___ so that ___."
2. **Pick a framework** from the picker below. If unsure, start with RTF or RACE.
3. **Copy the Template** from that framework's file.
4. **Fill each letter in plain language.** An empty letter is a gap in your thinking, so fix it before you run the prompt.
5. **Add an audience line** (see below).
6. **Run it, then review** against your own acceptance criteria, not only whether the result "looks good".
7. **Refine in one follow-up** using CLEAR (is it concise, logical, explicit, adaptive, reflective?).
8. **Save what worked** in `examples/` so you and the team can reuse it.

## Picker: what am I trying to do?

| I need to... | Start with | Then add |
| :-- | :-- | :-- |
| Get something quick | RTF, APE | CLEAR to refine |
| Hit a specific outcome | TAG | ROSES for planning |
| Match an existing style or sample | CARE | CREATE |
| Break a process into steps | RISE | TRACE |
| Plan or solve a messy problem | ROSES | RISE |
| Control tone, style and audience | COSTAR | CARE |
| Explore creative options | CRISPE, CREATE | CLEAR |
| Give detailed multi-part instructions | TRACE | RACE |
| Improve a result over several passes | CLEAR | any |

Frameworks combine well. Use one to **set up** the prompt and another to **review** the output.

## Comparison table

| Framework | Stands for | Best for | Effort |
| :-- | :-- | :-- | :-- |
| RTF | Role, Task, Format | Quick, simple prompts | Low |
| APE | Action, Purpose, Expectation | Fast, lightweight prompts | Low |
| TAG | Task, Action, Goal | Short, goal-focused requests | Low |
| CARE | Context, Action, Result, Example | Prompts that need a sample result | Medium |
| RACE | Role, Action, Context, Expectation | Clear, structured requests | Medium |
| RISE | Role, Input, Steps, Expectation | Process-oriented tasks | Medium |
| ROSES | Role, Objective, Scenario, Solution, Steps | Problem-solving and planning | Medium |
| CLEAR | Concise, Logical, Explicit, Adaptive, Reflective | Iterative prompting | Medium |
| CREATE | Character, Request, Examples, Adjustments, Type of output, Extras | Creative, content-heavy tasks | Medium |
| CRISPE | Capacity/Role, Insight, Statement, Personality, Experiment | Creative work with several variations | Medium |
| TRACE | Task, Request, Action, Context, Example | Detailed task instructions | High |
| COSTAR | Context, Objective, Style, Tone, Audience, Response | Precise tone and audience control | High |

## Write for your audience

Add one line about who will read the output.

```
The audience is [who they are]. They care about [what matters to them]
and already know [their level of knowledge]. Use a [tone] tone.
```

| Audience | What to tell the AI |
| :-- | :-- |
| Executives | Lead with the conclusion, keep it short, focus on decisions and impact |
| Your team | Be direct and practical, include owners, steps and deadlines |
| Engineers | Be precise, include constraints, inputs, outputs and edge cases |
| Customers | Use plain language, focus on benefits, avoid jargon |
| Beginners | Define terms, use simple examples, go step by step |

## Worked examples (walk-throughs)

Real scenarios showing how the frameworks chain together:

- [Building an agentic design system from scratch](../examples/01-agentic-design-system.md)
- [Designing a conversational experience on an LLM](../examples/02-conversational-ux-on-llm.md)
- [Coaching a design team to use agentic frameworks](../examples/03-design-leader-coaching.md)

## Adding a new framework
1. Create `frameworks/NAME.md` using the standard template: Stands for, Best for, How to use, Template, Example prompt, Notes.
2. Add a row to the picker and comparison table.
3. Commit with the message `Add NAME framework`.
