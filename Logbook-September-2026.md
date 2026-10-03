## Tuesday 1st

### Node 11.1.0 dependency bump (PV)

Issue: [#5397][i5397]

[#5399][5399] merged, moving the whole Haskell dependency pin set to cardano-node 11.1.0. Two regressions found on the way were fixed first: local-cluster node log sinks are preserved again, and migration annotation pass-through was restored.

### Shelley spec deprecations (PV)

Issue: [#5419][i5419]

Started retiring the cardano-api deprecations in the Shelley transaction spec modules, beginning with the transaction and ledger-transaction specs, with the spec, plan and task ledger written alongside.

## Wednesday 2nd

### balanceTx witness proofs (PV)

Tests guarding the ledger-native transaction body change in [#5413][5413]: failing proofs that balanceTx preserves the witness set, then coverage of the witness-set boundary with the round-trip oracle restored, and an independent preservation proof so the check does not rely on the code it checks.

## Thursday 3rd

### cardano-api removal: ledger-native transaction bodies (PV)

Issue: [#5411][i5411]

[#5413][5413] merged. Deprecated cardano-api reads of transaction bodies are replaced by reads straight from the ledger types, the first concrete step of Milestone M1 (drop cardano-api, [#5237][i5237]).

## Friday 4th

### Stub census and cardano-api closure ratchets (PV)

Issues: [#5406][i5406], [#5423][i5423]

[#5407][5407] merged: the Dijkstra stub count is now enforced on every PR, tightened first to the count it actually measures. The next ratchet, over the cardano-api closure and its deprecation suppressions, was specified and implemented with a negative control and two rounds of audit fixes, and a first PR for it ([#5424][5424]) was opened and then closed in favour of a reworked version. [#5420][5420] merged too, retiring the cardano-api deprecations in the Shelley transaction spec modules after the shared spec helpers were extracted into one module and the equality helper was made to fail when it has nothing to compare.

> **Week of Sep 7** — Dijkstra era support starts in earnest. The ratchet controls are made falsifiable, and three Dijkstra PRs follow: an unnecessary era split in `mkLedgerTx` is deleted, the five per-era converter stubs are closed, and native scripts get a single conversion shared by both read sites. Each fix is preceded by an executable failing proof, and a test oracle for script-witness parity is queued for repair.

## Monday 7th

### Closure ratchet controls (PV)

Issue: [#5425][i5425]

[#5426][5426] merged, superseding the first attempt: the ratchet's own controls are bound to observable consequences, so they fail when the instrument is broken rather than when the source text changes.

### Dijkstra mkLedgerTx and converter stubs (PV)

Issues: [#5422][i5422], [#5429][i5429], [#5431][i5431]

[#5428][5428] merged on the same day: the Dijkstra era must exercise `mkLedgerTx`, and the era split there turned out to be spurious, so it was deleted; six similar suspected sites were swept and recorded. The mandates for the next two Dijkstra tickets were written: closing the five per-era converter stubs, and one native script conversion for both read sites, with a failing proof for the latter.

## Tuesday 8th

### Script-witness parity oracle (PV)

Opened [#5434][5434]: a test that could not fail because its fixtures were indistinguishable gets a falsifiable script-witness parity oracle.

## Friday 11th

### Dijkstra converter stubs (PV)

[#5430][5430] merged: output and block-producer conversion now support the Dijkstra era, closing five stubs from the census.

## Saturday 12th

### Dijkstra native scripts (PV)

[#5432][5432] merged: Dijkstra native scripts go through the shared conversion at both read sites, the guard-script case settled and the census target corrected.

> **Week of Sep 14** — Node 11.1.1 arrives and the pin set follows within a day. A Dijkstra detail surfaces during the bump, the stake unregistration certificate, and a release publishing defect is recorded. The following day a further bump to 11.1.2 is started but blocked by an upstream ledger defect.

## Tuesday 15th

### Node 11.1.1 dependency bump (PV)

Issue: [#5436][i5436]

Started moving the pin set to cardano-node 11.1.1: the cardano-ledger-read pin set and the ecosystem changelog from 11.1.0 to 11.1.1. The Dijkstra stake unregistration certificate is now generated explicitly.

## Wednesday 16th

### Release publishing (PV)

[#5435][5435] merged, advancing the pin set to cardano-node 11.1.1. A release publishing defect was filed ([#5439][i5439]): publishing breaks when the release payload carries a placeholder tag, with [#5440][5440] opened to make the publish side effects survive it. The earlier warning against releasing on node 11.1.0 was closed as superseded by 11.1.1.

## Thursday 17th

### Node 11.1.2 dependency bump (PV)

Opened [#5444][5444] to advance to cardano-node 11.1.2; blocked by a nested-script defect in cardano-ledger-allegra 1.10.1.0, tracked in [#5443][i5443].

> **Week of Sep 21** — Dijkstra delegation, voting and certificate stubs are taken on as the next block of the census.

## Monday 21st

### Dijkstra delegation, voting and certificate stubs (PV)

Issue: [#5457][i5457]

Opened [#5458][5458] to close the five delegation, voting and certificate stubs, a further step toward the zero-stub target of [#5209][i5209].

> **Week of Sep 28** — Attention shifts to the dApp transaction path. A CI rule accepting "Part of" and "Towards" issue references merges, the exact-output decoder pin lands, and a PR capturing exact transaction snapshots is opened, with the durable submission journal to be specified in Lean before any database work.

## Tuesday 29th

### dApp transaction snapshots (PV)

[#5459][5459] merged, so PR bodies may reference an issue with "Part of" or "Towards" instead of a closing keyword. The exact-output decoder pin was merged, and [#5460][5460] opened to capture exact transaction snapshots in the wallet.

[5399]: https://github.com/cardano-foundation/cardano-wallet/pull/5399
[5407]: https://github.com/cardano-foundation/cardano-wallet/pull/5407
[5413]: https://github.com/cardano-foundation/cardano-wallet/pull/5413
[5420]: https://github.com/cardano-foundation/cardano-wallet/pull/5420
[5424]: https://github.com/cardano-foundation/cardano-wallet/pull/5424
[5426]: https://github.com/cardano-foundation/cardano-wallet/pull/5426
[5428]: https://github.com/cardano-foundation/cardano-wallet/pull/5428
[5430]: https://github.com/cardano-foundation/cardano-wallet/pull/5430
[5432]: https://github.com/cardano-foundation/cardano-wallet/pull/5432
[5434]: https://github.com/cardano-foundation/cardano-wallet/pull/5434
[5435]: https://github.com/cardano-foundation/cardano-wallet/pull/5435
[5440]: https://github.com/cardano-foundation/cardano-wallet/pull/5440
[5444]: https://github.com/cardano-foundation/cardano-wallet/pull/5444
[5458]: https://github.com/cardano-foundation/cardano-wallet/pull/5458
[5459]: https://github.com/cardano-foundation/cardano-wallet/pull/5459
[5460]: https://github.com/cardano-foundation/cardano-wallet/pull/5460
[i5209]: https://github.com/cardano-foundation/cardano-wallet/issues/5209
[i5237]: https://github.com/cardano-foundation/cardano-wallet/issues/5237
[i5397]: https://github.com/cardano-foundation/cardano-wallet/issues/5397
[i5406]: https://github.com/cardano-foundation/cardano-wallet/issues/5406
[i5411]: https://github.com/cardano-foundation/cardano-wallet/issues/5411
[i5419]: https://github.com/cardano-foundation/cardano-wallet/issues/5419
[i5422]: https://github.com/cardano-foundation/cardano-wallet/issues/5422
[i5423]: https://github.com/cardano-foundation/cardano-wallet/issues/5423
[i5425]: https://github.com/cardano-foundation/cardano-wallet/issues/5425
[i5429]: https://github.com/cardano-foundation/cardano-wallet/issues/5429
[i5431]: https://github.com/cardano-foundation/cardano-wallet/issues/5431
[i5436]: https://github.com/cardano-foundation/cardano-wallet/issues/5436
[i5439]: https://github.com/cardano-foundation/cardano-wallet/issues/5439
[i5443]: https://github.com/cardano-foundation/cardano-wallet/issues/5443
[i5457]: https://github.com/cardano-foundation/cardano-wallet/issues/5457
