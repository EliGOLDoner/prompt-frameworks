# ROSES

[← Back to Frameworks guide](README.md)

## Stands for
- **R**ole: Who the AI should act as
- **O**bjective: What you want to achieve
- **S**cenario: The situation or context the task sits in
- **S**olution: The kind of answer or output you expect
- **E**xamples/Steps: How the work should be done, or what a good result looks like

## Best for
Problem-solving and planning tasks, such as drafting a project plan, solving a business problem, or writing a process guide. It works well when the AI needs a clear goal, a realistic situation, and a defined way of working.

## How to use
1. Tell the AI who it should be (**Role**).
2. State the goal in one clear sentence (**Objective**).
3. Describe the situation, constraints, and audience (**Scenario**).
4. Say what the final answer should look like, including format and length (**Solution**).
5. Give the steps you want followed, or an example of a good result (**Steps**).

## Template
> **Role:** You are [role].
> **Objective:** Your goal is to [objective].
> **Scenario:** [Situation, background, constraints, audience].
> **Solution:** Deliver [format, length, tone].
> **Steps:** [Step 1, Step 2, Step 3] or [example of a good result].

## Example prompt
> **Role:** You are an experienced project manager.
> **Objective:** Create a 4-week rollout plan for a new internal reporting tool.
> **Scenario:** We are a team of 12 people across two time zones. The tool replaces a manual spreadsheet process, and some team members are resistant to change.
> **Solution:** Provide a week-by-week plan in a table with columns for task, owner, and deadline. Keep it under 300 words.
> **Steps:** First identify risks, then plan training, then plan the launch, and finish with a feedback check in week 4.

## Notes
- ROSES has more than one version. Another common one is Role, Objective, Scenario, Expected Solution, Steps. This version uses Role, Objective, Scenario, Solution, Steps. Pick one and use it consistently across the team.
- ROSES is close to RACE and RISE. Use ROSES when the Scenario and the Steps matter most.
- Save strong ROSES prompts in the `examples/` folder for reuse.

---

[← Back to Frameworks guide](README.md) · [Main README](https://github.com/EliGOLDoner/prompt-frameworks/blob/main/communication/README.md)
