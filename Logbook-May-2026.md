# Logbook — May 2026

> **Week of May 4** — The cardano-api removal effort reached a milestone: 47 of 75
> files migrated in one additive PR, followed immediately by full decommission of the
> SealedTx cardano-api surface across two clean-up PRs. The node runtime was bumped to
> 11.0.1 on Saturday. A productive end to a multi-month migration effort.

## Friday 8th

### Drop cardano-api milestone + SealedTx decommission (PV)

- Merged [feat: drop cardano-api dependency (additive migration, 47/75 files) #5236][5236]
- Merged [feat: decommission SealedTx cardano-api surface #5271][5271]
- Merged [feat: finish SealedTx cardano-api decommission #5272][5272]
- Merged [fix(release): smoke-test built artifacts before upload #5274][5274]

## Saturday 9th

### Node 11.0.1 runtime bump (PV)

- Merged [chore: bump cardano-node-runtime to 11.0.1 #5277][5277]

> **Week of May 11** — Stabilization after the node bump: the full dependency stack was
> upgraded to node 11.0.1, the release pipeline was fixed (manual publish, Latest
> pointer, Windows runner pins), and Mithril snapshot-backed restoration benchmarks
> landed so CI benchmark runs no longer need to sync from genesis.

## Monday 11th

### Node 11 dependency stack + release pipeline fixes (PV)

- Merged [chore: upgrade wallet dependency stack toward node 11.0.1 #5280][5280]
- Merged [fix(release): require manual publish, fix Latest pointer, pin Windows runners #5282][5282]
- Opened [Use Mithril snapshots for every restoration benchmark run #5279][5279]

## Tuesday 12th

### Mithril restoration benchmarks (PV)

- Merged [Use Mithril snapshots for every restoration benchmark run #5279][5279]
- Merged [ci: shorten memory benchmark temp root #5284][5284]

> **Week of May 18** — Ledger tx builder migration sprint: mint values now flow through
> ledger builders, signed transactions route through the ledger constructor, and
> script-witness support landed in Transaction.Ledger. The unsigned Shelley builder
> migration is opened and queued for next week.

## Monday 18th

### Ledger tx builder migration (PV)

Issue: [#5243][i5243], [#5285][i5285]

- Merged [Plumb mint values through ledger tx builders #5287][5287] — closed [#5243][i5243]
- Merged [Route signed tx through ledger constructor #5286][5286] — closed [#5285][i5285]

## Tuesday 19th

### Script-witness parity + unsigned Shelley builder (PV)

Issue: [#5288][i5288]

- Merged [feat(5288): script-witness support in Transaction.Ledger #5291][5291] — closed [#5288][i5288]
- Opened [cardano-api removal: migrate unsigned Shelley tx builder #5292][5292]

[5236]: https://github.com/cardano-foundation/cardano-wallet/pull/5236
[5271]: https://github.com/cardano-foundation/cardano-wallet/pull/5271
[5272]: https://github.com/cardano-foundation/cardano-wallet/pull/5272
[5274]: https://github.com/cardano-foundation/cardano-wallet/pull/5274
[5277]: https://github.com/cardano-foundation/cardano-wallet/pull/5277
[5279]: https://github.com/cardano-foundation/cardano-wallet/pull/5279
[5280]: https://github.com/cardano-foundation/cardano-wallet/pull/5280
[5282]: https://github.com/cardano-foundation/cardano-wallet/pull/5282
[5284]: https://github.com/cardano-foundation/cardano-wallet/pull/5284
[5286]: https://github.com/cardano-foundation/cardano-wallet/pull/5286
[5287]: https://github.com/cardano-foundation/cardano-wallet/pull/5287
[5291]: https://github.com/cardano-foundation/cardano-wallet/pull/5291
[5292]: https://github.com/cardano-foundation/cardano-wallet/pull/5292
[i5243]: https://github.com/cardano-foundation/cardano-wallet/issues/5243
[i5285]: https://github.com/cardano-foundation/cardano-wallet/issues/5285
[i5288]: https://github.com/cardano-foundation/cardano-wallet/issues/5288
