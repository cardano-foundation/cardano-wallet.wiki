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
    A["✅ intake + census<br/>done 2026-08-25"] --> B["✅ epic e-node-11.1.0<br/>dispatched pane %121"]
    B --> D0["🟡 D0 file epic issue<br/>URL owed to operator"]
    D0 --> D1["🟡 D1 compatibility +<br/>prerelease evidence"]
    D1 --> Q2["⛔ Q-002 prerelease pin<br/>ruling: project owner"]
    D1 --> Q1["⛔ Q-001 cardano-addresses<br/>ruling: project owner"]
    Q2 --> P["⏳ pin-set advance"]
    Q1 --> P
    A --> R["🟡 #5209 re-scope<br/>criterion cannot fail"]
    R --> S["⏳ Dijkstra implementation slices<br/>order not yet derivable"]
    P --> S
    S --> AU["⏳ outcome audit<br/>against published artifact"]
    AU --> C["⏳ milestone close"]
    ART["✅ artifact: nightly pre-release line<br/>graduates to Release vYYYY-MM-DD"] --> AU
```

Order only — no task here carries a duration estimate, so no bar has a width.

## Units

| unit | state | note |
|---|---|---|
| epic `e-node-11.1.0` | 🟡 | live in `wallet:5` pane `%121`, `START` 2026-08-25T10:15:26Z. Working D0 (file the epic issue — the operator asked for its URL by name) and D1 (compatibility + prerelease evidence). No pin change may be dispatched until Q-001/Q-002 are ruled. |
| #5209 Dijkstra era support | 🟡 | title stale (names a 10.6.2 bump the repo left behind) and acceptance criterion cannot fail; being re-cut |
| Dijkstra implementation slices | ❓ | not decomposable until upstream era-promotion facts are established |
| outcome audit | ⏳ | procedure not yet written; recorded so completion cannot be claimed by counting epics |

## Blockers

| blocker | blocks | what unblocks it |
|---|---|---|
| ⛔ `Q-002-prerelease-pin` — `cardano-node` 11.1.0 is `prerelease: true` (published 2026-08-21); the last stable is 11.0.1, which is what the repo pins today | any pin change | a project-owner ruling, on the epic owner's D1 evidence |
| ⛔ `Q-001-cardano-addresses-collision` — the bump is claimed by #5293 (ms #114), #5381 (ms #119, itself blocked waiting on the next node pin-set advance), and implicitly by this milestone | ordering of the pin-set advance | a project-owner ruling; lateral coordination with the M119 desk is forbidden |

## What changed since the last update

Epic owner dispatched: `wallet:5` pane `%121`, `START` 2026-08-25T10:15:26Z, brief
delivered and sha256-verified. Two escalations filed to the project owner
(`Q-001` cardano-addresses ownership, `Q-002` prerelease pin); both are hard
gates on any pin change and neither is answered.

First publication. Intake re-derived against `master` `346786a1`: the repo
pins node **11.0.1**, not 10.6.2; the real Dijkstra stub surface is **32**
`error` sites across 13 files plus one multi-line string plus **6** silently
`pending` era tests — not the 13 named in #5209 — and #5209's own acceptance
grep matches only 6 of them, so it can pass with the rest still live.
