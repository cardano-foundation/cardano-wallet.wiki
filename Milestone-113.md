# M1 — Drop cardano-api

Last reconciled: **2026-09-08T09:45:00Z**. Team: **RUNNING**. [Milestone](https://github.com/cardano-foundation/cardano-wallet/milestone/113).

No production library under lib/ may depend on cardano-api, verified in the dependency closure, with transaction bytes and database compatibility preserved. The CI ratchet that makes this measurable landed on 2026-09-07: three counters over the cardano-api surface, each of which may fall and may not rise. Measured at that point: 12 lib/* packages reach cardano-api through their library, 13 through any stanza, and 9 files still suppress its deprecation warnings. The suppression count has moved (12 to 9); the closure count has not moved at all since the milestone opened.

> Stories describe outcomes; tickets are delivery containers. The mapping is many-to-many. Unticketed work, decisions and standing obligations are named explicitly. A landed enabler does not mean the product outcome is delivered.

## Delivery map

**Dependency-stage Gantt — not a calendar forecast.** Each equal-width bar occupies one dependency stage; positions are calculated from the prerequisites below. Synthetic dates are rendering coordinates only. Widths are not effort, duration or completion percentages. Standing obligations are checkpoints. Same-stage rows may be independent, but this chart grants no dispatch authority.

Labels report delivery state; only in-progress rows use active colouring.

```mermaid
%%{init: {"gantt": {"leftPadding": 380, "sectionFontSize": 12, "fontSize": 12}}}%%
gantt
    title M1 — Drop cardano-api - dependency stages
    dateFormat YYYY-MM-DD
    axisFormat Stage %j
    tickInterval 1day
    todayMarker off
    section Removing the dependency
    S-01 The wallet builds without cardano-api [in-progress] :active, S-01, 2025-01-06, 1d
    S-08 The integration suite no longer silences cardano-api deprecations [in-progress] :active, S-08, 2025-01-01, 1d
    S-09 Cardano.Api imports name what they use [planned] :S-09, 2025-01-02, 1d
    S-10 The shim and the package dependency are deleted [blocked] :crit, S-10, 2025-01-05, 1d
    section Building transactions without cardano-api
    S-02 Transaction bodies are read from the ledger [landed] :done, S-02, 2025-01-01, 1d
    S-03 The Shelley transaction spec modules no longer suppress deprecations [landed] :done, S-03, 2025-01-02, 1d
    S-04 Script witnesses are built by the ledger builder, provably [blocked] :crit, S-04, 2025-01-02, 1d
    S-05 Shelley transactions are signed without cardano-api [planned] :S-05, 2025-01-03, 1d
    S-06 The remaining transaction-layer work is off cardano-api [planned] :S-06, 2025-01-04, 1d
    section Delivery assurance
    S-07 The dependency count cannot rise without the build going red [landed] :done, S-07, 2025-01-01, 1d
    S-11 Shipped deprecation work is independently audited [standing] :milestone, S-11, 2025-01-03, 0d
    S-12 The cardano-api pin can leave the build plan [standing] :milestone, S-12, 2025-01-02, 0d
    section Team operations
    S-13 The macOS build gate reports on the change under test [blocked] :crit, S-13, 2025-01-01, 1d
```

State key: **landed/delivered** = evidence linked; **review/ready** = not landed; **blocked/decision** = unresolved prerequisite; **planned** = not commissioned; **standing** = continuing obligation.

## Removing the dependency

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-01 The wallet builds without cardano-api](#s-01) | outcome | Ticketed — [#5237 Remove cardano-api dependency](https://github.com/cardano-foundation/cardano-wallet/issues/5237) | in-progress | milestone desk |
| [S-08 The integration suite no longer silences cardano-api deprecations](#s-08) | product | Ticketed — [#5412](https://github.com/cardano-foundation/cardano-wallet/issues/5412) | in-progress | ticket lane %310 |
| [S-09 Cardano.Api imports name what they use](#s-09) | enabler | Ticketed — [#5414](https://github.com/cardano-foundation/cardano-wallet/issues/5414) | planned | unassigned |
| [S-10 The shim and the package dependency are deleted](#s-10) | product | Ticketed — [#5290](https://github.com/cardano-foundation/cardano-wallet/issues/5290) | blocked | unassigned |

### S-01

**As wallet maintainer, I want no production library under lib/ to depend on cardano-api, so that the wallet stops inheriting an upstream library's release cadence, deprecations and breaking changes.**

**Tracking:** Ticketed. The parent epic. Delivery is spread across the stories below; closing #5237 alone would not deliver this outcome. [#5237 Remove cardano-api dependency](https://github.com/cardano-foundation/cardano-wallet/issues/5237).

**Now — in-progress:** The milestone outcome. Measured as a transitive dependency closure over lib/*, not as a direct build-depends count: at 6b42c36b58 twelve packages reach cardano-api through their library component, four of them only transitively. A direct-edge count would read nine and would reach zero while the closure is still non-empty.

**Acceptance:** The library-only transitive closure over lib/* is empty, transaction bytes are unchanged for the affected paths, and database compatibility is preserved.

**Dependencies:** [S-02: Transaction bodies are read from the ledger](#s-02); [S-04: Script witnesses are built by the ledger builder, provably](#s-04); [S-05: Shelley transactions are signed without cardano-api](#s-05); [S-06: The remaining transaction-layer work is off cardano-api](#s-06); [S-09: Cardano.Api imports name what they use](#s-09); [S-10: The shim and the package dependency are deleted](#s-10)

**Next:** Land the closure ratchet so the number cannot silently rise, then work the remaining transaction-building stories down.

**Evidence:** No completion evidence claimed.

### S-08

**As wallet developer, I want the integration scenario module to compile without a blanket deprecation suppression, so that remaining cardano-api use in the integration suite becomes visible instead of hidden.**

**Tracking:** Ticketed. Independent of the ratchet by construction: that work is additive only and forbids any file under lib/integration/. [#5412](https://github.com/cardano-foundation/cardano-wallet/issues/5412).

**Now — in-progress:** The lane is measuring what GHC actually reports once the pragma is removed, under a sanctioned build path. The deprecated surface is dominated by record fields and accessors that no grep can see through a bare import.

**Acceptance:** The suppression is removed and the module compiles clean, or the lane escalates with evidence that no ledger-native path exists for the construct that needs it.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Complete the diagnostics measurement and report which of the two outcomes holds.

**Evidence:** No completion evidence claimed.

### S-09

**As wallet developer, I want wildcard qualified Cardano.Api imports replaced by explicit import lists, so that the remaining dependency becomes countable per symbol, so progress is measurable instead of estimated.**

**Tracking:** Ticketed. Open and previously untracked in the desk's own state view; recovered by reconciling the milestone inventory on 2026-09-07. [#5414](https://github.com/cardano-foundation/cardano-wallet/issues/5414).

**Now — planned:** A wildcard import hides how much of cardano-api a module actually uses. Explicit lists turn an opaque dependency into an enumerable one, which is what makes the closure work reducible to slices.

**Acceptance:** No wildcard qualified Cardano.Api import remains; each import lists the symbols it uses.

**Dependencies:** [S-07: The dependency count cannot rise without the build going red](#s-07)

**Next:** Dispatch after the ratchet lands, so the mechanical churn cannot mask a real rise.

**Evidence:** No completion evidence claimed.

### S-10

**As wallet maintainer, I want the compatibility shim, its imports and the cabal dependency removed, so that the outcome becomes observable in the build files rather than argued from counts.**

**Tracking:** Ticketed. Also owns retiring the last generator-side suppression. [#5290](https://github.com/cardano-foundation/cardano-wallet/issues/5290).

**Now — blocked:** The final sweep. Blocked on a ruling about the shared conversion module: another milestone implements stubs there that four live production call paths depend on, so deleting it early would ship a wallet that throws.

**Acceptance:** No lib/* package declares cardano-api and the shim module is gone.

**Dependencies:** [S-06: The remaining transaction-layer work is off cardano-api](#s-06); [S-08: The integration suite no longer silences cardano-api deprecations](#s-08); [S-09: Cardano.Api imports name what they use](#s-09)

**Next:** Needs a project-level ruling naming the other milestone's state at the moment of deletion.

**Evidence:** No completion evidence claimed.

## Building transactions without cardano-api

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-02 Transaction bodies are read from the ledger](#s-02) | product | Ticketed — [#5411](https://github.com/cardano-foundation/cardano-wallet/issues/5411), [PR #5413](https://github.com/cardano-foundation/cardano-wallet/pull/5413) | landed | milestone desk |
| [S-03 The Shelley transaction spec modules no longer suppress deprecations](#s-03) | product | Ticketed — [#5419](https://github.com/cardano-foundation/cardano-wallet/issues/5419), [PR #5420](https://github.com/cardano-foundation/cardano-wallet/pull/5420) | landed | milestone desk |
| [S-04 Script witnesses are built by the ledger builder, provably](#s-04) | product | Ticketed — [#5288](https://github.com/cardano-foundation/cardano-wallet/issues/5288) | blocked | milestone desk |
| [S-05 Shelley transactions are signed without cardano-api](#s-05) | product | Ticketed — [#5289](https://github.com/cardano-foundation/cardano-wallet/issues/5289) | planned | unassigned |
| [S-06 The remaining transaction-layer work is off cardano-api](#s-06) | product | Ticketed — [#5243](https://github.com/cardano-foundation/cardano-wallet/issues/5243) | planned | unassigned |

### S-02

**As wallet developer, I want coin selection to read transaction fields straight from the ledger transaction, so that building a transaction no longer round-trips through cardano-api just to read four fields back out.**

**Tracking:** Ticketed. Issue closed; PR merged 2026-09-03. [#5411](https://github.com/cardano-foundation/cardano-wallet/issues/5411), [PR #5413](https://github.com/cardano-foundation/cardano-wallet/pull/5413).

**Now — landed:** mkUnsignedTx now returns a ledger transaction instead of a cardano-api body, and both consumers read it directly. The round-trip that converted to cardano-api and immediately converted back is gone.

**Acceptance:** Deprecated accessors retired at the migrated sites, no Cardano.Api.Experimental import added, transaction bytes preserved.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None; landed. Its parity oracle is tracked separately as S-04.

**Evidence:** [merge commit 1fdc2d8b41](https://github.com/cardano-foundation/cardano-wallet/commit/1fdc2d8b417d5d5a4787d459bb21edc8ba81cc05)

### S-03

**As wallet developer, I want the spec modules to compile without silencing cardano-api deprecation warnings, so that warnings that would flag remaining cardano-api use are visible again in those modules.**

**Tracking:** Ticketed. Issue closed; PR merged 2026-09-04. [#5419](https://github.com/cardano-foundation/cardano-wallet/issues/5419), [PR #5420](https://github.com/cardano-foundation/cardano-wallet/pull/5420).

**Now — landed:** Retired the deprecation suppressions in the Shelley transaction spec modules and replaced an unchecked key-role cast with a derivation whose return type fixes the role.

**Acceptance:** Suppressions removed, builds green under a sanctioned path, no behavioural change.

**Dependencies:** [S-02: Transaction bodies are read from the ledger](#s-02)

**Next:** An independent audit of the shipped commits is still owed; tracked as S-11.

**Evidence:** [merge commit 803e376bae](https://github.com/cardano-foundation/cardano-wallet/commit/803e376baec1cdde289b91ec3b5132a6ae833676)

### S-04

**As wallet user with a script-locked address, I want script-witnessed transactions built by the ledger path to match what the cardano-api path produced, so that the cardano-api builder can be removed without silently changing the bytes of script transactions.**

**Tracking:** Ticketed. Legitimately open: its implementation commit 088de979f0 is on master, but criterion 3 is unmet. Closing that gap closes the issue. [#5288](https://github.com/cardano-foundation/cardano-wallet/issues/5288).

**Now — blocked:** Blocked on its own third acceptance criterion. The parity suite was meant to compare ledger-builder output against the cardano-api builder, but the legacy arm now returns mkUnsignedTx's result directly, and since S-02 that is already a ledger transaction. The comparison no longer crosses the boundary it was written to test and stays green either way.

**Acceptance:** New unit or golden tests compare ledger-builder output against the cardano-api builder for representative script-witness cases, and can fail when the two diverge.

**Dependencies:** [S-02: Transaction bodies are read from the ledger](#s-02)

**Next:** Restore the legacy arm so the oracle spans the boundary again. Fires when the closure ratchet lands.

**Evidence:** No completion evidence claimed.

### S-05

**As wallet user, I want transaction signing to use ledger types end to end, so that one of the last production call paths into cardano-api disappears.**

**Tracking:** Ticketed. The stated dependency on #5285 is historical; that issue is closed. [#5289](https://github.com/cardano-foundation/cardano-wallet/issues/5289).

**Now — planned:** Not yet dispatched. The signing path still constructs witnesses through cardano-api.

**Acceptance:** Signing produces identical bytes with no cardano-api import on the path.

**Dependencies:** [S-04: Script witnesses are built by the ledger builder, provably](#s-04)

**Next:** Queue behind the script-witness work, which shares the witness-construction surface.

**Evidence:** No completion evidence claimed.

### S-06

**As wallet developer, I want the rest of the transaction layer migrated off cardano-api types, so that the final shim can be deleted rather than merely shrunk.**

**Tracking:** Ticketed. Parent of the script-witness and signing stories. [#5243](https://github.com/cardano-foundation/cardano-wallet/issues/5243).

**Now — planned:** The container for transaction-layer sites not covered by the specific stories above. Not yet scoped into slices.

**Acceptance:** No cardano-api type appears in the transaction layer outside the shim.

**Dependencies:** [S-04: Script witnesses are built by the ledger builder, provably](#s-04); [S-05: Shelley transactions are signed without cardano-api](#s-05)

**Next:** Scope into slices once the script-witness and signing surfaces are settled.

**Evidence:** No completion evidence claimed.

## Delivery assurance

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-07 The dependency count cannot rise without the build going red](#s-07) | enabler | Ticketed — [#5425](https://github.com/cardano-foundation/cardano-wallet/issues/5425), [PR #5426](https://github.com/cardano-foundation/cardano-wallet/pull/5426) | landed | milestone desk |
| [S-11 Shipped deprecation work is independently audited](#s-11) | operation | Standing obligation | standing | milestone desk |
| [S-12 The cardano-api pin can leave the build plan](#s-12) | operation | Standing obligation | standing | whoever removes the pin |

### S-07

**As wallet maintainer, I want CI to fail when a package newly reaches cardano-api or a new deprecation suppression appears, so that the milestone's own measure stops being a number someone has to remember to re-check by hand.**

**Tracking:** Ticketed. Supersedes #5423, which was re-cut after its controls were found able to pass without demonstrating the failure they detect. [#5425](https://github.com/cardano-foundation/cardano-wallet/issues/5425), [PR #5426](https://github.com/cardano-foundation/cardano-wallet/pull/5426).

**Now — landed:** Landed. Three ratcheted counters in one CI check, with a negative control that seeds one violation per row. Merged with two blocking review findings still open and adjudicated into a repair batch: the exit-2 refusal branch has no assertion that ships, and row identity is not asserted, so a gate reporting a rise in one row as a rise in all three still passes. The instrument is in place; two of its own self-checks are not yet bound to an observable consequence. The check is wired on push to master and on pull requests, and ran green on master after the merge.

**Acceptance:** One CI check computes all three counters and fails if any rises; every stdout clause and exit branch has a shipped assertion bound to an input the report must respond to.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Carry the adjudicated repair batch into a follow-up; the two blocking rows remain open against shipped code.

**Evidence:** [merge commit 532599d407](https://github.com/cardano-foundation/cardano-wallet/commit/532599d4079a6d560c6a6e30da38af32d9126fa8)

### S-11

**As wallet maintainer, I want an independent audit of the merged spec-module commits, so that green-and-merged is not mistaken for reviewed.**

**Tracking:** Standing obligation. A standing obligation of the desk, not a deliverable; filing an issue would not change who owes it.

**Now — standing:** No auditor was ever seated on that campaign, and its commits are now on master. An audit of shipped code reports defects against production rather than gating a merge, which changes what a finding means but not whether it is owed.

**Acceptance:** A fresh auditor reports on the merged commits and the desk records the disposition.

**Dependencies:** [S-03: The Shelley transaction spec modules no longer suppress deprecations](#s-03)

**Next:** Seat it; the trigger fired on 2026-09-04.

**Evidence:** No completion evidence claimed.

### S-12

**As wallet maintainer, I want no lib/* stanza of any kind to reach cardano-api, so that the pin itself can be deleted, which is what actually removes the dependency from the build.**

**Tracking:** Standing obligation. A registered cross-boundary contract with no owning ticket; milestone acceptance must not wait on it.

**Now — standing:** Deliberately not this milestone's completion criterion. The library-only closure can reach zero while benchmark stanzas still name cardano-api, so a zero there would be true of the milestone and false of the repository. Ratcheted at 13 so the number cannot silently rise.

**Acceptance:** The any-stanza closure over lib/* is empty.

**Dependencies:** [S-07: The dependency count cannot rise without the build going red](#s-07)

**Next:** Carried by the ratchet's second row; no dispatch from this milestone.

**Evidence:** No completion evidence claimed.

## Team operations

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [S-13 The macOS build gate reports on the change under test](#s-13) | operation | Unticketed work | blocked | cardano-foundation infrastructure |

### S-13

**As wallet developer, I want the macOS CI gate to fail only for reasons caused by the change, so that a red gate stays informative instead of training reviewers to ignore it.**

**Tracking:** Unticketed work. Outside this repository's issue tracker; owned by the infrastructure team and carried to them by the project desk.

**Now — blocked:** The macOS runner is out of disk: the nix builder fails with 'No space left on device'. Re-running the identical commit three days later reproduced it exactly, so it is a persistent condition rather than a flake, and retrying will not clear it.

**Acceptance:** Space is reclaimed on the runner and the gate passes on an unchanged commit.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Routed to the infrastructure team; it does not gate any milestone work.

**Evidence:** No completion evidence claimed.

## Maintenance

This page and its Gantt are generated from the adjacent story register. The milestone owner must reconcile it on material state changes and before handoff. Updating the timestamp alone is not reconciliation. A normal debrief reads this page; an authorised state sweep updates and publishes it. If publication is blocked, the desk must name the stale publication and pending changes.

Register schema: `milestone-stories/v1`. Parsed-register SHA-256: `5c7fb28917ea5e24232d5b707b53cfe07e3ea3cd45d7463ffe29fa3094ac852d`.

<!-- Generated by debrief/scripts/render-milestone.mjs; edit the JSON register, then regenerate. -->
