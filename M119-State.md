State — Updated: 2026-08-25
Legend: ✅ done · 🟡 active/next · ⏳ queued · ⛔ blocked · ❓ unknown · 👤 external review · ⏸ paused

```mermaid
flowchart LR
  R["✅ Release v2026-08-21 shipped"] --> Z["outcome audit"]
  M["✅ #5350/PR #5363 MERGED 08-25<br/>(project-direct lane, not M119)"] --> E1
  subgraph burn["burn-down 6/27 — need 8 more"]
    Q1["✅ #5326 PR #5388 — 58/58 GREEN<br/>criterion 4 MET on merge head<br/>👤 awaiting Pawel review"] --> Q1b["👤 Pawel review after delivery"]
    Q1 --> Q2["⏳ #5334 #5146 → #5108 #5094"]
  end
  subgraph epic["⏳ epic #5389 Agda→Lean (filed 08-25)"]
    E1["#5390 pinned Lean gate<br/>AT PARITY — founds from zero"] --> E2["#5391 delegation + #5350 mirrors"]
    E1 --> E3["#5392 read primitives"]
    E3 --> E4["#5393 rest of read model"]
    E2 --> E5["#5394 remove Agda + guard"]
    E4 --> E5
  end
  X["⛔ #5381 cardano-addresses 4.0.8<br/>TWO blockers: CHaP index-state<br/>+ crypton ceiling (no ccc admits >=1.1)<br/>node pin-set advance does NOT help"] --> Z
  D["⛔ operator decisions: #5330 · #5115 · mithril ancillary probe"] --> Z
  U["❓ M6/#118 node 11.1.0 — NOT M119<br/>possible #5381 overlap, to arbitrate"]
  burn --> Z
  epic --> Z
```

**Released 2026-08-25T09:48Z**, full Wallet scope, operator authority. The desk
is ACTIVE. The release waived nothing; no pause-era automation was re-armed.

### #5326 — the deferred proof passed

The `Conway Integration Tests` red that this desk refused to classify while
parked has been classified **from the actual job log**, by the lane and then
independently by this desk:

- `shutdown drain acquired=2 closed=2 … sigterm=True`
- `SIGTERM drain observes two wallet close callbacks ✔ (22248ms)`

**Acceptance criterion 4 is met** — two workers, real SIGTERM on the shipped
shutdown path, both close callbacks observed, bounded. The failure was
`SHARED_TRANSACTIONS_LIST_RANGE_03` ("Expected at least one transaction with a
time") in a `1055 examples, 1 failure, 41 pending` run — a shared-wallet
transaction time-range test, unrelated by scope to worker shutdown.

**Nobody called it a flake.** The lane recorded `flake_label=not-asserted`. It
was neither outcome the desk predicted; it was a third. That unrelated red
remains someone's problem and is a candidate standalone ticket — it is not
#5326's to absorb.

PR #5388 is rebased onto the new master (`68c5457c46` → `df1cdf6dc6`) and its
post-rebase gate is running. It is authorized to run to completion — diagnosis,
correction if required, verification, review, merge, closure. Completing it
means completing it, not closing it.

### Epic #5389 filed — and it is not the migration the drafts described

Children **#5390–#5394**, sequenced **after** the current queue. Two facts
established by reading the repository changed the epic's shape:

1. **The Agda side is unusually well checked.** `nix/delegation-agda.nix` (CI job
   `delegation-agda`) mutates each named #5350 law and *requires the typecheck to
   fail* — and errors loudly if the check ever stops being able to fail. It is
   proven able to fail on every run.
2. **The Lean side has never gated anything.** `lean.yml` is path-filtered to
   `specifications/**.lean`; no master push has ever matched. One run in its
   entire history: 2026-02-13, manual dispatch, non-master. #5340 closed this by
   removing the badge, not by fixing the gate.

So this is **not** "unchecked Agda → checked Lean". It is *"a check that proves
it can fail"* → *"a check that has never run"*. #5390 founds a Lean gate from
zero and must reach **parity**, mutation controls included. A Lean check that
typechecks but cannot demonstrate failure would be a strict regression wearing
the costume of progress — that is now an explicit acceptance criterion on #5390,
#5391 and #5394, and the registry's most important unenforced contract until
#5390 lands.

### Not this milestone

`cardano-node` 11.1.0 under **M6 — Dijkstra HF readiness** (#118, anchor #5209)
is a separate milestone. Not absorbed, not queued, nothing filed against it.
Flagged for arbitration: a node pin-set advance is exactly what **#5381** waits
on, so a real dependency-surface overlap is plausible.

### #5381 — blocker corrected, and it is stuck harder than recorded

Two rulings on this were wrong and both were withdrawn after this desk
re-derived rather than complied. Settled position, **two independent blockers,
neither sufficient alone**:

1. **Visibility** — `cabal.project:56` pins CHaP `2026-07-20T14:49:58Z`;
   `cardano-addresses-4.0.8` entered CHaP `2026-08-16`. Invisible to the solver.
2. **Solvability** — `cardano-crypto-class ==2.3.3.0` declares `crypton ^>=1.0`
   (= `<1.1`); `cardano-addresses-4.0.8` declares `crypton >=1.1 && <1.2`.
   **Intersection empty.**

**No published `cardano-crypto-class` admits `crypton >=1.1`** — 2.3.3.0,
2.4.0.0, and 2.5.0.0 (the version `cardano-node` 11.1.0 requires) all declare
`^>=1.0`. **A node pin-set advance therefore does not unblock this**, which also
corrects an assumption on the M6 side.

Public record corrected on the issue with the intersection shown, not described.
The real unblock — raising `cardano-crypto-class`'s ceiling upstream — is filed
as a candidate with a named-uncertainty estimate and **not started**; placement
is the project owner's, as it is another organization's repository.

### #5326 delivered — 58/58 green, awaiting Pawel

PR #5388 is ready (`draft=false`), MERGEABLE, **58/58 CI green** on the rebased
head `df1cdf6dc6`, and sits at `AWAITING-EXTERNAL-REVIEW` — which the issue
defines as delivery success, not a blocker.

**Criterion 4 re-verified by this desk on the exact head that will merge**, since
the rebase invalidated the earlier proof:

```
shutdown drain acquired=2 closed=2 … sigterm=True
SIGTERM drain observes two wallet close callbacks ✔ (22305ms)
1055 examples, 0 failures, 41 pending
```

The test that failed pre-rebase passes here on its own — which supports the
unrelated-and-transient reading **without anyone having had to guess it in
advance**. No flake label was ever asserted, and none turned out to be needed.

Merge belongs to Pawel's review and the operator. The operator's *pause after
#5326 merge* boundary takes effect when it lands: the rest of the queue and epic
#5389 stay undispatched.

### Standing method rule — adopted, and put into the tickets

> **Before reporting an absence, show the method finding something you know is
> there.**

The dual of the negative control this milestone already required:

| control | proves | catches |
|---|---|---|
| negative | the check *can fail* | a guard that always passes |
| positive | the search *can find* | a zero meaning "broken method", not "absent" |

Adopted after a dependency investigation where **two of three independent
methods would have confirmed a false answer** — a real version's git tag 404s
identically to a bogus one, and a second method failed its own positive control
outright. Only the control separated finding from fabrication.

Now written into #5394's acceptance criteria (both of its load-bearing criteria
are absence claims) and into #5389 as a standing requirement for every child.
