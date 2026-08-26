# M6 — Dijkstra HF readiness (#118) — state

Updated: 2026-08-26

Outcome: the wallet is READY for the Dijkstra hard fork — every era code path
implemented and exercised. The outcome is readiness, NOT a version number.


> ## ⛔ PAUSED — machine-wide `OMNIA PAUSA`, 2026-08-26T20:14Z
>
> Order: `/tmp/machine/pausa/OMNIA-PAUSA-2026-08-26T2014Z.md`, issued by the
> machine owner on explicit operator instruction. **This is a pause, not a
> teardown** — nothing was killed, every context survives, every lane resumes on
> an explicit RELEASE.
>
> Every lane under this milestone reached a safe point and is **PARKED**: the
> epic owner, both live ticket lanes (L6, L7) and L7's commit owner each filed
> their own acknowledgement. No lane was mid-write. This desk is parked too.
>
> **Routing defect, recorded not smoothed:** the order arrived at this pane
> **directly** from the machine owner, not through the project owner. This
> desk's inbox carries nothing newer than `NOTE-008` (2026-08-25T14:27Z), while
> the previous budget park *did* arrive as a governed relay (`NOTE-006`). The
> whole wallet cascade was addressed pane-by-pane. Complied anyway — the order
> is safe, reversible and operator-instructed, and refusing a machine-wide
> quiesce on a routing technicality would be the worse failure — but **the
> RELEASE must be expected to arrive the same ungoverned way**, so the parent
> may not know these lanes are parked.
>
> **The most consequential fact about this pause is below, in Preservation.**


## Preservation risk — the bump is NOT durable

**21 commits — 26 of 28 packages of completed bump work — exist only under
`/tmp`.**

| fact | value |
|---|---|
| local branch | `chore/issue-5397-node-11-1-0` @ **`71f7c29`**, worktree **clean** (0 modified) |
| lives at | `/tmp/projects/cardano-wallet/ms6-dijkstra/e-node-11-1-0/work/wallet-5397` |
| pushed head of PR #5399 https://github.com/cardano-foundation/cardano-wallet/pull/5399 | **`027add45`** — an L1-era commit |
| unpushed | **21 commits ahead** |

`systemd-tmpfiles-clean.timer` cleans `/tmp` at **10 days** and every runtime
root in this milestone lives there. Pausing does not lose this work — it is at
rest and the worktree is clean — but a **long** pause plus a `/tmp` sweep or a
host restart would. Pushing is the epic owner's step (it is the credential-
bearing one, and the barred seats must not touch it), and starting it is
outside a pause. **Recorded here so the decision is the operator's and is taken
knowingly, not by default.** If the pause is expected to outlive a few days, a
push of `71f7c29` to `#5399` should be released as a single scoped exception.

Legend: ✅ done · 🟡 active/next · ⏳ queued · ⛔ blocked · ❓ unknown

## Where the milestone is

The dependency advance is **26 of 28 packages complete** and was two benchmark
packages from done when the pause landed. Eight levels `L0`→`L7` were run in
sublibrary topological order, one commit per sublibrary per `cardano-deps`;
six levels closed clean, `L6` was accepted at 19:04Z, and `L7`'s commit owner
had already reached `PROOF-COMPLETE` on the same candidate before the order
arrived — it awaits only a fresh auditor.

The binding operator invariant held across **all eight levels**: the Dijkstra
census stayed at **44** with its positive control at **3**. The bump did not
silently consume the stub surface, and that was proven at every level rather
than assumed at the end.

