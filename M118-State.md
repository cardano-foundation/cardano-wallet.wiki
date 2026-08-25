# M6 — Dijkstra HF readiness (#118) — state

Updated: 2026-08-25

Outcome: the wallet is READY for the Dijkstra hard fork — every era code path
implemented and exercised. The outcome is readiness, NOT a version number.


> ## ✅ RELEASED — 2026-08-25T13:20Z. Work has resumed.
>
> The 11:40Z budget park is **lifted for Cardano Wallet only**.
>
> - **Release:** `/tmp/machine/pausa/RELEASE-2026-08-25T1320Z-wallet-full.md`,
>   sha256 `14d760baead40a8d7881397be276528d840bfe51523501c9978c2716304c4e10`
>   (recomputed at this desk, matches). Authority: human operator. It releases
>   `BUDGET-PAUSE-2026-08-25T1140Z-wallet-too.md` (`d4c7e6a9…`, also
>   re-verified). The operator is knowingly reopening a metered lane.
> - **Parked** 11:40Z → **released** 13:20Z. Both ends of the gap are now on the
>   public record.
> - **Reconciled before mutating, not assumed.** `origin/master` moved
>   `346786a1` → `0a7332482c` during the park (#5326's drain landed as PR
>   #5388, plus #5363). The census was re-derived **at `origin/master`** without
>   touching the read-only checkout: **44 across 15 files — unchanged.**
>   #5326's drain does not touch the Dijkstra surface. Positive control passed,
>   so the unchanged count is evidence rather than a stalled instrument.
> - **Protected file** `.llm/issue-5309-unit-memory-analysis.md` re-verified
>   intact at `71e6dee8…`.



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
   sublibrary, per `cardano-deps`.
4. **Dijkstra era code paths** completed as the adaptation lands.

Standing constraint from `A-002`: the pinned node **ref** stays on a stable
release until a stable `11.1.x` exists. The migration proceeds against 11.1.0;
the ref flip is its own final gated step.

Legend: ✅ done · 🟡 active/next · ⏳ queued · ⛔ blocked · ❓ unknown

## Where the milestone is

The desk was founded today. One epic is being instantiated: advance the
dependency surface toward `cardano-node` 11.1.0 in service of Dijkstra
readiness. No code work is dispatched yet, and none may be until two rulings
land — the node 11.1.0 pin is a **prerelease**, and `cardano-addresses` is
claimed by three places at once.

```mermaid
flowchart TD
    A["✅ intake + census<br/>2026-08-25"] --> B["✅ epic e-node-11.1.0<br/>dispatched, pane %121"]
    B --> D0["✅ D0 epic issue #5395 filed"]
    D0 --> D1["🟡 D1 compatibility +<br/>forced-closure report"]
    Q1["✅ Q-001 RULED 2026-08-25<br/>M6 advances first, #5381 consumes"] --> M
    Q2["✅ Q-002 RULED 2026-08-25<br/>decouple: migrate now, hold the pin"] --> UP2["🟡 UPSTREAM PIN-SET MOVES to 11.1.0<br/>ledger-read: PR #22 EXISTS, consume 49b325ca<br/>balance-tx: no 11.1.0 branch, AUTHOR it"] --> M
    M{"⏳ Arc 2 — CONDITIONAL<br/>runs only if Arc 1 leaves M6 short.<br/>Trigger: a NAMED capability that cannot be<br/>implemented at the current pin + its<br/>compile error or missing API"}
    D1 --> CLO["✅ closure settled from the resolver:<br/>cardano-addresses NOT in it;<br/>crypto-class + consensus majors ARE"]
    CLO --> REL["⚠️ #5381 has TWO blockers:<br/>CHaP date AND empty crypton range.<br/>Arc 2 clears only the first"]
    REL --> UP["✅ crypton ceiling: upstream ALREADY shipped it<br/>crypto-class 2.6.0.0 declares ^>=1.1<br/>— A2.0 upstream sub-deliverable CUT"]
    UP --> V26["🟡 the blocker MOVED, it did not vanish:<br/>neither the current pin nor 11.1.0 delivers 2.6.0.0<br/>— can the wallet carry it and stay node-coherent?<br/>settle from RESOLVER output, not declared ranges"]
    CLO --> W["✅ Q-004 RULED: waiver DEFERRED<br/>until Arc 2 is actually reached"]
    W --> M
    RULED["✅ OPERATOR RULED 2026-08-25:<br/>Dijkstra readiness is the goal;<br/>11.1.0 was the assumed MEANS"] --> M
    D1 --> M
    A --> R["🟡 #5209 re-scope — criterion cannot fail<br/>re-cut is binding, built from the census script"]
    R --> S["⚠️ Arc 1: stub elimination — PREMISE IN DOUBT<br/>built on all-Dijkstra-work-is-wallet-side;<br/>upstream feat/dijkstra-era + 001-dijkstra-recent-era<br/>exist on cardano-balance-transaction. Re-check first."]
    D0 --> S
    CK["🟡 A1.6 — one reconcile(declared, observed)<br/>over a registry of pin pairs:<br/>pinned-ref-must-be-stable + chap-lockstep<br/>+ node-pin-lockstep. In ARC 1, so it exists<br/>even if Arc 2 never fires"]
    S --> CK
    CK --> AU
    STB["❓ stable 11.1.x published<br/>no date known"] --> P["⏳ pin flip<br/>its own final gated child"]
    S --> TRG["🟡 Arc 1 children each record what they<br/>could NOT close on the current pin, and why<br/>— this IS the Arc 2 trigger evidence"]
    TRG --> M
    TRG --> AU["⏳ outcome audit against the<br/>published artifact, not the source tree"]
    S --> DONE{"❓ does Arc 1 close the surface?<br/>if YES: M6 completes with NO ecosystem major,<br/>NO consensus major, NO Hackage jump —<br/>intended outcome, not a shortfall"}
    DONE --> AU
    P --> AU
    ART["✅ artifact: nightly pre-release line<br/>graduates to Release vYYYY-MM-DD"] --> AU
    AU --> C["⏳ milestone close"]
```

Order only — no task here carries a duration estimate, so no bar has a width.

## Units

| unit | state | note |
|---|---|---|
| epic **#5395** `e-node-11.1.0` | 🟡 | https://github.com/cardano-foundation/cardano-wallet/issues/5395 — filed 2026-08-25. Arc 1 (6 children, stub elimination on the current pin, unblocked now, 4 parallel-safe) + Arc 2 (3 children, pin-set advance, last one is the gated pin flip) + 4 commissioned checks, all `enforced: NONE` today. Lane: `wallet:5` pane `%121`. |
| **upstream pin-set moves to node 11.1.0** (`cardano-deps` workflow) | 🟡 active | The real work. Each `source-repository-package` dep moves its own pin set to 11.1.0; the wallet then consumes those commits. Seats: TO `grok`, CO `qwen`, auditor `claude` Sonnet. |
| ↳ `cardano-ledger-read` | 🟡 **exists upstream, consume it** | PR **#22** `chore: move pin set from cardano-node 11.0.1 to 11.1.0`, branch `chore/issue-21-node-11-1-0`, head **`49b325ca99`**, **OPEN**. Real code: `TPraos.BHeader`→`.BlockHeader`, `Praos.Header` relocated out of `ouroboros-consensus` into `cardano-protocol-tpraos`, KES `fixedSize`, `PackageImports`, plus `cabal.project`/`.cabal`/`flake.*`. **Wallet target is `49b325ca`, not `main`'s `54f91a7187`.** |
| ↳ `cardano-balance-transaction` | 🟡 **must be authored** | Wallet pin `c3a340d1` = merge of PR #42 `chore/issue-41-node-11-0-1`, i.e. still the **11.0.1** pin set. **No `node-11-1-0` branch exists.** Author it following #22 as the pattern. |
| ↳ upstream branches not yet assessed | ❓ | `feat/dijkstra-era` (ahead 6/behind 43), `001-dijkstra-recent-era` (ahead 1/behind 34), `002-remove-cardano-api`, `fix/relax-cardano-addresses-constraint` — all on `cardano-balance-transaction`. The first two bear on Arc 1's premise. |
| #5209 Dijkstra era support | 🟡 | title stale (names a 10.6.2 bump the repo left behind) and acceptance criterion cannot fail; being re-cut |
| Dijkstra implementation slices | ❓ | not decomposable until upstream era-promotion facts are established |
| outcome audit | ⏳ | procedure not yet written; recorded so completion cannot be claimed by counting epics |

## Blockers

Both gates that blocked this milestone this morning are **ruled**. One genuine
unknown remains, and it is an external date nobody here controls.

| item | state | detail |
|---|---|---|
| `Q-001` cardano-addresses ownership | ✅ ruled, then ⚠️ **corrected** | #5293 is superseded by #5381; closeout went to M119. M6 advances the pin-set; #5381 does not race it. `cardano-addresses` is **not** in 11.1.0's forced closure. **Correction 2026-08-25:** my claim that Arc 2 would *unblock* #5381 was false — #5381 also carries an empty `crypton` intersection (`cardano-addresses` 4.0.8 needs `>=1.1 && <1.2`; `cardano-crypto-class` 2.5.x declares `^>=1.0`), which Arc 2 does not clear. The planned release signal is withdrawn. |
| `Q-004` minimal-advance waiver | ✅ ruled 2026-08-25 | Deferred until Arc 2 is actually reached. Arc 1 needs none. |
| `crypton` ceiling conflict | ✅ **resolved upstream — scope cut** | `cardano-crypto-class` **2.6.0.0** declares `crypton ^>=1.1`, intersecting `cardano-addresses` 4.0.8 exactly. It entered CHaP 2026-07-27 — a month before four separate desks asserted no such version existed. A2.0's upstream sub-deliverable is cut; nothing is cloned, widened, forked or upstreamed. Found by the M119 desk checking whether its *own* published claim was false. |
| crypto-class 2.6.0.0 vs the node-aligned pin set | 🟡 open question, not a blocker | The blocker **moved** rather than vanished. `cabal.project:191` pins `==2.3.3.0` inside the node-11.0.1 block; node 11.1.0 carries 2.5.0.0. **Neither delivers 2.6.0.0**, so adopting it means deliberately diverging from the node-aligned pin set — the exact hazard `node-pin-lockstep` exists to catch, caught before that check was ever built. To be settled from resolver output, not declared ranges. Not an Arc 2 trigger. |
| `Q-002` prerelease pin | ✅ ruled 2026-08-25 | Decouple: migrate against 11.1.0 now, hold the pinned ref on a stable release, pin flip is its own final gated child. |
| stable `11.1.x` publication date | ❓ unknown | No date is known and none is inferable. The pin flip waits on it. This is rendered `unknown` rather than queued because nothing here can move it. |
| Dijkstra HF date vs stable `11.1.x` | ❓ unknown | If the fork lands first, shipping against a prerelease becomes a user-facing release-policy question for the **operator**. Standing instruction: carry the collision early, not late. |

Not a blocker but the most consequential open question: whether
`cardano-addresses` is in 11.1.0's forced closure at all. It was flagged from
issue titles and must be settled from the resolver — epic D1 answers it either
way, and the project owner relays that answer to M119.

## What changed since the last update

**The picture of the upstream work was wrong and is corrected.** Every
"docs-only no-op" statement published earlier today was measured against each
repo's `main`. `main` was the wrong denominator.

Per `cardano-deps`, a node 11.1.0 bump means each ecosystem dependency moves its
own pin set to 11.1.0 and the wallet consumes those commits. For
**`cardano-ledger-read` that work already exists** — PR **#22**, branch
`chore/issue-21-node-11-1-0`, head `49b325ca99`, open — and it is real code:
`Praos.Header` relocated out of `ouroboros-consensus` into
`cardano-protocol-tpraos`, `TPraos.BHeader` renamed, KES `fixedSize`, plus the
pin set itself. The wallet's target is that commit, **not** `main`'s tip. For
**`cardano-balance-transaction` it does not exist** — the wallet pin is still the
11.0.1 pin set and the 11.1.0 branch has to be authored.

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


**The `crypton` blocker was never real in the form four desks recorded it.**
`cardano-crypto-class` 2.6.0.0 has declared `crypton ^>=1.1` since 2026-07-27,
which intersects `cardano-addresses` 4.0.8 exactly. A2.0's upstream
sub-deliverable — clone `cardano-base`, widen a bound, consume a fork — is cut
before any seat was spent on it. The M119 desk found it by going to check
whether its own published comment was false; it was, and it self-corrected
publicly.

Three desks — the M119 desk, the project owner and this desk — read **declared
ranges from a bounded sample** and wrote it up as exhaustive. The epic owner is
not among them: it had located 2.6.0.0 and reported its bound correctly, and it
corrected this page when an earlier version miscredited it. Two of this desk's three fetch methods
for the fact were themselves broken, and only positive controls revealed it — a
`cardano-base` git-tag lookup 404s on 2.6.0.0, and a `raw.githubusercontent`
CHaP path 404s even on a file known to exist. Trusting either method's zeros
would have "confirmed" the wrong answer twice. The operative rule, now carried
into every child brief involving a search: **before reporting an absence, show
the method finding something you know is there.**

The blocker moved rather than disappeared — see the new open question above.


**Operator correction, and it lands on me.** I had recorded #5381's `crypton`
ceiling conflict as blocked on an upstream release by an outside party. That is
not how this repository consumes upstream fixes, and `cardano-deps` says so
plainly — it puts `cardano-base` in the required-clone list, covers "when you
need a specific commit" with `cardano-addresses` as its own worked example, and
ends its dependency-resolution ladder at *"Add as source-repository-package"*.
`cabal.project` already carries **five** such blocks pinning unreleased upstream
commits, three of them `cardano-foundation` repos. I escalated past a mechanism
that was already in the file I had read. Bumping upstream is this epic's work;
it is folded into Arc 2's A2.0, and its cheapest first step is checking whether
`cardano-crypto-class` 2.6.0.0 already relaxes the bound.

The `crypton` conflict itself is unchanged and still real — the ranges are
disjoint, so an upstream change is genuinely required. What changed is who makes
it, not whether it is needed.


Both parked decisions were ruled by the project owner and the fence on
pin-set work is lifted. Migration against 11.1.0 may proceed; the pinned ref
stays on a stable release and the flip became its own final gated child. A new
check is commissioned — `pinned-ref-must-be-stable` — because the ruling
exposed that **nothing anywhere asserts the pinned node ref is stable**, and a
ruling a future lane will not read is not enforcement. It must be proven able
to fail before it is trusted.

`#5293` left this milestone's picture entirely: it is a superseded corpse of
`#5381`, not a third claimant, and its closeout belongs to M119.

Earlier today: the epic owner was dispatched to `wallet:5` pane `%121`
(`START` 10:15:26Z, brief sha256-verified). Intake re-derived against `master`
`346786a1`: the repo pins node **11.0.1**, not the 10.6.2 named in #5209's
title; the real Dijkstra stub surface is **44** items across **15** files (38 error
stubs counted multi-line-aware, plus 6 silently `pending` era tests) — not 13 —
and #5209's own acceptance grep matches only 6 of at least five message shapes,
so it can pass with roughly 38 of the 44 stubs still live. Re-cutting that criterion
is now binding, and it must be shown red on today's tree before it is believed.
