# Evidence, ledger and cleanup plan

Read this before recording the first mark. It defines what counts as evidence,
the two output formats, and how to validate a batch once cleanup is authorized.

## What to read before marking

A mark made from the test file alone is a guess. For each candidate, read:

- the whole test, including parameter tables, shared setup and fixtures;
- the production owner it covers, that owner's entry point, callers and
  callees;
- sibling tests and any stronger suite that overlaps the same contract;
- how CI selects and runs the test, since a test CI never runs is a different
  finding from a low-value one;
- the history of the test: the commit or issue that introduced it usually
  states the bug it was written for;
- dependency source or types, when the claim depends on how a dependency
  behaves;
- root and directory-scoped contributor instructions that set test ownership
  rules.

Discovery may be split across independent production owners and run in
parallel. Keep it read-only.

## Baseline

Before judging, record the pass or fail state of every in-scope test file at a
pinned commit, using the repository's own test command. Keep failures in a
separate list. A test that already fails is evidence about the product first
and about the test second.

When the suite cannot be run, say so in the report and mark the baseline as
unavailable; do not infer it.

## Ledger format

One row per test declaration. A parameterized test is one row unless its rows
need different marks.

```markdown
| Test | Mark | Contract or detectable failure | Evidence | Action |
|---|---|---|---|---|
| `path/to/file.test.ts:42` "rejects expired tokens" | F | Expired token is refused | Input is empty, so the presence guard rejects first; no other expiry proof in `auth/` | Use a well-formed expired token |
| `path/to/price.test.ts:88` "calls formatPrice once" | D | None; call shape only | `api/checkout.http.test.ts:120` asserts the rendered price | Delete |
```

The evidence cell answers, as far as each applies:

- the failure the test can actually detect;
- the non-test callers of the production or support seam it covers;
- the stronger remaining proof, with its location, or why none is needed;
- why the test exists and what its removal unlocks;
- the risk of acting on the mark.

Leave a row marked `R` with the note "unverified" when the evidence is
incomplete, and list it under open questions.

## Cleanup plan format

Group marks into batches along production owner boundaries, not file name
prefixes, so that each batch can be reviewed and reverted on its own.

```markdown
## Batch: <production owner>

- Keeper per contract: <contract> -> <suite that keeps proving it>
- Delete: <tests or files>, remaining proof: <location>
- Consolidate: <assertion> -> <absorbing suite>, moved first
- Fix: <test> -> <repair>
- Seams unlocked: <test-only exports, flags, injection parameters, wrappers>
- Support files orphaned: <fixtures, helpers, mocks>
- Risk: <what could lose its only proof>
- Validation: <exact command for owner and sibling tests>
```

Close the plan with:

- baseline failures and the suspected product owner of each;
- open questions and rows left unverified;
- counts per mark and the estimated line change, production counted separately
  from test and support code;
- an order for the batches, with shared harness and support-file changes
  serialized through one batch.

When the repository has its own plan convention or an installed planning
workflow, write the plan in that format and keep these fields.

## Applying an authorized batch

Apply only what the user approved, one batch at a time.

1. Move consolidated assertions into their keeper and confirm the keeper
   passes before deleting the source test.
2. Delete the tests, then the seams and support files they were the last user
   of. Prefer a net reduction in production lines.
3. Run the owner and sibling tests named in the batch. When a removed test was
   a source grep or a plan assertion, exercise the real executable or dry-run
   it stood in for.
4. Run the repository's formatter and its dead-code, unused-file or
   unused-export checks when it has them. Removed tests orphan helpers and
   exports that ordinary test runs do not notice.
5. Compare the diff's per-file line counts with the plan, and report any
   difference.

Before starting another batch after the main branch has moved, refresh and
re-read the affected candidates; evidence goes stale.

## Report

Lead with the outcome, then give:

- what made the unfit tests unfit, by pattern;
- the contracts retained and the candidates that turned out to be false
  positives;
- seams and support files removed or planned for removal;
- proof run and its cost, and anything that could not be verified;
- production versus test and support line change;
- follow-ups, including product defects found along the way.
