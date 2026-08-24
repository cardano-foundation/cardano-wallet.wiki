State — Updated: 2026-08-24
Legend: ⏸ paused · ✅ done · 🟡 active/next · ⏳ queued · ⛔ blocked · ❓ unknown · 👤 external review

```mermaid
flowchart LR
  R["✅ Release v2026-08-21 SHIPPED<br/>(all 4 badge fixes aboard)"] --> Z["outcome audit"]
  A["✅ post-release automation COMPLETE<br/>#5387/PR #5384 merged 08-22<br/>#5385/PR #5386 merged 08-23"] --> Z
  subgraph s["S tickets — 3/4"]
    S3["✅ #5103 #5196 #5246"] --> S4["⛔ #5115 parked<br/>needs release from no-new-work order"]
  end
  subgraph burn["burn-down 6/27 — need 8 more"]
    Q1["🟡 #5326 shutdown drain<br/>PR #5388 draft · CI queued<br/>audited 2 rounds, accepted"] --> Q1b["👤 Pawel review after delivery"]
    Q1 --> Q2["⏳ #5334 #5146 → #5108 #5094"]
    Q2 --> Q3["⏳ #5252 → test-perf cluster → tail"]
  end
  X["⛔ #5381 cardano-addresses 4.0.8<br/>blocked on cardano-crypto-class ecosystem bump<br/>(crypton relaxation empirically disproven)"] --> Z
  D["⛔ operator decisions: #5330 · #5115 · mithril ancillary probe"] --> Z
  U["❓ #5350/PR #5363 — NOT this milestone<br/>project-direct lane, not counted here"]
  s --> Z
  burn --> Z
```

**Parked gap closed.** This desk was parked `2026-08-23T15:18:41Z` under
OMNIA-PAUSA-2026-08-23 and released `2026-08-24T09:3xZ` by operator release
relayed through the project owner. The gap in this record therefore has an end
as well as a beginning. The desk seat was rebuilt on a fresh context
(pane `%5355` → `%37`).

**Reconciliation of 2026-08-24 — re-derived, not restated.**

- **Nothing moved during the park.** Master head `346786a112` predates it; no
  issue or PR was updated inside the park window.
- **Burn-down 6/27 confirmed** by querying all 27 starting-set issues
  individually (#5063, #5103, #5196, #5246, #5325, #5341).
- **The GitHub milestone counter has self-healed** — stale at 0/0 on 08-02,
  now 8 closed / 2 open. M119 open membership is exactly {#5326, #5381}.
- **Three ledger entries were stale, two of them already wrong when written.**
  PR #5370 (merged 08-21) and #5387/PR #5384 (merged 08-22) were both still
  listed as pending operator decisions by a sweep written *after* they landed;
  #5385/PR #5386 merged 08-23 and is now the master head. The post-release
  automation line is **complete**, and the operator-decision list drops from
  five to three.
- **Queue membership ≠ milestone membership.** The queue comes from the
  reconstructed 27-item technical-debt set; #5334/#5108/#5094/#5330 live on
  `M3 — CI trust`, #5115 on `M5`, #5146 on no milestone. Filtering the queue by
  milestone 119 would silently drop four queued items.

**#5326 dispatched** to a codex ticket owner in `wallet:4` (`%40`), worktree
`/code/cardano-wallet-issue-5326`, base `346786a112`, seats
codex → grok → claude. Its acceptance criterion 2 is the ticket's centre of
gravity: the drain test must be *shown able to fail* against an implementation
that only clears the registry without awaiting finalizers.

**Two prospective hazards were found and closed before they became real**, both
of the same shape — an implicit ambient value resolving to the wrong target:
the child bound its pane identity from an *untargeted* `tmux display-message`
and got the operator's focused pane (`%38`, the #5350 lane); and its process cwd
is the shared master checkout, which holds an operator-protected untracked file.
Neither caused damage; both are now fenced and acknowledged.

GitHub milestone #113 "Drop cardano-api" is separate and out of scope.
Issue #5350 / PR #5363 is a project-direct lane, not an M119 child, and is
deliberately not counted in this milestone's state.

**Update 13:56Z — #5326 has a PR.** The lane ran a full OWNER campaign
(grok commit owner, two *fresh* claude auditors, submission 1 rejected on two
blocking findings, submission 2 accepted with `next_submission=forbidden`) and
pushed **PR #5388** (draft) at head `68c5457c46`: registry drain, `serveWallet`
lifecycle bracketing, a 283-line `RegistrySpec`, and a new 439-line
`ShutdownDrain` integration framework, plus the spec/plan/tasks record.
CI: 5 Build Gates queued, none failed, review required.

**Not yet accepted, and one question is open.** The lane failed its own final
ticket gate twice, classified both as local-cluster *startup* environment
(`no-process-holds-node-socket`, with unit 10/0 and proof-prechecks 2/0
passing), exhausted its build budget, and pushed with `remote_CI_required=true`.
That classification is plausible but unverified. Acceptance will require the
gate evidence read directly, and — the substantive one — proof that acceptance
criterion 4 is actually exercised *somewhere*: if the new shutdown-drain
integration test runs neither in the local gate nor in the CI matrix, criterion 4
is a check that cannot fail, and the ticket is not delivered however green the
badges look. This desk misclassified a real failure as a flake on 2026-08-18;
the label is not being taken on trust a second time.

---

## ⏸ PARKED — 2026-08-24 ~13:59Z

**The desk is parked on operator instruction** ("pause the work on this
session"), relayed via the wallet session owner. This page is refreshed *before*
the park is logged, so the public record does not show a working day while
nobody is at the desk.

- **In flight at the moment of the stop:** PR #5388's CI — 5 Build Gates queued,
  none failed — at head `68c5457c46`. It was **deliberately not cancelled**:
  it is remote and already running, and cancelling would be a mutation. It will
  finish unattended and nobody will act on the result until release.
- **Everything else is idle.** The #5326 ticket owner (`%40`) parked at a
  read-only boundary and confirmed no mutations after the park. Its own children
  — grok commit owner `%88` and both claude auditors `%93`/`%101` — had already
  completed and closed, so no grandchild is live. This desk holds no cron, no
  watcher, no poller, no background monitor.
- **What releases it:** a resume pointer from this desk's project owner. Nothing
  else. The #5326 lane resumes only on a note from this desk.
- **Not touched:** the project-direct #5350 / PR #5363 lane, which is not this
  milestone's and was excluded throughout.

**Carried into resume, unchanged:** #5326 is *not accepted*. The two
`final-ticket-gate` failures classified as local-cluster startup environment
remain unverified, and acceptance still requires proof that criterion 4 is
exercised somewhere real. Parking does not launder that question.