```mermaid
flowchart TD
    A["✅ intake + census 2026-08-25<br/>44 stubs / 15 files"] --> B["✅ epic #5395 dispatched"]
    B --> T["✅ ticket #5397 — the cardano-deps bump<br/>PR #5399 (draft)"]
    T --> L0["✅ L0 6/6"] --> L1["✅ L1 6/6"] --> L2["✅ L2 5/5"] --> L3["✅ L3 2/2"]
    L3 --> L4["✅ L4 3/3"] --> L5["✅ L5 2/2"] --> L6["✅ L6 2/2<br/>accepted 71f7c29"]
    L6 --> L7["⛔ L7 2 pkgs — PROOF-COMPLETE at 71f7c29<br/>PARKED awaiting fresh Codex auditor"]
    L7 --> PUSH["⛔ 28/28 → push + PR update<br/>epic-owned, credential-bearing"]
    PUSH --> CARRY["🟡 DROP temporary carry b42b244<br/>once PR #5402 lands the tracing fix"]
    INV["✅ census 44 / control 3<br/>held at every one of eight levels"] --> L7
    RISK["⛔ 21 commits unpushed, /tmp only<br/>10-day tmpfiles cleaner"] --> PUSH
    UP2["🟡 UPSTREAM PIN-SET MOVES to 11.1.0<br/>ledger-read: PR #22 EXISTS, consume 49b325ca<br/>balance-tx: no 11.1.0 branch, AUTHOR it"] --> T
    Q2["✅ Q-002 RULED — decouple:<br/>migrate now, hold the pin"] --> UP2
    Q1["✅ Q-001 RULED — M6 advances first,<br/>#5381 consumes"] --> M
    D1["✅ closure settled from the resolver:<br/>cardano-addresses NOT in it"] --> REL["⚠️ #5381 has TWO blockers:<br/>CHaP date AND empty crypton range"]
    REL --> UP["✅ crypton ceiling shipped upstream<br/>crypto-class 2.6.0.0 declares ^&gt;=1.1<br/>— A2.0 upstream sub-deliverable CUT"]
    UP --> V26["🟡 blocker MOVED, did not vanish:<br/>neither pin delivers 2.6.0.0<br/>— settle from RESOLVER output"]
    M{"⏳ Arc 2 — CONDITIONAL<br/>runs only if Arc 1 leaves M6 short"}
    W["✅ Q-004 RULED: waiver DEFERRED"] --> M
    A --> R["🟡 #5209 re-scope — criterion cannot fail"]
    R --> S["⚠️ Arc 1: stub elimination — PREMISE IN DOUBT<br/>upstream feat/dijkstra-era + 001-dijkstra-recent-era<br/>exist on cardano-balance-transaction. Re-check first."]
    S --> CK["🟡 A1.6 — one reconcile(declared, observed)<br/>over a registry of pin pairs. Strong metered seat (A-009)."]
    CK --> AU["⏳ outcome audit against the<br/>published artifact, not the source tree"]
    STB["❓ stable 11.1.x published<br/>no date known"] --> P["⏳ pin flip<br/>its own final gated child"] --> AU
    S --> DONE{"❓ does Arc 1 close the surface?"} --> AU
    ART["✅ artifact: nightly pre-release line"] --> AU
    AU --> C["⏳ milestone close"]
    NEW["✅ #5403 filed during the work:<br/>tracked specs/ breaks GHC's C probe"] --> C
```

Order only — no task here carries a duration estimate, so no bar has a width.

## The work: use `cardano-deps` to bump to cardano-node 11.1.0

This milestone executes the `cardano-deps` dependency-bump workflow with target
**`cardano-node` 11.1.0**. Dijkstra era support is the *outcome*; the bump is the
*work* that gets there.

The workflow, in dependency order:

