## Monday 2nd

### Cardano-node 10.5.3 dependency bump (PV)

Issue: [#5082][i5082]

- Inlined cardano-wallet-read from cardano-wallet-agda
- Aligned dependencies with cardano-node 10.5.3
- Updated ledger API across all libraries: cardano-api-extra, primitive, cardano-wallet-read, address-derivation-discovery, balance-tx, cardano-wallet-network-layer, cardano-wallet, cardano-wallet-api, local-cluster, cardano-wallet-unit, cardano-wallet-integration
- Replaced deprecated Cardano Ledger era types and imports
- Fixed crypton ecosystem packages in application-tls
- Re-enabled hoogle in nix shell
- Added `lint-lib` just command and applied cabal-fmt across packages

## Tuesday 3rd

### Golden tests for address types (PJ)

- Added golden tests for `ApiAddressData` and `ApiCredential`

## Wednesday 4th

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

## Thursday 5th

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

## Friday 6th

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

## Monday 9th

### Buildkite to GitHub Actions migration complete (PV)

- Merged [ci: migrate all CI from Buildkite to GitHub Actions #5105][5105]
  - Migrated all Linux workflows: unit tests, artifacts, E2E, integration, benchmarks, boot syncs, Docker
  - Added macOS and Windows workflows (nix check, artifacts, unit tests, E2E, integration)
  - Consolidated macOS and Windows workflows, retired Buildkite pipeline
  - Used self-hosted Windows runners instead of `windows-latest`
  - Split Windows unit tests into per-module shards
  - Added `ci:macos` and `ci:windows` PR labels to trigger cross-platform tests
- Merged [ci: suspend macOS Attic cache job #5121][5121] — stale pallas ref [#5120][i5120]
- Merged [ci: add ci:bench PR label to trigger benchmarks #5122][5122]

### Release pipeline migration (PV)

- Opened [ci: migrate release pipeline to GitHub Actions #5119][5119] (in progress)

### GHC bump (PV)

- Continued work on [Bump GHC to 9.8.2 #5123][5123] — added Windows cross-compilation fixes (fgl ANN pragmas, ghc-lib-parser overlay)
- Started [Bump GHC to 9.10.1 #5125][5125] — removed redundant imports, disabled cabal-fmt (incompatible with GHC 9.10)

## Tuesday 10th

### CI consolidation (PV)

- Merged [ci: consolidate workflows into single ci.yml with build gates #5124][5124]
  - Single `ci.yml` replacing per-workflow files
  - Split build gate so musl artifacts don't block tests
  - Moved gitrev stamping out of haskell.nix to avoid cache invalidation
  - Isolated nix eval-cache per job to prevent POSIX lock contention
  - Demoted old macOS/Windows workflows to `workflow_dispatch`
  - Removed redundant workflows (docker, linux-artifacts, macos-nix-check)

### CI fixes (PV)

- Merged [fix: pass HAL_E2E_PREPROD_MNEMONICS secret to E2E tests #5133][5133]
- Merged [fix: dereference symlinks when copying nix store paths in release-build #5134][5134]
- Merged [ci: disable Windows test bundle and unit tests pending #5107 #5136][5136]
- Merged [fix: benchmark CSV artifacts not produced in GitHub Actions #5140][5140]

### Documentation (PV)

- Merged [docs: update CI badges and documentation for GHA migration #5138][5138]
  - Replaced Buildkite references with GitHub Actions
  - Added decision log for Buildkite to GitHub Actions migration
- Merged [ci: add macOS boot sync workflow #5141][5141]

### Windows unit tests (PV)

Issue: [#5107][i5107]

- Merged [feat: split Windows unit tests into per-suite artifacts #5142][5142]

### Benchmark history and flaky tests (PV)

- Merged [feat: decouple benchmark-history from Buildkite, wire into GHA #5143][5143]
- Merged [feat: add flaky-tests package #5144][5144]

## Wednesday 11th

### Release automation (PV)

- Merged [feat: complete release automation in GitHub Actions #5153][5153]
  - Migrated release pipeline from Buildkite: Linux/macOS/Windows artifacts, Docker image, E2E tests
  - Added scheduled weekly release and manual dispatch
- Merged [ci: enable workflow_dispatch on release workflow #5154][5154]
- Merged [fix: use GITHUB_TOKEN for gh-pages publish #5157][5157]

### Restoration benchmarks migration (PV)

- Merged [ci: migrate restoration benchmarks to GitHub Actions #5149][5149]
  - Added scheduled and dispatch-triggered workflow for mainnet restoration benchmarks
  - Enabled all restore variants (baseline, large-utxo, multi-address)

### CI fixes (PV)

- Merged [fix: set working-directory for blackbox-benchmarks test #5156][5156]

### Windows TLS fix (PV)

Issue: [#5110][i5110]

- Merged [fix: use readSignedObject for TLS client cert validation on Windows #5150][5150]
  - `crypton-x509-system` reads user ROOT cert store, empty under SYSTEM account
  - Switched to `readSignedObject` fallback for Windows runners

## Thursday 12th

### GHC bump to 9.12.2 (PV)

- Merged [Bump GHC to 9.8.2 #5123][5123]
- Merged [Bump GHC to 9.10.1 #5125][5125]
- Merged [Bump GHC to 9.12.2 #5166][5166]
- Replaced partial functions, added DuplicateRecordFields, disabled cabal-fmt (incompatible with 9.10+)
- Rebuilt Windows cross-compilation with GHC 9.12.2
- Opened [GHC 9.12.2: UTxO read regression (2x on 10k) and heavier TxHistory writes #5170][i5170]

### Fourmolu migration (PV)

- Merged [Replace stylish-haskell with fourmolu #5169][5169]
  - Configured fourmolu via `fourmolu.yaml` with 4-space indent, leading commas
  - Replaced stylish-haskell CI check

### Restoration benchmark memory (PV)

Issue: [#5160][i5160]

- Merged [fix: separate wallet RSS from cardano-node in restoration benchmark #5162][5162]
  - Added wallet self-RSS monitoring via `/proc/self/status`
  - Added GHC RTS stats reporting
  - 11.4 GB peak was cardano-node child process, wallet uses 10-43 MB
- Closed [#5160][i5160]

### Attic cache expansion (PV)

Issue: [#5163][i5163]

- Merged [ci: expand Attic cache to all CI derivations #5158][5158]
- Merged [Add attic watch-store services for builder machines #5168][5168]
- Closed [#5163][i5163], [#5167][i5167]

### LMDB ledger backend (PV)

- Merged [fix: enable LMDB ledger backend for Mithril snapshots #5100][5100]

### Housekeeping (PV)

- Closed [#5161][i5161] -- GHC 9.12 bump done in [#5166][5166]
- Closed PR [#4687][4687] -- customer-deposit-wallet extracted to [cardano-deposit-wallet][cdw]
- Opened [#5171][i5171] -- ci: don't cancel in-progress master CI when a new push lands
- Opened [#5172][i5172] -- Bump cardano-node to 10.5.4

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
[5119]: https://github.com/cardano-foundation/cardano-wallet/pull/5119
[5121]: https://github.com/cardano-foundation/cardano-wallet/pull/5121
[5122]: https://github.com/cardano-foundation/cardano-wallet/pull/5122
[5123]: https://github.com/cardano-foundation/cardano-wallet/pull/5123
[5124]: https://github.com/cardano-foundation/cardano-wallet/pull/5124
[5125]: https://github.com/cardano-foundation/cardano-wallet/pull/5125
[5133]: https://github.com/cardano-foundation/cardano-wallet/pull/5133
[5134]: https://github.com/cardano-foundation/cardano-wallet/pull/5134
[5136]: https://github.com/cardano-foundation/cardano-wallet/pull/5136
[5138]: https://github.com/cardano-foundation/cardano-wallet/pull/5138
[5140]: https://github.com/cardano-foundation/cardano-wallet/pull/5140
[5141]: https://github.com/cardano-foundation/cardano-wallet/pull/5141
[5142]: https://github.com/cardano-foundation/cardano-wallet/pull/5142
[i5082]: https://github.com/cardano-foundation/cardano-wallet/issues/5082
[i5093]: https://github.com/cardano-foundation/cardano-wallet/issues/5093
[i5100]: https://github.com/cardano-foundation/cardano-wallet/issues/5100
[i5101]: https://github.com/cardano-foundation/cardano-wallet/issues/5101
[i5105]: https://github.com/cardano-foundation/cardano-wallet/issues/5105
[i5107]: https://github.com/cardano-foundation/cardano-wallet/issues/5107
[i5108]: https://github.com/cardano-foundation/cardano-wallet/issues/5108
[i5110]: https://github.com/cardano-foundation/cardano-wallet/issues/5110
[i5111]: https://github.com/cardano-foundation/cardano-wallet/issues/5111
[i5120]: https://github.com/cardano-foundation/cardano-wallet/issues/5120
[4687]: https://github.com/cardano-foundation/cardano-wallet/pull/4687
[5143]: https://github.com/cardano-foundation/cardano-wallet/pull/5143
[5144]: https://github.com/cardano-foundation/cardano-wallet/pull/5144
[5149]: https://github.com/cardano-foundation/cardano-wallet/pull/5149
[5150]: https://github.com/cardano-foundation/cardano-wallet/pull/5150
[5153]: https://github.com/cardano-foundation/cardano-wallet/pull/5153
[5154]: https://github.com/cardano-foundation/cardano-wallet/pull/5154
[5156]: https://github.com/cardano-foundation/cardano-wallet/pull/5156
[5157]: https://github.com/cardano-foundation/cardano-wallet/pull/5157
[5158]: https://github.com/cardano-foundation/cardano-wallet/pull/5158
[5162]: https://github.com/cardano-foundation/cardano-wallet/pull/5162
[5166]: https://github.com/cardano-foundation/cardano-wallet/pull/5166
[5168]: https://github.com/cardano-foundation/cardano-wallet/pull/5168
[5169]: https://github.com/cardano-foundation/cardano-wallet/pull/5169
[cdw]: https://github.com/cardano-foundation/cardano-deposit-wallet
[i5151]: https://github.com/cardano-foundation/cardano-wallet/issues/5151
[i5160]: https://github.com/cardano-foundation/cardano-wallet/issues/5160
[i5161]: https://github.com/cardano-foundation/cardano-wallet/issues/5161
[i5163]: https://github.com/cardano-foundation/cardano-wallet/issues/5163
[i5167]: https://github.com/cardano-foundation/cardano-wallet/issues/5167
[i5170]: https://github.com/cardano-foundation/cardano-wallet/issues/5170
[i5171]: https://github.com/cardano-foundation/cardano-wallet/issues/5171
[i5172]: https://github.com/cardano-foundation/cardano-wallet/issues/5172
