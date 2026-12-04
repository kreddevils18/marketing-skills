# in-your-own-words

Makes the agent restate your goal and the problem you are solving before it does any work, so you can correct a misunderstanding early. The restatement is written in Vietnamese; edit that rule in `SKILL.md` if you want another language.

## Install

```sh
npx skills add https://github.com/kreddevils18/skills --skill in-your-own-words
```

Or paste this prompt into any agent. It loads the skill for the task without installing it:

```text
Run `npx skills use "https://github.com/kreddevils18/skills" --skill "in-your-own-words"` and follow the generated skill instructions now. Read its complete output, redirecting it to a temporary file first if necessary. Resolve relative paths from the supporting-files directory it provides.
```

Manual install for Claude Code:

```sh
git clone https://github.com/kreddevils18/skills
cp -R skills/skills/in-your-own-words ~/.claude/skills/
```

## Use

The skill loads when you ask for it. You can also call it by name: `/in-your-own-words` in Claude Code, `$in-your-own-words` in Codex.

| You say | What the agent does |
| --- | --- |
| "/in-your-own-words" | States the goal and the problem in a few sentences, marks the assumptions it is least sure of and asks you to correct them |

## What it covers

- Separating the goal from the problem, using the whole conversation.
- A checkpoint only: no edits, commands or follow-on work in the same reply.

Not covered: simplifying the assistant's last message, or a question-by-question requirements interview.

## Attribution

Modified from [`in-your-own-words`](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md) in the `pstack` plugin of cursor/plugins. This version adds when to use it, how to work, done criteria and Vietnamese output. The original is MIT licensed, Copyright (c) 2026 Lauren Tan; its notice is in [`LICENSE`](LICENSE).

## Security audit

Passed 7 of 7 checks on 2026-12-04 (`ak:skill-creator` audit): no scripts, no secrets, no network calls, no required dependencies. See [`audits/in-your-own-words.json`](../../audits/in-your-own-words.json).
