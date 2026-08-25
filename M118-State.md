# M6 — Dijkstra HF readiness (#118) — state

Updated: 2026-08-25

Outcome: the wallet is READY for the Dijkstra hard fork — every era code path
implemented and exercised. The outcome is readiness, NOT a version number.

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
    Q2["✅ Q-002 RULED 2026-08-25<br/>decouple: migrate now, hold the pin"] --> M{"⏳ Arc 2 — CONDITIONAL<br/>runs only if Arc 1 leaves M6 short.<br/>Trigger: a NAMED capability that cannot be<br/>implemented at the current pin + its<br/>compile error or missing API"}
    D1 --> CLO["✅ closure settled from the resolver:<br/>cardano-addresses NOT in it;<br/>crypto-class + consensus majors ARE"]
    CLO --> REL["⚠️ #5381 has TWO blockers:<br/>CHaP date AND empty crypton range.<br/>Arc 2 clears only the first"]
    REL --> UP["🟡 crypton ceiling: OUR work, in Arc 2 A2.0<br/>upstream change pinned by<br/>source-repository-package, not awaited"]
    UP --> V26["❓ check cardano-crypto-class 2.6.0.0 first<br/>crypton bound unknown; may moot the task"]
    CLO --> W["✅ Q-004 RULED: waiver DEFERRED<br/>until Arc 2 is actually reached"]
    W --> M
    RULED["✅ OPERATOR RULED 2026-08-25:<br/>Dijkstra readiness is the goal;<br/>11.1.0 was the assumed MEANS"] --> M
    D1 --> M
    A --> R["🟡 #5209 re-scope — criterion cannot fail<br/>re-cut is binding, built from the census script"]
    R --> S["🟡 Arc 1: stub elimination on the CURRENT pin<br/>6 children, unblocked now, zero blast radius"]
    D0 --> S
    CK["🟡 commissioned check<br/>pinned-ref-must-be-stable<br/>prove RED before trusting it"] --> P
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
| `crypton` ceiling conflict | 🟡 **task, not a blocker** | **Operator correction 2026-08-25:** I had recorded this as an external wait on an upstream release. It is not — bumping upstream is in scope. `cardano-deps` puts `cardano-base` in the required-clone list and ends its resolution ladder at `source-repository-package`; `cabal.project` already carries five such blocks pinning unreleased upstream commits. Folded into Arc 2 A2.0. First step is cheap: check whether `cardano-crypto-class` 2.6.0.0 already relaxes the ceiling. |
| `Q-002` prerelease pin | ✅ ruled 2026-08-25 | Decouple: migrate against 11.1.0 now, hold the pinned ref on a stable release, pin flip is its own final gated child. |
| stable `11.1.x` publication date | ❓ unknown | No date is known and none is inferable. The pin flip waits on it. This is rendered `unknown` rather than queued because nothing here can move it. |
| Dijkstra HF date vs stable `11.1.x` | ❓ unknown | If the fork lands first, shipping against a prerelease becomes a user-facing release-policy question for the **operator**. Standing instruction: carry the collision early, not late. |

Not a blocker but the most consequential open question: whether
`cardano-addresses` is in 11.1.0's forced closure at all. It was flagged from
issue titles and must be settled from the resolver — epic D1 answers it either
way, and the project owner relays that answer to M119.

## What changed since the last update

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
