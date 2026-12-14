# Contributing to website-security-audit

Thanks for helping make this skill better.

## Ways to help

- **Report a problem:** open an issue with the prompt you used, what you expected and what you got. Remove any private details first.
- **Suggest an improvement:** open an issue describing the use case.
- **Send a pull request:** small, focused changes are easiest to review.

## Rules for skill changes

1. Keep the `SKILL.md` frontmatter valid: `name` must match the folder name, and `description` stays on one line in double quotes.
2. Never add personal data, client names, prices, API keys or passwords to any file.
3. Keep the approval gate: a skill may draft and check, but must never send, post, pay, apply or sign without the user's written approval.
4. Facts come from the user's own files or messages. Skills must never invent numbers, reviews or experience.
5. Add a line to `CHANGELOG.md` under a new version heading.

## Testing a change

Copy the changed skill folder into `~/.claude/skills/`, start a new Claude Code session, and run the example prompts from the README. Paste the result (with private details removed) in your pull request.

By contributing you agree that your work is released under the MIT License.
