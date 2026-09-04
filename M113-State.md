# M1 — Drop cardano-api — state

Outcome: no production library under `lib/` depends on `cardano-api`, verified
in the dependency closure, with transaction bytes and database compatibility
preserved.
Updated: 2026-09-04

Legend: ✅ done · 🟡 active/next · ⏳ queued · ⛔ blocked · ❓ unknown

## The criterion, measured — not asserted

Two counters, both re-measured at `master` = `803e376bae` on 2026-09-04.
These are the numbers the commissioned ratchet freezes as `MAX`.

| counter | instrument | value | first movement |
|---|---|---|---|
| closure — `lib/*/*.cabal` declaring `cardano-api` in `build-depends` | anchored `build-depends` entry, not an import line | **9** | unmoved since the milestone opened |
| deprecation suppressions — both spellings, over `*.hs` / `*.cabal` / `cabal.project*` | anchored pragma and anchored `ghc-options:` | **9** | **12 → 9**, by #5413 and #5420 |

The suppression counter moved for the first time this milestone. The closure
counter has not moved at all, which is the honest reading: the deprecation work
retires *warnings*, and only a package losing its `build-depends` edge moves the
outcome.

## Order of work — **order only, no schedule**

No unit in this milestone has an estimate. Nothing below has a bar width,
because a bar width would invent a schedule.

```mermaid
flowchart LR
  RA["🟡 closure ratchet<br/>drafted · MAX 9 and 9"]
  D["✅ #5411 / PR #5413<br/>merged 09-03"]
  S["✅ #5419 / PR #5420<br/>merged 09-04"]
  I5412["⏳ #5412 lib/integration<br/>lane parked, base master"]
  T["⏳ #5243 tx-layer"]
  A["⏳ #5288 script witness"]
  B["⏳ #5289 Shelley signing"]
  Z["⛔ #5290 final sweep<br/>fence 2 interlock"]
  PAR["⏳ parity suite restoration<br/>owed, unscheduled"]
  O(["outcome audit<br/>closure = documented residual"])
  Q["✅ #5241 SealedTx<br/>closed, not planned"]

  D --> S --> PAR
  D --> RA
  RA --> O
  I5412 --> O
  T --> A --> Z
  T --> B --> Z
  Z --> O
  PAR --> O
  Q -.closed.-> O
```

## Units

| unit | state | note |
|---|---|---|
| **closure ratchet** | 🟡 **COMMISSIONED, drafted** — `handoffs/TICKET-DRAFT-closure-ratchet-v2.md` | two counters in one gate, `MAX` 9 and 9, base `master`. Scoped **by form** (anchored pragma / anchored `ghc-options:`), not by file population, so prose in `specs/*.md` cannot trip it. Negative control is non-optional and CI-run |
| #5411 / PR **#5413** | ✅ **MERGED** 2026-09-03, merge commit `1fdc2d8b41` | `mkUnsignedTx` now returns `Write.Tx era`; both consumers read the ledger transaction directly |
| #5419 / PR **#5420** | ✅ **MERGED** 2026-09-04, merge commit `803e376bae` = current `master` | audit still **owed** — no auditor was ever seated on that campaign |
| #5412 `lib/integration` suppression | ⏳ **lane parked**, `base=master`, independent of everything | likely terminus named in advance: no ledger-native path for a legacy Alonzo body → escalate, do not design. Re-task decision below |
| **parity suite restoration** | ⏳ **owed, unscheduled** | `buildLegacyParityTx` still ends `in body`; the three populated script-witness cases compare a builder against itself and stay green either way |
| #5237 parent epic | ⏳ queued | unassigned |
| #5243 tx-layer | ⏳ queued | unassigned |
| #5288 script witness | ❓ **may already be done** | its implementation commit `088de979f0` is merged while the issue is open. Routed to the project owner, unresolved |
| #5289 Shelley signing | ⏳ queued | "follows #5285" is historical — #5285 is closed |
| #5241 SealedTx | ✅ **CLOSED** as not planned | ruling executed. `SealedTx` is already `EraValue Read.Tx` |
| #5290 final sweep | ⛔ blocked | fence 2 — needs a ruling naming M6's state. Also owns retiring `Gen.hs`'s suppression |

## Blockers, each with what unblocks it

| blocker | unblocked by |
|---|---|
| **ratchet ticket not yet filed** | project-owner review → operator review → a lane. Currently at step 1 |
| **#5420 audit owed** | a fresh auditor seated on that campaign; deferred to this desk |
| **fence 2** on `Cardano/Api/Extra.hs` | a project-owner ruling naming M6's state at that moment |
| **#5288 may be redundant** | the project owner resolving whether `088de979f0` closes it |
| **milestone artifact** | a project-level ruling — M1 produces no forkable executable |
| ~~pause with no written release~~ | **RESOLVED** — `RELEASE-2026-09-04T1249Z-wallet.md`, hash verified before acting |

## Standing rulings

- **M6 implements the five `Cardano/Api/Extra.hs` stubs; M1 deletes them later.**
  Settled; neither desk reopens it. Four of the five sit on live production call
  paths, so sequencing M6 behind M1 would ship a wallet that throws on Dijkstra.
- **The census denominator is not narrowed to exclude `Extra.hs`.** The count
  falls by deletion or implementation, never by agreement between two desks.
- **A ratchet row at a nonzero target must ratchet the named set, not a count.**
  At a target of 0 a count *is* a set; at any nonzero target a count admits
  substitution silently.
- **Scope by structure, not by pattern.** A pattern-based instrument pointed at a
  document that discusses its own subject will match the discussion. Both rows
  are anchored by form, which is why the growing `specs/` population is free.
- **An audit run to unblock is not the artifact of an audit run to decide.**
- **No comments, pings, or review requests.** Addressed to people; the operator's
  to send. Drafts go to `handoffs/`.
