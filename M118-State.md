# M6 — Dijkstra HF readiness (#118) — state

Updated: 2026-08-25

Outcome: the wallet fully supports the Dijkstra era before the mainnet hard
fork — no error stubs, no silently-skipped era tests.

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
    Q2["✅ Q-002 RULED 2026-08-25<br/>decouple: migrate now, hold the pin"] --> M["⏳ Arc 2: 11.1.0 pin-set advance<br/>3 children, pinned ref stays stable<br/>awaiting minimal-advance ruling"]
    D1 --> CLO["✅ closure settled from the resolver:<br/>cardano-addresses NOT in it;<br/>crypto-class + consensus majors ARE"]
    CLO --> REL["🟡 project owner relays to M119:<br/>#5381 blocked-on reason is WRONG —<br/>real blocker is CHaP index-state date"]
    CLO --> W["🟡 Q-004 minimal-advance waiver<br/>recorded acceptance, due before Arc 2"]
    W --> M
    S --> M2["❓ does Arc 1 close enough that<br/>Arc 2 is unnecessary for the outcome?"]
    M2 --> M
    D1 --> M
    A --> R["🟡 #5209 re-scope — criterion cannot fail<br/>re-cut is binding, built from the census script"]
    R --> S["🟡 Arc 1: stub elimination on the CURRENT pin<br/>6 children, unblocked now, zero blast radius"]
    D0 --> S
    CK["🟡 commissioned check<br/>pinned-ref-must-be-stable<br/>prove RED before trusting it"] --> P
    STB["❓ stable 11.1.x published<br/>no date known"] --> P["⏳ pin flip<br/>its own final gated child"]
    S --> AU["⏳ outcome audit against the<br/>published artifact, not the source tree"]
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
| `Q-001` cardano-addresses ownership | ✅ ruled 2026-08-25 | No three-way collision — #5293 is superseded by #5381 and its closeout went to M119. M6 advances the pin-set first; #5381 consumes it, forced by #5381's own acceptance criterion 5. |
| `Q-002` prerelease pin | ✅ ruled 2026-08-25 | Decouple: migrate against 11.1.0 now, hold the pinned ref on a stable release, pin flip is its own final gated child. |
| stable `11.1.x` publication date | ❓ unknown | No date is known and none is inferable. The pin flip waits on it. This is rendered `unknown` rather than queued because nothing here can move it. |
| Dijkstra HF date vs stable `11.1.x` | ❓ unknown | If the fork lands first, shipping against a prerelease becomes a user-facing release-policy question for the **operator**. Standing instruction: carry the collision early, not late. |

Not a blocker but the most consequential open question: whether
`cardano-addresses` is in 11.1.0's forced closure at all. It was flagged from
issue titles and must be settled from the resolver — epic D1 answers it either
way, and the project owner relays that answer to M119.

## What changed since the last update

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
