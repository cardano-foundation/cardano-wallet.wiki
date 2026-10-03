> **Week of Aug 3** — Cleanup and correctness week. Monday opens a fix for a developer-only Cabal
> test recipe that named a non-local `source-repository-package` suite and could never run it;
> Tuesday merges that fix alongside the certificate-aware `depositReturned` correction, opens a
> PR-body issue-closing-keyword CI gate, opens an Agda-specified fix for re-delegating to a
> previously used DRep, opens a draft aligning `ProtocolParameters` size fields with the ledger's
> types, and picks up a DRep-endpoint test-coverage commit on a colleague's in-flight PR.
> Wednesday closes the issue-closing-keyword gate and lands the Byron `RndState` reseed opened the
> prior week.

## Monday 3rd

### Local Cabal test recipes (PV)

Issue: [#5358][i5358]

- Opened [Keep focused Cabal test recipes limited to local test suites #5361][5361] — Issue [#5358][i5358] — `just unit-tests-cabal-match "Store"` named `cardano-balance-tx:unit`, a non-local `source-repository-package` suite Cabal cannot test, so the whole invocation failed before running anything; add a derived detector plus drop the one non-local target

## Tuesday 4th

### Local Cabal test recipes (PV)

- Merged [Keep focused Cabal test recipes limited to local test suites #5361][5361] — Issue [#5358][i5358]

### depositReturned heuristic (PV)

- Merged [fix: make depositReturned certificate-aware instead of a numeric heuristic #5345][5345] — Issue [#5325][i5325]

### PR issue-closing validation (PV)

Issue: [#5359][i5359]

- Opened [fix(ci): require GitHub issue closing keywords in PR bodies #5362][5362] — Issue [#5359][i5359] — validate PR bodies against all nine GitHub closing-keyword forms, reading the event payload strictly as data, so issue-backed work actually closes its issue on merge

### Re-delegating to a previously used DRep (PV)

Issue: [#5350][i5350]

- Opened [fix(wallet): allow re-delegating to previously used DRep #5363][5363] — Issue [#5350][i5350] — compare a requested DRep against the wallet's effective delegation status instead of full history; the model is specified in Agda with every named law mirrored by an independently-oracled QuickCheck property

### ProtocolParameters size fields (PV)

- Opened (draft) [chore: align ProtocolParameters size fields with ledger types #5364][5364] — Issue [#5252][i5252] — align maximum-value-size and minimum-collateral-percentage domains with cardano-ledger 1.19 while keeping network-parameter JSON and the wallet database unchanged

## Wednesday 5th

### PR issue-closing validation (PV)

- Merged [fix(ci): require GitHub issue closing keywords in PR bodies #5362][5362] — Issue [#5359][i5359]

### Byron RndState reseed (PV)

- Merged [fix: reseed Byron RndState.gen from CSPRNG on checkpoint load #5343][5343] — Issue [#5303][i5303]

## Friday 14th

### DRep registry endpoints (PV)

- Merged [feat: add GET /v2/dreps, /v2/dreps/suggested, and GET /v2/dreps/{drepId} endpoints #5360][5360] — Issue [#5367][i5367] — expose DRep registry data through `GET /v2/dreps`, `/v2/dreps/suggested`, and `/v2/dreps/{drepId}` so Daedalus can replace `cardano-cli` subprocess calls with wallet REST calls; PV added a DRep-endpoint test-coverage commit to the branch

> **Week of Aug 10** — Quiet week; the only paolino-authored PR activity is Friday's merge of the
> DRep registry endpoints, closing out that feature.

> **Week of Aug 17** — CI and platform-reliability week, entirely fixes and hardening, no new
> features. Monday through Wednesday clear a run of Windows-specific flakes — a byte/char
> mismatch in a test timeout reader, a benchmarks compile break invisible to required CI, an
> environment-variable case-collision property, and a broken Speckit branch-prefix check for a
> colleague — then restore Mithril mainnet ledger-snapshot conversion after a backend mismatch
> forced full genesis replays. Friday through Sunday shift to Byron-wallet correctness (verifying
> derived keys reproduce their address before signing) and release-process automation, after one
> PR opened against the wrong ticket is closed within minutes.

## Monday 17th

### Windows test flake (PV)

Issue: [#5373][i5373]

- Opened [fix: read waitForTimeoutLine capture as bytes, not chars #5374][5374] — Issue [#5373][i5373] — `hGetChar`'s CRLF translation on Windows text-mode handles overstated the achievable character count, running the read past EOF; read exactly `size` bytes instead

## Tuesday 18th

### Windows test flake (PV)

- Merged [fix: read waitForTimeoutLine capture as bytes, not chars #5374][5374] — Issue [#5373][i5373]

### Benchmarks build gate (PV)

- Merged [fix: cardano-wallet-benchmarks compile break + gate benchmarks in CI #5376][5376] — Issue [#5375][i5375] — restore the `ipfsGatewayUrl` argument `latency-bench.hs`'s `serveWallet` call was missing, and add `.#ci.benchmarks.all` to the required Build Gate so this class of break can't go unnoticed again

### Windows env-var case collisions (PV)

- Merged [Fix Windows environment-variable case collisions in prop_hspecMain #5378][5378] — Issue [#5377][i5377] — compare generated environment-variable names case-insensitively, matching Windows' case-insensitive-but-preserving semantics

### Speckit branch-prefix widening (PV)

- Merged [Accept spec prefixes wider than three digits #5372][5372] — Issue [#5371][i5371] — widen `check-prerequisites.sh`'s branch/spec-prefix pattern from exactly three digits to three–six, unblocking this repository's own issue-numbered specs (Crypto2099; PV merged)

## Wednesday 19th

### Mithril ledger snapshot (PV)

- Merged [fix: restore Mithril ledger snapshot #5380][5380] — Issue [#5379][i5379] — wire the existing LMDB converter into the mainnet Mithril download path; the node had rejected the unconverted snapshot with `MetadataBackendMismatch` and fallen back to a full genesis replay

## Friday 21st

### Byron random-address signing (PV)

- Merged [Verify Byron derived keys reproduce the address before signing #5370][5370] — Issue [#5368][i5368] — `isOwned` now rebuilds the address from each derived candidate key before trusting it, covering legacy accounts whose recorded derivation index predates hardened-index generation (Crypto2099; PV merged)

## Saturday 22nd

### cardano-addresses bump (PV)

- Opened [Bump cardano-addresses to 4.0.8 #5383][5383] — Issue [#5381][i5381]
- Closed [#5383][i5381] — opened against the wrong ticket; closed within three minutes

### Release merge-back (PV)

- Merged [chore(release): merge back release-candidate/v2026-08-21 version bumps #5384][5384] — Issue [#5387][i5387]

## Sunday 23rd

### Automatic release merge-back PRs (PV)

Issue: [#5385][i5385]

- Merged [Create release merge-back PR automatically after publication #5386][5386] — Issue [#5385][i5385] — the merge-back PR itself is now opened automatically after a stable release publishes, reusing open or merged PRs on retry and refusing to duplicate a closed one, skipped for prereleases

> **Week of Aug 24** — Node 11.1.0 week. The abandoned `iohk-monitoring` stack is replaced by direct `contra-tracer` use because node 11.1.0 needs a newer tracer than the old stack allows, which unblocks the dependency pin bump across the sublibraries. In parallel a graceful shutdown for the wallet database workers and a DRep re-delegation fix merge, and the Dijkstra stub count becomes a CI ratchet. The week closes by starting the cardano-api removal from the transaction-body side.

## Monday 24th

### Graceful wallet worker shutdown (PV)

Issue: [#5326][i5326]

- Opened [Gracefully drain wallet database workers on shutdown #5388][5388] — Issue [#5326][i5326] — bracket all four wallet API-layer registries in `serveWallet` and await an idempotent worker-finalizer drain before shutdown

## Tuesday 25th

### Re-delegating to a previously used DRep (PV)

- Merged [fix(wallet): allow re-delegating to previously used DRep #5363][5363] — Issue [#5350][i5350]

### Graceful wallet worker shutdown (PV)

- Merged [Gracefully drain wallet database workers on shutdown #5388][5388] — Issue [#5326][i5326]

### Node 11.1.0 dependency bump (PV)

Issue: [#5397][i5397]

- Opened [Bump cardano-ledger-read and cardano-balance-transaction source-repository-package pins #5399][5399] — Issue [#5397][i5397] — advance the Haskell dependency pin set to match cardano-node 11.1.0 across 28 sublibraries in topological order; based on PR [#5402][5402] landing first, since node 11.1.0 needs `contra-tracer 0.2.1.1` and the legacy `iohk-monitoring` stack caps below `0.2`

## Wednesday 26th

### Drop iohk-monitoring (PV)

Issue: [#5401][i5401]

- Opened [Drop iohk-monitoring: use contra-tracer directly #5402][5402] — Issue [#5401][i5401] — retire the abandoned `iohk-monitoring-framework` fork, wallet's last consumer, behind a new wallet-owned `cardano-wallet-tracing` package serving EKG/Prometheus directly; unblocks PR [#5399][5399]

## Thursday 27th

### Dijkstra stub census ratchet (PV)

Issue: [#5406][i5406]

- Opened (draft) [CI: enforce the Dijkstra stub census ratchet on every PR #5407][5407] — Issue [#5406][i5406] — land the Dijkstra `error`/`pendingWith` stub count as an executable CI ratchet; `MAX=44` today, green now, red on the 45th stub, terminal `MAX=0` is [#5209][i5209]'s acceptance criterion

## Friday 28th

### cardano-api removal: ledger-native transaction bodies (PV)

Issue: [#5411][i5411]

Planning for the next step of the cardano-api removal: reading transaction-body fields from the ledger instead of cardano-api. The mandate was written with the base commit, the census of deprecation suppressions and the open question of where the cardano-api boundary should sit, then frozen once that boundary was ruled on. It is stacked on the node 11.1.0 bump and the contra-tracer change, as [#5413][5413], opened as a draft, part of [#5237][i5237].

## Saturday 29th

### cardano-api removal: ledger-native transaction bodies (PV)

Transaction-body field reads (inputs, outputs, fees, validity and the like) in the code covered by [#5413][5413] now go through the ledger types rather than cardano-api accessors, which is what the deprecation suppressions were hiding.

## Sunday 30th

### cardano-api removal: explicit imports (PV)

The remaining `Cardano.Api` qualified imports in the touched modules were given explicit import lists, so the exact cardano-api surface still in use is now visible per module.

> **Week of Aug 31** — Node 11.1.0 lands and the cardano-api removal makes its first real progress. The tracing rewrite and the dependency pin bump merge, then the work moves to ledger-native transaction bodies, with extra balanceTx proofs written first to guard the change, followed by the Shelley spec modules. The week ends with two CI ratchets: one counting Dijkstra stubs, one watching the cardano-api closure and its deprecation suppressions. A release against node 11.1.0 is recorded as unsafe until an upstream genesis-configuration break is fixed.

## Monday 31st


### Drop iohk-monitoring (PV)

Issue: [#5401][i5401]

The wallet no longer depends on the abandoned `iohk-monitoring-framework`. [#5402][5402] merged after three follow-up fixes: partial monitoring acquisition is rolled back on failure, Prometheus bind failures are surfaced instead of swallowed, and bracket timings are serialised. Two follow-up issues were filed for what remains: a per-invocation timing bracket in place of the single-slot one, and the node 11.1.0 genesis-configuration field break that makes a release against that node unsafe until the upstream fix arrives.


[5343]: https://github.com/cardano-foundation/cardano-wallet/pull/5343
[5345]: https://github.com/cardano-foundation/cardano-wallet/pull/5345
[5360]: https://github.com/cardano-foundation/cardano-wallet/pull/5360
[5361]: https://github.com/cardano-foundation/cardano-wallet/pull/5361
[5362]: https://github.com/cardano-foundation/cardano-wallet/pull/5362
[5363]: https://github.com/cardano-foundation/cardano-wallet/pull/5363
[5364]: https://github.com/cardano-foundation/cardano-wallet/pull/5364
[5370]: https://github.com/cardano-foundation/cardano-wallet/pull/5370
[5372]: https://github.com/cardano-foundation/cardano-wallet/pull/5372
[5374]: https://github.com/cardano-foundation/cardano-wallet/pull/5374
[5376]: https://github.com/cardano-foundation/cardano-wallet/pull/5376
[5378]: https://github.com/cardano-foundation/cardano-wallet/pull/5378
[5380]: https://github.com/cardano-foundation/cardano-wallet/pull/5380
[5383]: https://github.com/cardano-foundation/cardano-wallet/pull/5383
[5384]: https://github.com/cardano-foundation/cardano-wallet/pull/5384
[5386]: https://github.com/cardano-foundation/cardano-wallet/pull/5386
[5388]: https://github.com/cardano-foundation/cardano-wallet/pull/5388
[5399]: https://github.com/cardano-foundation/cardano-wallet/pull/5399
[5402]: https://github.com/cardano-foundation/cardano-wallet/pull/5402
[5407]: https://github.com/cardano-foundation/cardano-wallet/pull/5407
[5413]: https://github.com/cardano-foundation/cardano-wallet/pull/5413
[i5237]: https://github.com/cardano-foundation/cardano-wallet/issues/5237
[i5252]: https://github.com/cardano-foundation/cardano-wallet/issues/5252
[i5303]: https://github.com/cardano-foundation/cardano-wallet/issues/5303
[i5325]: https://github.com/cardano-foundation/cardano-wallet/issues/5325
[i5326]: https://github.com/cardano-foundation/cardano-wallet/issues/5326
[i5350]: https://github.com/cardano-foundation/cardano-wallet/issues/5350
[i5358]: https://github.com/cardano-foundation/cardano-wallet/issues/5358
[i5359]: https://github.com/cardano-foundation/cardano-wallet/issues/5359
[i5367]: https://github.com/cardano-foundation/cardano-wallet/issues/5367
[i5368]: https://github.com/cardano-foundation/cardano-wallet/issues/5368
[i5371]: https://github.com/cardano-foundation/cardano-wallet/issues/5371
[i5373]: https://github.com/cardano-foundation/cardano-wallet/issues/5373
[i5375]: https://github.com/cardano-foundation/cardano-wallet/issues/5375
[i5377]: https://github.com/cardano-foundation/cardano-wallet/issues/5377
[i5379]: https://github.com/cardano-foundation/cardano-wallet/issues/5379
[i5381]: https://github.com/cardano-foundation/cardano-wallet/issues/5381
[i5385]: https://github.com/cardano-foundation/cardano-wallet/issues/5385
[i5387]: https://github.com/cardano-foundation/cardano-wallet/issues/5387
[i5397]: https://github.com/cardano-foundation/cardano-wallet/issues/5397
[i5401]: https://github.com/cardano-foundation/cardano-wallet/issues/5401
[i5406]: https://github.com/cardano-foundation/cardano-wallet/issues/5406
[i5209]: https://github.com/cardano-foundation/cardano-wallet/issues/5209
[i5411]: https://github.com/cardano-foundation/cardano-wallet/issues/5411
