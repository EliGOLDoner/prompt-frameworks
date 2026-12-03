# Contributing to prompt-frameworks

Thanks for your interest in this reference library. This guide explains how to suggest or add content so everything stays consistent.

## What belongs here

- `frameworks/`: prompt-engineering frameworks (COSTAR, RACE, and so on)
- `communication/`: writing and speaking frameworks (AIDA, SCQA, and so on)
- `examples/`: worked walk-throughs that show frameworks in real use

## Adding a framework

1. Create a new file in the right folder. Use an uppercase acronym for the filename, for example `frameworks/NAME.md`.
2. Use the standard template:

   ```markdown
   # ACRONYM

   ## Stands for
   ## Best for
   ## How to use
   ## Template
   ## Example prompt
   ## Notes

   ---

   [← Back to Frameworks guide](README.md) · [Main README](../README.md)
   ```

3. Add a row to the picker and comparison table in the folder's `README.md`.
4. Add it to the main `README.md` if it is a core framework.

## Adding an example

1. Create a new file in `examples/` with a numbered, lowercase, hyphenated name, for example `04-customer-support-bot.md`.
2. Include the situation, the goal, the step-by-step prompts, what to check, and what to save.
3. Link the frameworks you used.
4. Add a row to `examples/README.md`.
5. Don't include confidential or personal information.

## Commit message style

Keep messages short, in the imperative mood, and specific.

| Type of change | Example message |
| :------------- | :-------------- |
| New framework | `Add NAME framework` |
| New example | `Add customer support bot example` |
| Edit | `Update RACE example prompt` |
| Fix | `Fix broken link in frameworks README` |
| Docs | `Update main README links` |

## Review process

- Anyone can suggest changes by opening an issue or a pull request from a fork.
- The maintainer reviews all pull requests and may ask for edits before merging.
- Reviewers check the template, links, table rendering and wording.
- Be kind and constructive in issues and reviews.

## Before you submit

- [ ] Uses the standard template
- [ ] Back-link footer added
- [ ] Links tested
- [ ] Folder `README.md` updated
- [ ] Commit message follows the style above
