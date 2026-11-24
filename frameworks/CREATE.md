# CREATE

[← Back to Frameworks guide](README.md)

## Stands for
- **C**haracter: The role or persona the AI should take
- **R**equest: The task you want done
- **E**xamples: Samples of what a good result looks like
- **A**djustments: Changes, limits, or preferences that shape the answer
- **T**ype of output: The format, length, and structure of the result
- **E**xtras: Any other context, data, or instructions that help

## Best for
Creative and content-heavy tasks, such as writing articles, emails, scripts, or marketing copy. It works well when examples and fine-tuning matter, and when the output needs a specific style or format.

## How to use
1. Say who the AI should be (**Character**).
2. State the task clearly (**Request**).
3. Give one or two samples of the style or quality you want (**Examples**).
4. Add limits and preferences, such as tone, words to avoid, or audience (**Adjustments**).
5. Describe the output format and length (**Type of output**).
6. Add any background material or special instructions (**Extras**).

## Template
> **Character:** You are [role or persona].
> **Request:** [Task to complete].
> **Examples:** [One or two samples of the style or quality you want].
> **Adjustments:** [Tone, audience, words to avoid, limits].
> **Type of output:** [Format, length, structure].
> **Extras:** [Background, data, or other instructions].

## Example prompt
> **Character:** You are a senior copywriter for a B2B software company.
> **Request:** Write a product announcement email for our new reporting dashboard.
> **Examples:** Match the tone of this opening line: "Your Monday report just got a lot shorter."
> **Adjustments:** Keep the tone friendly and confident. Avoid jargon and exclamation marks. The audience is operations managers.
> **Type of output:** One email with a subject line, a 120-word body, and a single call to action.
> **Extras:** Mention that the dashboard is included in all current plans and launches on the first Monday of next month.

## Notes
- CREATE has more than one version. Another common one is Character, Request, Examples, Adjustments, Type of Output, Extras. This file uses that version. Some teams use different wording, so pick one and use it consistently across the team.
- Use CREATE instead of RACE or RISE when you want to supply examples and fine-tune the style.
- Save strong CREATE prompts in the `examples/` folder for reuse.

---

[← Back to Frameworks guide](README.md) · [Main README](https://github.com/EliGOLDoner/prompt-frameworks/blob/main/communication/README.md)
