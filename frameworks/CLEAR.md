# CLEAR

[← Back to Frameworks guide](README.md)

## Stands for
- **C**oncise: Keep the prompt brief and free of filler
- **L**ogical: Organize the request in a clear, ordered structure
- **E**xplicit: State exactly what output you want
- **A**daptive: Adjust the prompt based on the results you get
- **R**eflective: Review the output and improve the prompt over time

## Best for
Refining prompts through iteration. It works well for teams that want to improve prompt quality over time, and for tasks where the first answer is rarely the final one, such as research, writing, and analysis.

## How to use
1. Write the prompt in as few words as possible without losing key details (**Concise**).
2. Arrange the request in a sensible order: background, task, then format (**Logical**).
3. Say exactly what you want, including format, length, and tone (**Explicit**).
4. If the result misses the mark, rewrite the prompt or add follow-up instructions (**Adaptive**).
5. After each attempt, note what worked and what didn't, and save the improved version (**Reflective**).

## Template
> **Concise:** [Short statement of the task, no filler].
> **Logical:** [Background first, then the task, then the output format].
> **Explicit:** [Exact output requirements: format, length, tone].
> **Adaptive:** [Follow-up adjustments if the first result is off].
> **Reflective:** [What worked, what to change in the next version].

## Example prompt
> **Concise:** Summarize the attached meeting notes for the sales team.
> **Logical:** The meeting covered Q4 targets, pipeline risks, and hiring. Start with decisions made, then list action items.
> **Explicit:** Use bullet points, no more than 150 words, with an owner and a due date for each action item.
> **Adaptive:** If any owner or date is missing from the notes, mark it as "To be confirmed" instead of guessing.
> **Reflective:** After the summary, list any parts of the notes that were unclear so I can improve the next prompt.

## Notes
- CLEAR has several versions. Another common one is Context, Length, Examples, Audience, Role. This version uses Concise, Logical, Explicit, Adaptive, Reflective. Pick one and use it consistently across the team.
- The Adaptive and Reflective steps happen after the first response. Record what you learn in the `examples/` folder.
- Use CLEAR when you expect to iterate. Use RACE or RISE when you want a one-shot structure.

---

[← Back to Frameworks guide](README.md) · [Main README](https://github.com/EliGOLDoner/prompt-frameworks/blob/main/communication/README.md)
