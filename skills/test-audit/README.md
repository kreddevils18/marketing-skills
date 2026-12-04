# test-audit

Audits a test suite you already have: every test gets a verdict (retain, fix, consolidate or delete) with evidence you can check, followed by a cleanup plan grouped by the production code each batch touches.

## Install

```sh
npx skills add https://github.com/kreddevils18/skills --skill test-audit
```

Or paste this prompt into any agent. It loads the skill for the task without installing it:

```text
Run `npx skills use "https://github.com/kreddevils18/skills" --skill "test-audit"` and follow the generated skill instructions now. Read its complete output, redirecting it to a temporary file first if necessary. Resolve relative paths from the supporting-files directory it provides.
```

Manual install for Claude Code:

```sh
git clone https://github.com/kreddevils18/skills
cp -R skills/skills/test-audit ~/.claude/skills/
```

## Use

The skill loads when you ask to audit tests, find low-value, duplicate or implementation-coupled tests, or plan test pruning. You can also call it by name: `/test-audit` in Claude Code, `$test-audit` in Codex.

| You say | What the agent does |
| --- | --- |
| "Audit the tests in this package" | Records a baseline, reads each test and the code it covers, writes a ledger and a cleanup plan without editing anything |
| "Which of these tests are worth keeping?" | Marks each test and names the contract it protects or the proof that remains without it |
| "Apply the cleanup plan" | Edits batch by batch and runs the owner and sibling tests |

## What it covers

- The bar a test has to meet, the patterns that make a test unfit and the contracts that stay even when they look disposable.
- Ledger and cleanup plan formats.
- An ordered workflow for pruning a whole subsystem's tests, with a preservation review.

Not covered: running suites for their own sake, measuring coverage, writing a new test suite, debugging a failing test.

## Attribution

Adapted from the `test-audit` skill in [openclaw/openclaw](https://github.com/openclaw/openclaw) and generalized to any language and test runner. The original is MIT licensed, Copyright (c) 2026 OpenClaw Foundation; its notice is in [`LICENSE`](LICENSE).

## Security audit

Passed 7 of 7 checks on 2026-12-04 (`ak:skill-creator` audit): no scripts, no secrets, no network calls, no required dependencies. It asks the agent to run your project's existing tests. See [`audits/test-audit.json`](../../audits/test-audit.json).
