# Skills

A collection of standalone Agent Skills for software development. Each skill lives in its own directory under [skills/](skills/).

## fast-qa-confirm

Use [fast-qa-confirm](skills/fast-qa-confirm/SKILL.md) to work through requirements, design tradeoffs, or code review comments one item at a time. The agent checks the evidence, recommends a course of action, and gives you room to ask follow-up questions, skip an item, or revisit a decision.

### Getting started

Copy the [fast-qa-confirm directory](skills/fast-qa-confirm) into your client's skills directory, or use the contents of `SKILL.md` directly as a prompt. The skill requires no additional skills or command-line tools.

Try this prompt with a review report and its codebase.

> Check each finding against the current code. Keep the original IDs and discuss one item at a time. Wait for my confirmation before moving on. At the end, turn the decisions we agreed on into an FAQ.

Asking "What about older versions?" keeps the discussion on the current item. Saying "Go with your recommendation and move on" confirms the recommendation and brings up the next item. Confirming a decision alone does not authorize code changes.

The [evaluation cases](skills/fast-qa-confirm/evals) cover when to activate the skill, how to handle follow-up questions, when to confirm or defer a decision, and how to prepare an FAQ.

## License

[MIT](LICENSE)
