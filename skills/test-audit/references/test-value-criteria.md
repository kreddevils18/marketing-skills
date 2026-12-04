# Test value criteria

Use this file to classify a candidate that the value bar in `SKILL.md` does not
settle. The unfit patterns say what to suspect; the retention bar says what
survives the suspicion. A match on an unfit pattern is a reason to gather
evidence, not a verdict.

## Unfit patterns

Mark a match `D`, `C` or `F` unless the retention bar identifies an independent
contract.

| Pattern | What it looks like | Why it proves nothing |
|---|---|---|
| Assertion-free probe | Calls the code and asserts nothing, or only that it did not throw, where throwing is not the contract | No regression can fail it |
| Self-comparison or identity copy | `expect(x).toEqual(x)`, or the expected value is built by the same function under test | The subject agrees with itself by construction |
| Subject-generated expectation | A snapshot or fixture regenerated from current output and accepted without review | It records behavior instead of specifying it |
| Copied inventory | A hand-copied list of exports, routes, manifest keys or enum members compared to the real one | Fails on every legitimate addition, never on a wrong one |
| Source grep | Asserts that a source file contains or imports an exact string | Breaks on identifier-only refactors, passes when behavior breaks |
| Call-shape assertion | Asserts a private helper was called, how many times, or with which internal arguments | Couples to implementation; a boundary test already observes the result |
| Duplicate contract | Replays a shared helper's behavior in every caller's suite | One owner already proves it; the copies add maintenance, not safety |
| Test-only seam | An export, global, wrapper, flag or injection parameter with no production caller | The test exercises a path users never reach |
| Mock supplies the answer | The mock returns the value the test then asserts, or makes two different APIs look alike | The assertion checks the mock |
| Fabricated fixture | The fixture provides receipts, admission, ordering or acknowledgements the real owner should produce | The owner's actual behavior is never exercised |
| Persistence against a silent path | Asserts stored state through a store path the code never writes to | Passes regardless of whether persistence works |
| Capability flag instead of delivery | Asserts a feature flag or capability bit rather than the promised effect | The flag can be true while the feature is broken |
| Mis-aimed negative control | The rejection comes from an unrelated guard, or the rejected input is unreachable in production | The intended guard can be removed without failing the test |
| Name and body disagree | The name promises behavior the inputs and assertions never exercise | Readers trust coverage that does not exist |

Choosing the mark for a match:

- `D` when no contract exists, or a stronger test already proves it.
- `C` when the contract is real and unique but belongs in another suite: a
  sibling table case, a stronger boundary suite, or the shared owner's suite.
- `F` when the contract is real and the test is its right home, but the
  assertion is vacuous. A typical case is a negative check that passes when
  only one of several items is missing.

## Retention bar

Keep a test that is the independent guard of any of these, even when it matches
an unfit pattern on the surface:

- Public API, SDK and wire-protocol shapes that outside callers depend on.
- Configuration keys, defaults and migration behavior.
- Storage formats and persistence contracts.
- Security and permission boundaries.
- Platform-specific behavior.
- Exact bytes that leave the system: prompts, generated code for another
  language, package contents, release artifacts.
- Architecture rules the repository enforces deliberately, such as a layering
  or dependency-direction check.
- Observable ordering, and any regression test for a bug that credibly recurs.

Source inspection is a valid guard when it is the cheapest independent check of
a user-facing key, byte sequence or path, and it survives an identifier-only
refactor. A test that reads a config schema file to confirm a documented key
still exists can pass this bar; a test that greps for a function name cannot.

Static or slow is not a deletion reason. A baseline failure is not a deletion
reason either: reproduce it and treat the production owner as the suspect.

## Where one contract should live

Give each contract one primary owner at the strongest boundary that can observe
it. Prefer the real transport boundary with a fake network or fake clock over a
mocked collaborator. Another layer may also test the contract only when it
carries a distinct risk, such as a different transport or a lifecycle the
primary owner never enters. A bug gets one regression test at its owner, not a
replay at every layer the bug crossed.

A behavior-preserving refactor should not break a fit test. When a refactor
does break tests without changing behavior, those tests are audit candidates.

## Worked examples

These are illustrative; the marks depend on the evidence in the real
repository.

- A suite asserts `formatPrice` was called once with `(1999, "USD")` while an
  HTTP-level test already asserts the response body contains `$19.99`. Mark the
  call-shape test `D` and name the HTTP test as remaining proof.
- A test named "rejects expired tokens" passes an empty token, which the
  presence check rejects before expiry is evaluated. The expiry contract is
  real and has no other proof. Mark it `F`: supply a well-formed expired token
  so the expiry guard is the one that rejects.
- Four provider suites each re-test the shared retry helper's backoff schedule.
  The helper has its own suite. Mark the four `C` into the helper suite only
  for cases it lacks, and `D` for the rest.
- A test imports `__resetCacheForTests` from production code. No production
  module calls it. Mark the test by its contract, and list the export as a seam
  to remove in the same batch.
- A slow migration test replays three historical schema versions. It is the
  only proof that old data still loads. Mark it `R` despite its cost.
