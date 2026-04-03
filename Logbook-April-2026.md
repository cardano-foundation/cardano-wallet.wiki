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

[5189]: https://github.com/cardano-foundation/cardano-wallet/pull/5189
[5221]: https://github.com/cardano-foundation/cardano-wallet/pull/5221
[5222]: https://github.com/cardano-foundation/cardano-wallet/pull/5222
[5225]: https://github.com/cardano-foundation/cardano-wallet/pull/5225
[5226]: https://github.com/cardano-foundation/cardano-wallet/pull/5226
[5228]: https://github.com/cardano-foundation/cardano-wallet/pull/5228
[5229]: https://github.com/cardano-foundation/cardano-wallet/pull/5229
[5231]: https://github.com/cardano-foundation/cardano-wallet/pull/5231
[5232]: https://github.com/cardano-foundation/cardano-wallet/pull/5232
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
