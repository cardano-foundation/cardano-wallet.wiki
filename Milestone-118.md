# M6 — Dijkstra HF readiness

Last reconciled: **2026-09-07T10:40:00Z**. Team: **RUNNING**. [Milestone](https://github.com/cardano-foundation/cardano-wallet/milestone/118).

The wallet must keep working across the Dijkstra hard fork. Today it does not: 39 code paths in the shipped tree raise an error or skip their test when they meet a Dijkstra-era transaction, and the node version that makes Dijkstra reachable cannot yet be released against. The dependency advance to cardano-node 11.1.0 has landed; what remains is the era code itself, four release gates, and one honest caveat — the counter that measures readiness only sees code that admits it is unfinished.

> Stories describe outcomes; tickets are delivery containers. The mapping is many-to-many. Unticketed work, decisions and standing obligations are named explicitly. A landed enabler does not mean the product outcome is delivered.

## Delivery map

**Dependency-stage Gantt — not a calendar forecast.** Each equal-width bar occupies one dependency stage; positions are calculated from the prerequisites below. Synthetic dates are rendering coordinates only. Widths are not effort, duration or completion percentages. Standing obligations are checkpoints. Same-stage rows may be independent, but this chart grants no dispatch authority.

Labels report delivery state; only in-progress rows use active colouring.

```mermaid
%%{init: {"gantt": {"leftPadding": 380, "sectionFontSize": 12, "fontSize": 12}}}%%
gantt
    title M6 — Dijkstra HF readiness - dependency stages
    dateFormat YYYY-MM-DD
    axisFormat Stage %j
    tickInterval 1day
    todayMarker off
    section Surviving the hard fork
    S-01 The wallet keeps working across the Dijkstra hard fork [in-progress] :active, S-01, 2025-01-01, 1d
    S-02 Era-agnostic code stops pretending it needs an era arm [in-progress] :active, S-02, 2025-01-02, 1d
    S-03 The wallet compiles and tests against the node that has Dijkstra [landed] :done, S-03, 2025-01-01, 1d
    S-04 The five shim-module sites die with their own module [standing] :milestone, S-04, 2025-01-02, 0d
    section Deciding when it is safe to release
    S-06 We do not ship a release that cannot talk to its node [blocked] :crit, S-06, 2025-01-02, 1d
    S-07 Users learn the minimum node version before it bites them [planned] :S-07, 2025-01-02, 1d
    S-08 Both storage backends stay proven, not assumed [planned] :S-08, 2025-01-02, 1d
    S-09 A rejected transaction should not look like our fault [decision] :crit, S-09, 2025-01-01, 1d
    section Assurance instruments that can fail
    S-05 A new Dijkstra stub cannot land unnoticed [landed] :done, S-05, 2025-01-01, 1d
    S-10 A green counter is not a delivered outcome [standing] :milestone, S-10, 2025-01-02, 0d
    section Team operations
    S-11 Suppressions added to unblock the advance are removed, not inherited [standing] :milestone, S-11, 2025-01-02, 0d
    S-12 A reviewer's concern is answered with measurement, not argument [landed] :done, S-12, 2025-01-01, 1d
    S-13 A user-facing sync failure is diagnosed before it is blamed [landed] :done, S-13, 2025-01-01, 1d
```

State key: **landed/delivered** = evidence linked; **review/ready** = not landed; **blocked/decision** = unresolved prerequisite; **planned** = not commissioned; **standing** = continuing obligation.

## Surviving the hard fork

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-01 The wallet keeps working across the Dijkstra hard fork](#s-01) | outcome | Ticketed — [#5209](https://github.com/cardano-foundation/cardano-wallet/issues/5209) | in-progress | milestone desk |
| [S-02 Era-agnostic code stops pretending it needs an era arm](#s-02) | product | Ticketed — [#5422](https://github.com/cardano-foundation/cardano-wallet/issues/5422) | in-progress | ticket owner, #5422 lane |
| [S-03 The wallet compiles and tests against the node that has Dijkstra](#s-03) | enabler | Ticketed — [#5399](https://github.com/cardano-foundation/cardano-wallet/pull/5399) | landed | milestone desk |
| [S-04 The five shim-module sites die with their own module](#s-04) | product | Standing obligation — [#5290](https://github.com/cardano-foundation/cardano-wallet/issues/5290) | standing | milestone desk |

### S-01

**As wallet user, I want my wallet to keep syncing, building and submitting transactions when the chain moves to the Dijkstra era, so that a hard fork is a scheduled event, not an outage.**

**Tracking:** Ticketed. The epic. Its nine children are a partition of the 39 sites, not a file list. [#5209](https://github.com/cardano-foundation/cardano-wallet/issues/5209).

**Now — in-progress:** The milestone outcome. Measured today by a census of code that announces it cannot handle Dijkstra: 39 sites across 15 files at master 6b42c36b58 — 33 `error` stubs and 6 skipped tests. Each is a path that would crash or silently not run once Dijkstra activates. The outcome is readiness, not a version number.

**Acceptance:** The census reaches zero AND every removed stub is replaced by a path a test actually reaches for Dijkstra AND no stub is closed by suppression.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Deliver the era work child by child, starting with #5422.

**Evidence:** [epic #5209](https://github.com/cardano-foundation/cardano-wallet/issues/5209), [census gate on master](https://github.com/cardano-foundation/cardano-wallet/blob/master/scripts/ci/dijkstra-stub-gate.sh)

### S-02

**As wallet maintainer, I want code that is already era-polymorphic to simply run on Dijkstra rather than carry a stub, so that the cheapest fix is deletion, and deleting a branch removes a crash site without adding one to maintain.**

**Tracking:** Ticketed. First child cut from the partition's delete bucket. [#5422](https://github.com/cardano-foundation/cardano-wallet/issues/5422).

**Now — in-progress:** `mkLedgerTx` splits on the era and raises for Dijkstra, but its Conway body is written entirely against era-polymorphic ledger lenses. The split is spurious. The same ticket sweeps six further sites for that shape and records why each is or is not deletable — five of them are known NOT to be, because Dijkstra expunges the non-deposit stake registration certificates and a 'generalise the Conway arm' change would compile, pass every green test, and be wrong.

**Acceptance:** The census falls to 38 and the ratchet moves to 38 in the same PR; six sites carry six evidenced verdicts.

**Dependencies:** [S-05: A new Dijkstra stub cannot land unnoticed](#s-05)

**Next:** Lane resumed after a pane death; awaiting its plan and candidate.

**Evidence:** [#5422](https://github.com/cardano-foundation/cardano-wallet/issues/5422)

### S-03

**As wallet maintainer, I want the dependency pin-set advanced to cardano-node 11.1.0, so that Dijkstra-era types exist to write code against at all.**

**Tracking:** Ticketed. Landed as 4a2227a725. [#5399](https://github.com/cardano-foundation/cardano-wallet/pull/5399).

**Now — landed:** The dependency advance landed on 2026-09-01. This is an enabler: it makes the era work possible and delivers no user-visible readiness by itself.

**Acceptance:** Merged with the suite green under the release flags.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None. Its consequences are S-06 and S-07.

**Evidence:** [PR #5399](https://github.com/cardano-foundation/cardano-wallet/pull/5399)

### S-04

**As wallet maintainer, I want the Dijkstra stubs inside the temporary cardano-api shim retired by the milestone that deletes that shim, so that nobody writes era code that is deleted the week after it lands.**

**Tracking:** Standing obligation. Standing obligation on this desk; the delivery ticket belongs to M1. [#5290](https://github.com/cardano-foundation/cardano-wallet/issues/5290).

**Now — standing:** Five of the original 44 sites live in a module another milestone removes entirely. Implementing them here would tie this milestone's completion to another milestone's calendar. They are excluded from this milestone's delivery but NOT from the outcome: the census must still reach zero.

**Acceptance:** Confirm the five died with the shim's deletion; take back any the owner drops.

**Dependencies:** [S-03: The wallet compiles and tests against the node that has Dijkstra](#s-03)

**Next:** Check when the shim removal lands. The unit owed is a check, not a change.

**Evidence:** [#5290](https://github.com/cardano-foundation/cardano-wallet/issues/5290)

## Deciding when it is safe to release

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-06 We do not ship a release that cannot talk to its node](#s-06) | product | Ticketed — [#5416](https://github.com/cardano-foundation/cardano-wallet/issues/5416) | blocked | milestone desk |
| [S-07 Users learn the minimum node version before it bites them](#s-07) | product | Ticketed — [#5408](https://github.com/cardano-foundation/cardano-wallet/issues/5408) | planned | milestone desk |
| [S-08 Both storage backends stay proven, not assumed](#s-08) | product | Ticketed — [#5409](https://github.com/cardano-foundation/cardano-wallet/issues/5409) | planned | milestone desk |
| [S-09 A rejected transaction should not look like our fault](#s-09) | product | Decision — [#5417](https://github.com/cardano-foundation/cardano-wallet/issues/5417) | decision | operator (decision owner) |

### S-06

**As release manager, I want a hold on releasing against cardano-node 11.1.0 until the genesis-config wire break is fixed upstream, so that a released wallet that dies at startup against its own supported node is worse than no release.**

**Tracking:** Ticketed. Release blocker. [#5416](https://github.com/cardano-foundation/cardano-wallet/issues/5416).

**Now — blocked:** Blocked on upstream. A ledger field added in 11.1.0 changed the genesis-config record from 15 to 16 fields; the fix is merged in ouroboros-consensus but NO published node release carries it. Re-measured 2026-09-02 by testing for the fix's own marker file at each published revision, with a control proving the query can find it: still absent.

**Acceptance:** A published cardano-node release contains the fix and both directions sync.

**Dependencies:** [S-03: The wallet compiles and tests against the node that has Dijkstra](#s-03)

**Next:** Re-run the two-query check in the issue body; nothing here advances it.

**Evidence:** [#5416](https://github.com/cardano-foundation/cardano-wallet/issues/5416)

### S-07

**As wallet operator, I want the release notes to state a minimum cardano-node version, not just the one it was tested with, so that running an older node fails silently — the wallet connects, applies zero blocks, and logs nothing.**

**Tracking:** Ticketed. Release blocker. [#5408](https://github.com/cardano-foundation/cardano-wallet/issues/5408).

**Now — planned:** The release template says 'Compatible with cardano-node@X'. A point is not a floor. No minimum is stated anywhere user-facing: the README mentions cardano-node seven times and gives no version requirement. Nothing upstream gates this work.

**Acceptance:** The release template states a minimum and names the silent failure below it.

**Dependencies:** [S-03: The wallet compiles and tests against the node that has Dijkstra](#s-03)

**Next:** Small edit; trigger is the next release being cut.

**Evidence:** [#5408](https://github.com/cardano-foundation/cardano-wallet/issues/5408)

### S-08

**As mainnet operator, I want CI to exercise both LedgerDB backends the node offers, so that the backend we ship is proven and the one we do not stays switchable without an investigation.**

**Tracking:** Ticketed. Release blocker. [#5409](https://github.com/cardano-foundation/cardano-wallet/issues/5409).

**Now — planned:** The previous backend selection survived until an upstream release deleted it, and the first signal was a boot sync timing out with the node dead at config parse. Measured: exactly one config file names a backend, and ZERO CI files name one — no job has an opinion about that value.

**Acceptance:** The boot-sync job runs as a matrix over both supported backends, fail-fast disabled.

**Dependencies:** [S-03: The wallet compiles and tests against the node that has Dijkstra](#s-03)

**Next:** Cut a ticket lane when capacity allows.

**Evidence:** [#5409](https://github.com/cardano-foundation/cardano-wallet/issues/5409)

### S-09

**As API client developer, I want a transaction my client supplied and the node rejected to return a 4xx, not a 500 named CreatedInvalidTransaction, so that I can tell my bad input apart from a server failure without reading wallet source.**

**Tracking:** Decision. Filed as a release blocker; the ruling is the operator's. [#5417](https://github.com/cardano-foundation/cardano-wallet/issues/5417).

**Now — decision:** Pre-existing, surfaced while reviewing the node advance. The rejection is caught and typed correctly, then mapped to HTTP 500 with an error code implying the wallet built the transaction. Changing it alters a documented public API contract, and the same error type is reached by wallet-constructed paths where 500 may still be right. This is a decision, not a measurement — no amount of investigation settles it.

**Acceptance:** A recorded ruling on the status code and error-code compatibility.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Awaiting the operator's ruling. Do not measure toward it.

**Evidence:** [#5417](https://github.com/cardano-foundation/cardano-wallet/issues/5417)

## Assurance: instruments that can fail

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-05 A new Dijkstra stub cannot land unnoticed](#s-05) | enabler | Ticketed — [#5407](https://github.com/cardano-foundation/cardano-wallet/pull/5407) | landed | milestone desk |
| [S-10 A green counter is not a delivered outcome](#s-10) | operation | Standing obligation — [#5209](https://github.com/cardano-foundation/cardano-wallet/issues/5209) | standing | milestone desk |

### S-05

**As reviewer, I want CI to fail when a pull request adds a Dijkstra stub, so that readiness cannot quietly regress while everyone's build is green.**

**Tracking:** Ticketed. Landed 2026-09-04 as 6b42c36b58. [#5407](https://github.com/cardano-foundation/cardano-wallet/pull/5407).

**Now — landed:** A counting gate runs on every PR and self-checks with a positive and a negative control at each invocation. It binds every desk, not only this one. Honest limit: it enforces ONE direction. Adding a stub fails the build; retiring one without lowering the ratchet prints the remedy and passes. The second half is therefore checked by the milestone owner at acceptance, and is never reported as enforced.

**Acceptance:** Merged, wired into CI, and demonstrated red before it was trusted.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None. The asymmetry is a recorded waiver, not an oversight.

**Evidence:** [PR #5407](https://github.com/cardano-foundation/cardano-wallet/pull/5407)

### S-10

**As milestone stakeholder, I want to know what the readiness number does and does not cover, so that nobody declares the hard fork handled because a ratchet went green.**

**Tracking:** Standing obligation. Recorded in the epic body; no separate ticket, and none should be filed to make the table tidy. [#5209](https://github.com/cardano-foundation/cardano-wallet/issues/5209).

**Now — standing:** The census counts code that ANNOUNCES it is unimplemented. An era arm that was written rather than stubbed announces nothing. One such arm is already known, flagged in review: it is unverified and may be wrong when activated, in the required-signers field. A stub fails loudly; that succeeds wrongly. Widening the counter would destroy what makes it mechanical, so the limit is stated where the claim lives instead.

**Acceptance:** Standing. The epic body carries the statement; era arms written rather than stubbed need their own verification.

**Dependencies:** [S-05: A new Dijkstra stub cannot land unnoticed](#s-05)

**Next:** Carry into every child's acceptance.

**Evidence:** [epic #5209](https://github.com/cardano-foundation/cardano-wallet/issues/5209)

## Team operations

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-11 Suppressions added to unblock the advance are removed, not inherited](#s-11) | operation | Standing obligation | standing | milestone desk |
| [S-12 A reviewer's concern is answered with measurement, not argument](#s-12) | operation | Ticketed — [#5413](https://github.com/cardano-foundation/cardano-wallet/pull/5413) | landed | milestone desk |
| [S-13 A user-facing sync failure is diagnosed before it is blamed](#s-13) | operation | Ticketed — [#5421](https://github.com/cardano-foundation/cardano-wallet/issues/5421) | landed | project owner (re-homed) |

### S-11

**As wallet maintainer, I want the deprecation suppressions introduced by the dependency advance retired by whoever owns each file, so that a temporary unblock does not become permanent debt under a new owner.**

**Tracking:** Standing obligation. Unticketed standing obligation on this desk; deliberately not filed, because the delivery belongs to the tickets that own each file.

**Now — standing:** Five suppressions were added to land the node advance. Enumerated by differencing the two revisions rather than reading the PR description: all five are already spoken for by other tickets. The residue for this desk is therefore zero file edits and one verification — a check, not a change. A successor who removes five would collide with four other lanes.

**Acceptance:** Each of the five confirmed retired by its owner; any dropped one taken back here.

**Dependencies:** [S-03: The wallet compiles and tests against the node that has Dijkstra](#s-03)

**Next:** Fires when the dependent front merges.

**Evidence:** [PR #5399](https://github.com/cardano-foundation/cardano-wallet/pull/5399)

### S-12

**As reviewer, I want a claim about changed transaction-balancing behaviour settled by running it both ways, so that review time is spent on real risk instead of plausible reasoning.**

**Tracking:** Ticketed. Work done under this milestone at operator instruction; the PR itself belongs to M1. Disposition: complete, archived, nothing owed. [#5413](https://github.com/cardano-foundation/cardano-wallet/pull/5413).

**Now — landed:** A review raised a coverage gap and a mechanism for it. An evidence lane measured both. The coverage gap was upheld and is stronger than stated; the mechanism was refuted for every shape measured, and reported as a refutation rather than softened into a change. The lane also named the limit of its own measurement — a single-script subject cannot exhibit multi-script effects — and priced closing it.

**Acceptance:** Evidence delivered and consumed; the disposition of the PR belonged to another desk.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None. Lane accepted and archived.

**Evidence:** [PR #5413](https://github.com/cardano-foundation/cardano-wallet/pull/5413)

### S-13

**As wallet user, I want the cause of wallets that stop syncing while the API still answers 200 OK, so that the fix lands on the real defect instead of on the most recent change.**

**Tracking:** Ticketed. Investigated here, re-homed to the project owner once node-advance causation was refuted. Disposition: escalated. [#5421](https://github.com/cardano-foundation/cardano-wallet/issues/5421).

**Now — landed:** Investigated under this milestone because the node advance was the suspected cause. It was not: the condition reproduces on the pre-advance wallet against the older node, so the defect is pre-existing. The investigation also found a second, production-reachable path to the same permanent failure that needed no construction at all. Both findings were handed to the project owner; ownership returned with the refutation.

**Acceptance:** Cause established with a control that could have refuted it; findings routed.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None here. Not carried, not scoped, not mentioned in this milestone's tickets.

**Evidence:** [#5421](https://github.com/cardano-foundation/cardano-wallet/issues/5421)

## Maintenance

This page and its Gantt are generated from the adjacent story register. The milestone owner must reconcile it on material state changes and before handoff. Updating the timestamp alone is not reconciliation. A normal debrief reads this page; an authorised state sweep updates and publishes it. If publication is blocked, the desk must name the stale publication and pending changes.

Register schema: `milestone-stories/v1`. Parsed-register SHA-256: `fd483b145dfd5f1f191042eb1717401712d0b93a9d64571e5f53dff056318632`.

<!-- Generated by debrief/scripts/render-milestone.mjs; edit the JSON register, then regenerate. -->
