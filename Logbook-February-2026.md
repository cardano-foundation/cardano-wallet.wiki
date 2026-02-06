## Sunday 2nd

### Cardano-node 10.5.3 dependency bump (PV)

Issue: [#5082][i5082]

- Inlined cardano-wallet-read from cardano-wallet-agda
- Aligned dependencies with cardano-node 10.5.3
- Updated ledger API across all libraries: cardano-api-extra, primitive, cardano-wallet-read, address-derivation-discovery, balance-tx, cardano-wallet-network-layer, cardano-wallet, cardano-wallet-api, local-cluster, cardano-wallet-unit, cardano-wallet-integration
- Replaced deprecated Cardano Ledger era types and imports
- Fixed crypton ecosystem packages in application-tls
- Re-enabled hoogle in nix shell
- Added `lint-lib` just command and applied cabal-fmt across packages

## Monday 3rd

### Golden tests for address types (PJ)

- Added golden tests for `ApiAddressData` and `ApiCredential`

## Tuesday 4th

### Metadata examples (PJ)

- Improved metadata examples with more precise values

### Cardano-node 10.6.1 bump (PV)

- Updated CHaP, index-state, and dependency bounds for cardano-node 10.6.1
- Adapted balance-tx, cardano-wallet-read, cardano-wallet-primitive for cardano-api 10.x and cardano-ledger-core 1.18
- Fixed `genPlutusScript` to use valid Plutus script
- Added `ScriptValueGeneral` schema for decoded transaction scripts
- Updated metadata error message expectations for new cardano-api
- Used io-classes sublibraries instead of standalone packages
- Pinned haskellNix to cardano-node 10.6.1, re-enabled hoogle, applied alejandra nix formatting

### Documentation (PV)

- Merged [docs: add macOS builder documentation #5091][5091]
- Merged [autoformatter for nix files #5090][5090]
- Merged [docs: add cardano-deps skill #5089][5089]
- Added Attic cache SSL troubleshooting docs

## Wednesday 5th

### CI unit test migration (PV)

- Fixed test hang in `Arbitrary (EpochLength, SlotId)` — bounded `flatSlot` to prevent `applyN` divergence
- Migrated unit tests from `nix develop --command cabal test` to `nix run` with per-suite memory limits
- Split cardano-wallet-unit tests into parallel CI steps
- Added explicit test package exports to flake.nix
- Updated golden tests for new cardano-addresses CLI and error messages

### Windows CI investigation (PV)

Issues: [#5107][i5107], [#5110][i5110]

- Investigated Windows unit test OOM (`VirtualAlloc MEM_COMMIT failed`)
- Diagnosed TLS failure: `crypton-x509-system` reads user ROOT cert store, empty under SYSTEM account
- Added `curl.exe` fallback for Mithril downloads on Windows

### Builder documentation (PV)

- Merged [docs: Buildkite builder setup #5099][5099] (later)
- Added benchmark machine config and queue differences
- Documented nix PATH setup via `/etc/environment`

### LMDB ledger backend fix (PV)

Issue: [#5100][i5100]

- Enabled LMDB ledger backend for Mithril snapshots (required by cardano-node 10.5.3)

### Windows cross-compilation (PV)

Issue: [#5101][i5101]

- Aligned CHaP with cardano-node 10.5.3 for Windows cross-compilation
- Updated iserv-proxy, crypton-x509-system patch, cleared outdated streaming-commons patch

## Thursday 6th

### Merged cardano-addresses bump (PV)

- Merged [Bump cardano-addresses 4.0.2, align with cardano-node 10.5.3 #5082][5082]
- Merged [docs: add debug skill for Buildkite CI #5095][5095]

### CI migration to GitHub Actions (PV)

Issue: [#5105][i5105]

- Added GitHub Actions workflow for Linux unit tests
- Migrated code quality checks (stylish-haskell, hlint, cabal-fmt)
- Migrated Linux Artifacts build
- Migrated Nix check and Attic cache
- Migrated Docker build and boot sync
- Added build gates to avoid wasting runners on nix locks
- Updated runner README for 12 instances

### Buildkite Windows cleanup (PV)

- Discovered `if: false` does not work on Buildkite groups — must comment out entirely
- Disabled Windows Artifacts and CI groups on master

### GHC 9.8.4 bump (PV)

Issue: [#5093][i5093]

- Bumped GHC from 9.6.6 to 9.8.4
- Added `DuplicateRecordFields` extension
- Replaced partial functions with safe alternatives in library and test code
- Reduced test concurrency from 12 to 9

### Sequential integration tests (PV)

Issue: [#5108][i5108], [#5111][i5111]

- Added sequential integration test mode using `-j 1` flag
- Migrated local cluster tests to GitHub Actions

[5082]: https://github.com/cardano-foundation/cardano-wallet/pull/5082
[5085]: https://github.com/cardano-foundation/cardano-wallet/pull/5085
[5089]: https://github.com/cardano-foundation/cardano-wallet/pull/5089
[5090]: https://github.com/cardano-foundation/cardano-wallet/pull/5090
[5091]: https://github.com/cardano-foundation/cardano-wallet/pull/5091
[5093]: https://github.com/cardano-foundation/cardano-wallet/pull/5093
[5095]: https://github.com/cardano-foundation/cardano-wallet/pull/5095
[5099]: https://github.com/cardano-foundation/cardano-wallet/pull/5099
[5100]: https://github.com/cardano-foundation/cardano-wallet/pull/5100
[5102]: https://github.com/cardano-foundation/cardano-wallet/pull/5102
[5105]: https://github.com/cardano-foundation/cardano-wallet/pull/5105
[5111]: https://github.com/cardano-foundation/cardano-wallet/pull/5111
[i5082]: https://github.com/cardano-foundation/cardano-wallet/issues/5082
[i5093]: https://github.com/cardano-foundation/cardano-wallet/issues/5093
[i5100]: https://github.com/cardano-foundation/cardano-wallet/issues/5100
[i5101]: https://github.com/cardano-foundation/cardano-wallet/issues/5101
[i5105]: https://github.com/cardano-foundation/cardano-wallet/issues/5105
[i5107]: https://github.com/cardano-foundation/cardano-wallet/issues/5107
[i5108]: https://github.com/cardano-foundation/cardano-wallet/issues/5108
[i5110]: https://github.com/cardano-foundation/cardano-wallet/issues/5110
[i5111]: https://github.com/cardano-foundation/cardano-wallet/issues/5111