1. **Each upstream `source-repository-package` dep moves its own pin set to
   11.1.0**, then the wallet consumes those commits.
   - `cardano-ledger-read` — **already done upstream**: PR **#22**, branch
     `chore/issue-21-node-11-1-0`, head **`49b325ca99`**, open. Consume it.
   - `cardano-balance-transaction` — **not done**: the wallet pin is still the
     11.0.1 pin set (PR #42). **Author the 11.1.0 branch**, using #22 as the
     pattern.
2. **Wallet pin set moves**: `cabal.project` constraints block to the 11.1.0
   package versions, CHaP and hackage `index-state` in lockstep, `flake.nix`
   `cardano-node-runtime` ref, `flake.lock` CHaP aligned to the node's own CHaP
   rev.
3. **`.cabal` bounds updated in sublibrary topological order**, one commit per
   sublibrary, per `cardano-deps`. **This is what `L0`→`L7` executed.**
4. **Dijkstra era code paths** completed as the adaptation lands.

Standing constraint from `A-002`: the pinned node **ref** stays on a stable
release until a stable `11.1.x` exists. The migration proceeds against 11.1.0;
the ref flip is its own final gated step.

## Units

| unit | state | note |
|---|---|---|
| epic **#5395** `e-node-11.1.0` | ⛔ parked | https://github.com/cardano-foundation/cardano-wallet/issues/5395 — Arc 1 (6 children) + Arc 2 (3 children, conditional) + 4 commissioned checks. Lane `wallet:3`. |
| ticket **#5397** — the `cardano-deps` bump | ⛔ parked at **26/28** | https://github.com/cardano-foundation/cardano-wallet/issues/5397 · PR https://github.com/cardano-foundation/cardano-wallet/pull/5399 (draft). Branch `chore/issue-5397-node-11-1-0` @ `71f7c29` on base `0fe8f37`. Gate `GATE-PASS[structure]`. **Scope drifted far past its title** — filed as two SRP pin bumps, executed as a 28-package topological bump. The title should be re-cut before the PR leaves draft. |
| ↳ `L0`–`L6` | ✅ 26/28 | Six levels closed clean; `L6` accepted 19:04Z at `71f7c29`, audit PASS. Most packages needed **no change** — recorded as fact, not as a reason to have skipped them. |
| ↳ `L7` benchmarks | ⛔ parked, PROOF-COMPLETE | `cardano-wallet-benchmarks`, `cardano-wallet-blackbox-benchmarks`. Candidate `71f7c29` proof-complete before the pause; needs a fresh **Codex** auditor on release (its CO is claude — family alternation). |
| ↳ temporary carry `b42b244` | 🟡 must be dropped | A **proven** contra-tracer 0.2 fix (3 `Monad m` constraints + one `runTracer`→`traceWith` in `lib/cardano-wallet-tracing`) that belongs to PR https://github.com/cardano-foundation/cardano-wallet/pull/5402, not to this branch. Built green, `fourmolu` clean, patch at `e-tracing-migration/handoffs/PROVEN-tracing-0.2-fix.patch`. **Rebase and drop it once #5402 carries the fix.** Left in place, it lands another epic's code under this one's PR. |
| **upstream pin-set moves to node 11.1.0** | 🟡 | Each `source-repository-package` dep moves its own pin set; the wallet consumes those commits. |
| ↳ `cardano-ledger-read` | 🟡 **exists upstream, consume it** | PR **#22** `chore: move pin set from cardano-node 11.0.1 to 11.1.0`, branch `chore/issue-21-node-11-1-0`, head **`49b325ca99`**, **OPEN**. Real code: `TPraos.BHeader`→`.BlockHeader`, `Praos.Header` relocated out of `ouroboros-consensus` into `cardano-protocol-tpraos`, KES `fixedSize`, `PackageImports`, plus `cabal.project`/`.cabal`/`flake.*`. **Wallet target is `49b325ca`, not `main`'s `54f91a7187`.** |
| ↳ `cardano-balance-transaction` | 🟡 **must be authored** | Wallet pin `c3a340d1` = merge of PR #42 `chore/issue-41-node-11-0-1`, i.e. still the **11.0.1** pin set. **No `node-11-1-0` branch exists.** Author it following #22 as the pattern. |
| ↳ upstream branches not yet assessed | ❓ | `feat/dijkstra-era` (ahead 6/behind 43), `001-dijkstra-recent-era` (ahead 1/behind 34), `002-remove-cardano-api`, `fix/relax-cardano-addresses-constraint` — all on `cardano-balance-transaction`. The first two bear on Arc 1's premise. |
| #5209 Dijkstra era support | 🟡 | title stale (names a 10.6.2 bump the repo left behind) and acceptance criterion cannot fail; being re-cut |
| A1.6 reconcile check | ⏳ | Held for a **strong metered** ticket-owner seat per `A-009`. Now has a **fourth** registered pin pair (`srp-pin-set-vs-node-target`). |
| outcome audit | ⏳ | procedure not yet written; recorded so completion cannot be claimed by counting epics |

## Blockers

| item | state | detail |
|---|---|---|
| `OMNIA PAUSA` 2026-08-26T20:14Z | ⛔ **active** | Every lane parked. Resumes only on an explicit RELEASE in `/tmp/machine/pausa/`. |
| 21 unpushed commits under `/tmp` | ⛔ **preservation risk** | See Preservation above. Not lost by pausing; lost by a long pause plus a `/tmp` sweep. |
| `L7` fresh auditor | ⛔ parked | Blocked only by the pause. Must be **Codex** — alternation against a claude commit owner. |
| PR #5402 vs carry `b42b244` | 🟡 coupling | This branch carries another epic's fix. Cross-epic ordering, not a defect. |
| `Q-001` cardano-addresses ownership | ✅ ruled, then ⚠️ **corrected** | #5293 is superseded by #5381; closeout went to M119. **Correction:** my claim that Arc 2 would *unblock* #5381 was false — #5381 also carries an empty `crypton` intersection, which Arc 2 does not clear. The planned release signal is withdrawn. |
| `Q-004` minimal-advance waiver | ✅ ruled | Deferred until Arc 2 is actually reached. Arc 1 needs none. |
| `crypton` ceiling conflict | ✅ **resolved upstream — scope cut** | `cardano-crypto-class` **2.6.0.0** declares `crypton ^>=1.1`, intersecting `cardano-addresses` 4.0.8 exactly. It entered CHaP 2026-07-27 — a month before three separate desks asserted no such version existed. |
| crypto-class 2.6.0.0 vs the node-aligned pin set | 🟡 open question, not a blocker | The blocker **moved** rather than vanished. `cabal.project:191` pins `==2.3.3.0`; node 11.1.0 carries 2.5.0.0. **Neither delivers 2.6.0.0**, so adopting it means deliberately diverging from the node-aligned pin set — the exact hazard `node-pin-lockstep` exists to catch, caught before that check was ever built. |
| `Q-002` prerelease pin | ✅ ruled | Decouple: migrate against 11.1.0 now, hold the pinned ref on a stable release, pin flip is its own final gated child. |
| stable `11.1.x` publication date | ❓ unknown | No date is known and none is inferable. The pin flip waits on it. |
| Dijkstra HF date vs stable `11.1.x` | ❓ unknown | If the fork lands first, shipping against a prerelease becomes a user-facing release-policy question for the **operator**. |

## What changed since the last update

**This page was materially false and is repaired.** Yesterday's version said
*"the desk was founded today… no code work is dispatched yet"*. By the time the
pause landed, the epic had run **eight levels and 26 of 28 packages**. A state
page that under-reports its own milestone by twenty-six packages is a desk
incident, not cosmetic debt: the instrument is the sweep cadence, and a page
refreshed on the desk's own transitions but not on its children's will always
lag exactly this way. Recorded, and the re-read now starts at the child lanes'
journals rather than at this desk's.

**Two supervision gaps of the same shape, at two different levels.** `L5` and
then `L6` each had a commit owner finish and sit unnoticed — 40 and 120 minutes
— because a ticket owner has no event loop of its own and a completed child
waits until someone looks. That is a structural property of the role, not a
worker fault, and the epic named it as the single largest source of dead time in
the run. It is the same shape as this desk's stale page: **a hierarchy where
every level polls downward on its own schedule accumulates latency at every
edge.** Worth a mechanism, not another reminder.

**The epic caught its own errors by compiling rather than by reading**, and
recorded them: a constraint census that checked `mkTracer` callers pronounced
`flatContramapTracer` fine on constraints while it failed on a *second*
property, turning 3 sites into 4. That is the same failure this desk made on the
upstream search — a check that passes for a reason narrower than the claim it
licenses.

**The picture of the upstream work was wrong and is corrected.** Every
"docs-only no-op" statement published on 2026-08-25 was measured against each
repo's `main`. `main` was the wrong denominator. For **`cardano-ledger-read` the
11.1.0 work already exists** (PR **#22**, head `49b325ca99`, open) and it is
real code. For **`cardano-balance-transaction` it does not exist** — the wallet
pin is still the 11.0.1 pin set and the 11.1.0 branch has to be authored.

Two published negative results were false: the epic's *"no 11.1.0 adaptation
exists upstream"* and this desk's *"the delta is docs-only"*. Both ran positive
controls **on the instrument** and neither ran one on the **search space**. A
working instrument aimed at the wrong denominator returns a confident wrong
answer, and no amount of instrument control catches it. New rule in every brief:
**when reporting an absence upstream, state the search space and justify it —
`main` is not "upstream".**

Consequence for **Arc 1**: it was decomposed on the premise that all Dijkstra
adaptation is wallet-side. `cardano-balance-transaction` carries
`feat/dijkstra-era` and `001-dijkstra-recent-era`. That premise is now in doubt
and is re-checked before the decomposition is trusted.

**Two new contract shapes came out of the epic's gate**, both worth carrying
into `A1.6`'s registry:

- `gate-scope-gap` — the gate checked `lib/<pkg>` directories only, so a
  concurrent write to `cabal.project` would have been **invisible** to the
  one-commit-per-sublibrary structure check. Found while ruling, recorded rather
  than relied on.
- `gate-environment-dependence` — a gate whose verdict depends on an environment
  the change under test can break cannot distinguish regression from breakage.
  Now explicitly **three-valued**: `PASS` / `FAIL` / `INCONCLUSIVE`.

**The `crypton` blocker was never real in the form three desks recorded it.**
`cardano-crypto-class` 2.6.0.0 has declared `crypton ^>=1.1` since 2026-07-27.
A2.0's upstream sub-deliverable — clone `cardano-base`, widen a bound, consume a
fork — is cut before any seat was spent on it. Two of this desk's three fetch
methods for the fact were themselves broken, and only positive controls revealed
it. The operative rule: **before reporting an absence, show the method finding
something you know is there.**

**Operator correction, and it lands on me.** I had recorded #5381's `crypton`
ceiling as blocked on an outside party. That is not how this repository consumes
upstream fixes, and `cardano-deps` says so plainly — `cabal.project` already
carries **five** `source-repository-package` blocks pinning unreleased upstream
commits. I escalated past a mechanism that was already in the file I had read.
Bumping upstream is this epic's work.

**And a second one.** I read the operator's *"no code mutation madness, only
sanity checks"* as a fence on the whole ticket and wrote it into the epic's
durable brief. It was a fence on the **auditor's behaviour**. The deliverable
was always the commit. That misreading turned a landing ticket into a reporting
ticket for several hours and had to be retracted by the operator directly.
