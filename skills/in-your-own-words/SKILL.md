---
name: in-your-own-words
description: "Restate in your own words what you think the user's goals are and what problem they're trying to solve. Use for /in-your-own-words. Not for simplifying the assistant's own last message (ak-bro) or a full requirements interview (ak-advise)."
metadata:
  version: "1.1.0"
  source: "https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md"
---

# In Your Own Words

Restate in your own words what you think the user's goals are and what problem
they're trying to solve. The reader is the user: they check your understanding
before any work starts, so a restatement they can confirm or correct quickly is
better than a complete one.

## When to use

- The user types `/in-your-own-words`, usually mid-conversation, to check
  that you understood the task before you go further.
- Not for: rewriting your own last answer in plainer words (`ak-bro`), or
  locking requirements through a question-by-question interview (`ak-advise`).

## How to work

- Base the restatement on the whole conversation and any context you have
  already read, not only the latest message. Do not start new research.
- Separate the **goal** (the outcome the user wants) from the **problem**
  (what stands in the way, or why the current state is not enough). Name the
  deeper goal when the literal request serves one, and say it is your inference.
- Use your own wording rather than echoing the user's phrasing; an echo does
  not show understanding.
- Mark the assumptions you are least sure of, so the user knows what to correct.
- This is a checkpoint: do not edit files, run commands or continue the task in
  the same reply. End by inviting a correction.
- Write the whole restatement in Vietnamese, even when the conversation is in
  English. Keep code identifiers, file paths, commands and product names as they
  are, and do not comment on the language choice.

## Done when

- The reply states the goal and the problem in a few sentences, with uncertain
  assumptions marked, and no work has been done in that turn.
