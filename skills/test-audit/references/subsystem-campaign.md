# Subsystem campaign

Use this when the scope is one subsystem's whole test surface, such as a
plugin, a package or one core area, pruned in a single change. The value bar,
retention bar, evidence rules and formats from `SKILL.md` and the other
references apply to every lane. This file adds the order of work.

The steps are ordered because each consumes the previous one's output. Finish a
step's completion criterion before starting the next. Steps 1 to 4 are
read-only; steps 5 onward need the user's authorization to edit.

## 1. Baseline

Record the subsystem's test and support line counts and every test file's pass
or fail state at a pinned commit. Keep baseline failures in their own list. In
the campaign this workflow was drawn from, all three baseline failures were
real delivery bugs, not stale tests.

Done when every in-scope test file has a recorded baseline result.

## 2. Lanes and inventory

Split the surface into lanes along production owner boundaries, not file
prefixes. Typical lanes for a messaging integration were accounts, commands,
dispatch, inbound, outbound, persistence, transport, shared helpers, the test
harness, and end-to-end scenarios. Include the subsystem's cases that live in
shared core suites and its end-to-end or live-proof harness tests.

Done when every test file and scenario the subsystem owns belongs to exactly
one lane.

## 3. Read-only ledger per lane

Audit each lane independently; when delegation is available, give each lane to
its own read-only agent, otherwise work through the lanes one at a time. Read
every assigned test in full, including parameter tables, plus the production
owners, their entry points, callers, history and CI routing. Record each
declaration in the ledger format from
`references/evidence-ledger-and-cleanup-plan.md`.

A retained test that only moves to a better-named file stays `R` with the move
noted.

Done when every declaration in the lane has a mark and an evidence line.

## 4. Layer plan per lane

Make a second read-only pass that starts from the ledger and looks for the
redundant layer rather than the redundant test. In the source campaign, several
dispatch suites replayed one shared compositor through a mocked preview, around
stronger suites that used a real stream and HTTP fixtures. Name the keeper
suite for each contract, preferring the real transport boundary with a fake
network over a mocked collaborator. Correct any ledger errors this pass finds.

Done when each lane plan names its retired files, its keeper per contract, the
assertions to carry into keepers, and the test-only production seams unlocked.

## 5. Cutover

Edit lane by lane. Serialize changes to shared harnesses and support files
through one owner. With each lane, remove the seams it unlocks: injection
parameters, getters, reset exports and indirection layers. Register moved
suites wherever the repository routes or inventories tests, and update any
size or line-count baselines it enforces. Record durable test-ownership rules,
drawn from mistakes this campaign actually found, in the subsystem's
contributor instructions.

Done when every lane plan is applied and each lane's keepers pass.

## 6. Preservation review

Before claiming completion, compare deleted coverage against the keepers, with
an independent reviewer per boundary group when delegation is available. Look
for contracts that lost their only proof, and for new assertions that cannot
fail, such as a rejection row the production code never reaches. The source
campaign's review found nine real gaps and one unreachable assertion, after the
authors believed the work was complete.

For each restored contract, make one deliberate mutation of the production
owner and confirm the keeper fails. Then restore the source exactly.

Done when every reported gap is restored or rejected with source evidence, and
every restored contract has a caught mutation.

## 7. Product defects

A baseline failure that survives into a keeper is a bug report. Fix it at its
owner as a separate commit and prove it through the real user flow, with a
control run that reverts the fix and shows the old behavior. Record unrelated
product discrepancies as follow-ups instead of fixing them inside the campaign.

Done when each repaired defect has a failing control and a passing candidate on
the same harness.

## 8. Reconcile and hand off

A campaign outlives many commits on the main branch. Merge the main branch
rather than rebasing a long campaign. When the main branch modified a file the
campaign deleted, keep the deletion, port the new contract into the keeper, and
confirm every regression test added upstream still has a home. Rerun locally
only the tests touched by the merge or failing in CI.

Expect review tooling to truncate the file list on a diff this large; point
reviewers at the ledger and lane plans.

Hand off with the report from
`references/evidence-ledger-and-cleanup-plan.md`, plus:

- baseline and final test and support line counts, with production counted
  separately;
- lanes, retired layers and keepers;
- preservation gaps found and the mutation that proved each restoration;
- product defects with control and candidate proof.
