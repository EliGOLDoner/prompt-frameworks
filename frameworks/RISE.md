# RISE

[← Back to Frameworks guide](README.md)

## Stands for
- **R**ole: Who the AI should act as
- **I**nput: The information, data, or material the AI should work with
- **S**teps: The sequence of actions the AI should follow
- **E**xpectation: The desired outcome, format, or quality of the result

## Best for
Tasks that follow a process, such as analyzing a document, transforming data, reviewing a draft, or producing a structured report. It works well when you have source material and want the AI to work through it in a set order.

## How to use
1. Assign a **Role** that fits the task.
2. Provide the **Input**: paste the text, data, or details the AI needs to work with.
3. List the **Steps** in order. Number them so the AI follows the sequence.
4. Define the **Expectation**: the final format, tone, length, and what a good result looks like.

## Template
> **Role:** You are a [role].
> **Input:** [Text, data, or details to work with].
> **Steps:**
> 1. [First step]
> 2. [Second step]
> 3. [Third step]
> **Expectation:** [Format, tone, length, success criteria].

## Example prompt
> **Role:** You are a customer support quality analyst.
> **Input:** Below are 20 customer support tickets from last week: [paste tickets].
> **Steps:**
> 1. Group the tickets by main issue.
> 2. Count how many tickets fall into each group.
> 3. Identify the top three recurring problems.
> 4. Suggest one improvement for each problem.
> **Expectation:** Present the results as a table followed by a short summary of no more than 100 words, in a clear and neutral tone.

## Notes
- Some teams define RISE as Role, Instructions, Steps, End goal. Pick one version and use it consistently across the team.
- RISE is the best fit when the order of the work matters. Use RACE when you just need a quick, simple prompt.
- Keep each step short and specific. Vague steps lead to vague results.

---

[← Back to Frameworks guide](README.md) · [Main README](https://github.com/EliGOLDoner/prompt-frameworks/blob/main/communication/README.md)
