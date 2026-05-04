# Logbook — April 2026

## Wednesday 1st

### Release verification and CI (PV)

Issue: [#5223][i5223], [#5224][i5224]

- Merged [ci: add verify-release-assets workflow #5221][5221]
- Merged [ci: migrate Windows to GitHub-hosted runners #5222][5222]
- Opened [#5218][i5218] — Update haskell.nix and hackage.nix flake inputs
- Opened [#5219][i5219] — Update iohk-nix flake input from personal branch to main
- Opened [#5220][i5220] — Update mithril flake input from hotfix branch
- Opened [#5223][i5223] — Release pipeline ships untested binaries
- Opened [#5224][i5224] — Windows runner unreachable

## Thursday 2nd

### Flake inputs refresh (PV)

Issue: [#5218][i5218], [#5219][i5219], [#5220][i5220]

- Merged [Update stale flake inputs and bump ruby 3.1 to 3.3 #5225][5225]
- Closed [#5218][i5218], [#5219][i5219], [#5220][i5220]

### Release process fixes (PV)

- Merged [Fix release script idempotency and bump all workflow actions #5226][5226]
- Merged [Merge release-candidate/v2026-03-31 back to master #5231][5231]

### Housekeeping (PV)

- Closed [#5207][i5207] — don't cross-compile Windows in Attic Cache on every PR
- Closed [#5213][i5213] — Port cardano-ledger-read extraction to node-10.6.2
- Closed [#5215][i5215] — cardano-ledger-read blockers before node-10.6.2 merge
- Closed [#5224][i5224] — Windows runner unreachable

## Friday 3rd

### Node 10.6.3 bump (PV)

Issue: [#5230][i5230]

- Merged [Bump cardano-node to 10.6.3 #5232][5232]
- Closed [#5230][i5230]

### Release pipeline (PV)

Issue: [#5223][i5223]

- Merged [Fix release pipeline: upload bug and add artifact verification #5229][5229]
- Closed [#5223][i5223]
- Opened [#5233][i5233] — Refactor release process: tag on master, eliminate RC branches

### Cabal cleanup (PV)

Issue: [#5177][i5177]

- Merged [Remove version bounds from cardano-wallet-read.cabal #5228][5228]
- Closed [#5177][i5177]

### Documentation (PV)

- Merged [docs: update runners README with actual config #5189][5189]

## Sunday 5th

### Speckit + drop-cardano-api spec (PV)

Initialised spec-driven development with GitHub Spec Kit [#5235][5235]. Started the
**drop-cardano-api** spec — wallet still depends on cardano-api as a thick adapter, and the
plan is to replace it with direct ledger access. Spec accounts for the
cardano-balance-transaction extraction landed earlier and treats balance-tx as a transitive
dependency.

## Friday 10th

### TLS cert refresh + balance-tx pin (PV)

TLS test certificates expired — regenerated. Bumped the cardano-balance-transaction pin to
`964e8a2` (the version that landed the cardano-api removal).

## Wednesday 15th

### Mithril + balance-tx + node 10.7.0 (PV)

Three coordinated bumps. Mithril client `2543.1-hotfix` → `2603.1` and E2E targeted at
the high-memory runner [#5244][5244]. Cardano-balance-transaction repinned, with Babbage
removed from `RecentEra` and the Dijkstra rejection cleaned up [#5245][5245]. Cardano-node
`10.7.0` bump kicked off — speckit spec + plan written, local cluster configs updated
[#5249][5249].

## Thursday 16th

### Node 10.7.0 / ouroboros 1.0 adaptation (PV)

The big one. Adapted every wallet package — cardano-wallet-read, primitive,
address-derivation-discovery, cardano-api-extra, network-layer, the wallet itself,
local-cluster, api, unit — to ledger 1.19, ouroboros-consensus 1.0, and the Conway
consolidation. Nix shell adapted (lmdb, liburing, withHoogle), all `.cabal` files updated
for ouroboros consolidation, Hoogle re-enabled. Bumped runtime to 10.7.1 [#5257][5257],
fixed the E2E Linux high-memory runner and Windows timeout [#5259][5259], added a local
cluster stress workflow (10 parallel runs).

## Friday 17th

### Cabal/HLS workarounds (PV)

Worked around a cabal 3.16 / haskell.nix CHaP index mismatch by removing `cabal.project.local`
before the HLS check. Bumped balance-tx pin to `d75f812`.

## Monday 20th

### 10.7.1 land + nixfmt 1.1.0 (PV)

Big multi-PR day. Node 10.7.1 dependency bump and code adaptation merged
[#5250][5250]; nix compiler pins moved to ghc9123 [#5254][5254]. Normalised every `.nix`
file with nixfmt 1.1.0, pinned formatters in the dev shell, added `just fmt`, enforced
nixfmt in CI, and added contributing notes to ban drive-by reformatting [#5264][5264].
Test temp dirs scoped to `RUNNER_TEMP` instead of globbing shared `/tmp` (prevents
cross-test contamination on shared CI runners) [#5239][5239]. CI documentation and benchmark
history refresh [#5238][5238].

## Tuesday 21st

### Release pipeline polish (PV)

Closed out the release-pipeline cleanup that started April 1: docker image internal tag uses
the release format, asset filenames correct, verify-before-publish gate, asset naming
consistent, and verify/publish/push-docker run on nightly via explicit `if` guards
[#5265][5265] [#5269][5269]. Replaced `builtins.splitString`/`splitString` mistakes with
the right call. v2026-04-17 release-candidate merged back to master.

## Saturday 25th

### Drop-cardano-api foundation (PV)

The first concrete drop-cardano-api PR landed: wallet-owned `NetworkId`, wallet-owned
`TxMetadata`, ledger-native `Transaction.Build` and `Transaction.Ledger`, ledger-native
certificate construction, and ledger-native witness wiring. `SealedTx` rewired internally
to use `EraValue Read.Tx`. `TransactionLedgerSpec` duplicates the existing
`TransactionSpec` against the new ledger-native path so both run in parallel during the
migration [#5270][5270].

[5189]: https://github.com/cardano-foundation/cardano-wallet/pull/5189
[5221]: https://github.com/cardano-foundation/cardano-wallet/pull/5221
[5222]: https://github.com/cardano-foundation/cardano-wallet/pull/5222
[5225]: https://github.com/cardano-foundation/cardano-wallet/pull/5225
[5226]: https://github.com/cardano-foundation/cardano-wallet/pull/5226
[5228]: https://github.com/cardano-foundation/cardano-wallet/pull/5228
[5229]: https://github.com/cardano-foundation/cardano-wallet/pull/5229
[5231]: https://github.com/cardano-foundation/cardano-wallet/pull/5231
[5232]: https://github.com/cardano-foundation/cardano-wallet/pull/5232
[5235]: https://github.com/cardano-foundation/cardano-wallet/pull/5235
[5238]: https://github.com/cardano-foundation/cardano-wallet/pull/5238
[5239]: https://github.com/cardano-foundation/cardano-wallet/pull/5239
[5244]: https://github.com/cardano-foundation/cardano-wallet/pull/5244
[5245]: https://github.com/cardano-foundation/cardano-wallet/pull/5245
[5249]: https://github.com/cardano-foundation/cardano-wallet/pull/5249
[5250]: https://github.com/cardano-foundation/cardano-wallet/pull/5250
[5254]: https://github.com/cardano-foundation/cardano-wallet/pull/5254
[5257]: https://github.com/cardano-foundation/cardano-wallet/pull/5257
[5259]: https://github.com/cardano-foundation/cardano-wallet/pull/5259
[5264]: https://github.com/cardano-foundation/cardano-wallet/pull/5264
[5265]: https://github.com/cardano-foundation/cardano-wallet/pull/5265
[5269]: https://github.com/cardano-foundation/cardano-wallet/pull/5269
[5270]: https://github.com/cardano-foundation/cardano-wallet/pull/5270
[i5177]: https://github.com/cardano-foundation/cardano-wallet/issues/5177
[i5207]: https://github.com/cardano-foundation/cardano-wallet/issues/5207
[i5213]: https://github.com/cardano-foundation/cardano-wallet/issues/5213
[i5215]: https://github.com/cardano-foundation/cardano-wallet/issues/5215
[i5218]: https://github.com/cardano-foundation/cardano-wallet/issues/5218
[i5219]: https://github.com/cardano-foundation/cardano-wallet/issues/5219
[i5220]: https://github.com/cardano-foundation/cardano-wallet/issues/5220
[i5223]: https://github.com/cardano-foundation/cardano-wallet/issues/5223
[i5224]: https://github.com/cardano-foundation/cardano-wallet/issues/5224
[i5230]: https://github.com/cardano-foundation/cardano-wallet/issues/5230
[i5233]: https://github.com/cardano-foundation/cardano-wallet/issues/5233
