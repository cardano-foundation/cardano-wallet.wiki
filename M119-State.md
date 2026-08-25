State — Updated: 2026-08-25
Legend: ⏸ paused · ✅ done · 🟡 active/next · ⏳ queued · ⛔ blocked · ❓ unknown · 👤 external review

```mermaid
flowchart LR
  R["✅ Release v2026-08-21 shipped"] --> Z["outcome audit"]
  subgraph burn["burn-down 7/27 — need 7 more"]
    Q1["✅ #5326 MERGED 10:59Z<br/>drain on master · criterion 4 met"] --> Q1b["⛔ Pawel review NEVER GIVEN<br/>merged with 0 reviews"]
    Q2["⏸ #5334 #5146 #5108 #5094<br/>queued, NOT dispatched"]
  end
  subgraph epic["⏸ epic #5389 Agda→Lean — filed, NOT dispatched"]
    E1["#5390 Lean gate at parity"] --> E2["#5391 delegation"]
    E1 --> E3["#5392 read primitives"]
    E3 --> E4["#5393 rest of read model"]
    E2 --> E5["#5394 remove Agda"]
    E4 --> E5
  end
  X["⛔ #5381 — 2 blockers<br/>ceiling solved by ccc 2.6.0.0<br/>pin-set question owned by M6"] --> Z
  D["⛔ decisions: #5330 · #5115 · mithril ancillary probe"] --> Z
  burn --> Z
  epic --> Z
```

## ⏸ MILESTONE PARKED — 2026-08-25, operator instruction

Refreshed **before** `PARKED` was logged, per this desk's role contract.

**Nothing is in flight.** The desk holds no loop, cron, watcher, or monitor —
none was ever armed. No lane is running: the `%40` lane's pane and its window are
gone, and `%38`/`%39` (the separate #5350 lane) have also closed. Only the
session owner and this desk remain in the `wallet` session.

**What releases it:** a written RELEASE naming this pause. Silence is not
authority.

## ✅ #5326 delivered and merged

PR #5388 merged **10:59:45Z** as a true merge commit `0a7332482c`, parents
`ab51934b7b` + the exact audited head `df1cdf6dc6` — the audited tree landed
unrewritten, no rebase, no squash. Issue #5326 closed COMPLETED. Burn-down
**6/27 → 7/27**.

Criterion 4 was verified by this desk on the exact merged head before it landed:
`shutdown drain acquired=2 closed=2 … sigterm=True`, `SIGTERM drain observes two
wallet close callbacks ✔ (22305ms)`, `1055 examples, 0 failures`. The drain is
confirmed present on `master` — `Registry.hs`, `ShutdownDrain.hs`, wired into
`Run.hs` — checked with a positive control first, per the standing rule.

## ⛔ Two residuals that a pause must not bury

**1. The required external review never happened.** #5326's body states:
*"Required reviewer: Pawel … the ticket must remain open for Pawel's review of
the exact accepted PR head."* PR #5388 merged with **zero reviews** and
`reviewDecision=REVIEW_REQUIRED`, and the merge auto-closed the issue via its
closing keyword. This change alters production shutdown and wallet-worker
lifecycle semantics — which is precisely why the ticket demanded external
review. The code is sound on the evidence gathered here, but *the ticket's own
review gate was bypassed*, and the issue being green is not the same as that gate
having been satisfied. Flagged for the operator; not this desk's to reverse.

**2. The lane never logged a terminal event.** `%40`'s last entry is
`AWAITING-EXTERNAL-REVIEW` at 10:53:23Z; its pane and window were closed by
something other than this desk, with no `COMPLETE`. Acceptance was therefore
performed by this desk from durable artifacts rather than from the lane's own
terminal claim. Its runtime root is preserved and archived, not deleted.

## Everything else is stopped where it stood

- **#5334 / #5146 / #5108 / #5094** — queued, never dispatched.
- **Epic #5389** (children #5390–#5394) — filed, never dispatched. Carries the
  two findings this desk derived: the Agda gate is *proven able to fail* per law,
  so the migration is "a check that proves it can fail" → "a check that has never
  run"; and #5390 founds a Lean gate from zero and must reach parity.
- **#5381** — parked, two blockers recorded publicly with the version evidence.
  The crypton ceiling is solved upstream by `cardano-crypto-class 2.6.0.0`
  (`^>=1.1`, CHaP 2026-07-27); what remains is an in-repo pin-set question owned
  by M6, since neither the current pin (2.3.3.0) nor node 11.1.0 (2.5.0.0)
  delivers it.
- **Open operator decisions:** #5330, #5115, the mithril ancillary probe.
