# Logbook — July 2026

> **Week of Jun 29** — A single Saturday entry: opening the migration of the docs and
> auto-approve workflows onto the nix-enabled ARC runners, continuing the CI fleet move
> begun in late June.

## Saturday 4th

### CI runner migration (PV)

- Opened [ci: migrate docs and auto-approve workflows to nix-enabled-runners #5308][5308] — move the docs and auto-approve workflows onto the nix-enabled ARC runner fleet

> **Week of Jul 13** — Unit-test health week. cardano-wallet-unit was running the CI shards
> out of memory and, once that was bounded, the shards themselves turned out to be matching
> zero examples. Wednesday bounded the unit suite's memory — bounded applyNM list properties,
> deduplicated assertions, and restored sane RTS defaults. Thursday landed the memory fix,
> migrated the docs and auto-approve workflows onto nix-enabled runners, and repaired the
> unit-test fixtures behind a prose metadata error message (balance-tx golden regenerated); a
> throwaway PR confirmed the shard match patterns had been running no examples. Friday revived
> the wallet-unit CI shards properly — run from lib/unit, single-capability, with cardano-node
> provided — hardened the privileged-ports test, stopped echoing raw user JSON in metadata
> errors, and normalized the pool DB property harness to own its DBLayer per evaluation.

## Wednesday 15th

### Bound unit-test memory (PV)

- Opened [fix: bound cardano-wallet-unit memory use #5310][5310] — bound applyNM list properties, deduplicate property assertions, and restore bounded RTS defaults so the unit suite stops exhausting CI memory

## Thursday 16th

### Memory fix + fixture repair + CI runners (PV)

- Merged [fix: bound cardano-wallet-unit memory use #5310][5310] — bounded generation for the unit suite
- Merged [ci: migrate docs and auto-approve workflows to nix-enabled-runners #5308][5308] — docs and auto-approve workflows now run on the nix-enabled ARC fleet
- Closed [fix(ci): correct unit-test shard match patterns (were running 0 examples) #5311][5311] — throwaway that surfaced the shards were matching zero examples, superseded by the shard revival
- Repaired the unit-test fixtures behind a prose metadata error message and regenerated the ApiBalanceTransactionPostData testnet golden

## Friday 17th

### Revive wallet-unit CI shards (PV)

- Merged [fix: repair unit-test fixtures and revive the wallet-unit CI shards #5312][5312] — run the wallet-unit shards from lib/unit single-capability with cardano-node provided, key the privileged-ports test off the bind result, and stop echoing raw user JSON/keys in metadata error messages
- Merged [Normalize pool DB property test harness (own the DBLayer per evaluation) #5315][5315] — own the DBLayer per evaluation to fix a flaky pool DB SQLITE_MISUSE and margin round-trip

> **Week of Jul 20** — CI-fleet and release-unblocking week. The nightly Release had
> been dead for days, stuck `queued` forever against a stale self-hosted runner label
> no online runner matched; the fix repoints every remaining linux job — release,
> verify, publish, windows, mithril-sync, local-cluster-stress — at the
> nix-enabled-runners fleet CI already uses. The Windows E2E gate, which timed out
> after ~2h on a Mithril + full-sync preprod run, is replaced by a fast local-cluster
> smoke, a zero-margin stake-pool retirement assertion is wrapped in `eventually`, and
> migration-test coverage lands alongside the root-key storage v2 upgrade. The weekend
> and Sunday extend the release-health sweep: publish-release becomes re-runnable, the
> Mithril image repoints to the IntersectMBO registry, Byron/Icarus OpenAPI passphrase
> metadata is narrowed to reachable values, stale Known Issues are dropped, both macOS
> and Windows wallet-unit shards get their missing local-cluster config and
> `cardano-node.exe`, deprecated Actions are bumped off Node 20, Mithril Sync moves to
> a nightly schedule instead of dying to every master push, and the Linux E2E badge is
> repointed at a workflow that actually runs on master.

## Tuesday 21st

### Stake-pool test flakiness (PV)

Issue: [#5317][i5317]

- Merged [test: retry pool-list check after epoch-3 retirement in STAKE_POOLS_JOIN_03 #5318][5318] — wrap the post-`waitForEpoch 3` pool-list assertion in `eventually` (matching its sibling tests) to fix the intermittent SHELLEY_STAKE_POOLS failures rooted in the one test-cluster pool that retires at epoch 3

## Wednesday 22nd

### CI runner migration to nix-enabled-runners (PV)

- Merged [ci(release): run linux jobs on nix-enabled-runners (nightly release is stuck) #5316][5316] — repoint the `release.yml` and `linux-e2e.yml` linux jobs at nix-enabled-runners so the nightly Release stops queueing indefinitely against the stale `cardano-wallet` runner label
- Merged [ci: update all remaining linux workflow jobs to nix-enabled-runners #5320][5320] — migrate the last stragglers (verify-release, publish-release, windows, windows-e2e, linux-mithril-sync, local-cluster-stress) off the dead runner label

### Root-key storage v2 (PV)

- Contributed root-key migration test coverage and an integration `httpManager` export to [feat: upgrade root-key storage to v2 (Argon2id+PBKDF2) #5294][5294] — cover V1→V2 root-key migration over CLI and HTTP as the Argon2id+PBKDF2 storage upgrade lands

## Thursday 23rd

### Windows E2E: local-cluster smoke (PV)

- Merged [ci(windows): local-cluster smoke instead of preprod e2e #5321][5321] — replace the ~2h Windows preprod Mithril + sync E2E (which timed out at ~57% and blocked releases) with a fast local-cluster integration smoke — a single `TRANS_CREATE_01x` transaction against the cross-compiled Windows wallet/node/cli, including Windows named-pipe node-socket support

## Friday 24th

### Release publish hygiene (PV)

- Merged [fix(ci): make publish-release re-runnable and fix docs git identity #5323][5323] — configure a committer identity for the gh-pages docs commit and let the workflow re-run on a manual dispatch, not only on `release: published`
- Merged [Update Mithril client image to the IntersectMBO container registry #5319][5319] — repoint the `mithril` service image at `ghcr.io/intersectmbo/mithril-client` (external contribution by @jpraynaud)
- Opened [chore(release): drop fixed items from Known Issues template #5324][5324] — ADP-2953 and ADP-1831 are both fixed and verified across the release artifacts

### Byron/Icarus OpenAPI passphrase metadata (PV)

Issue: [#5322][i5322]

- Opened [fix: narrow Byron/Icarus OpenAPI passphrase encryption_method to reachable values #5327][5327] — Byron/Icarus wallets are runtime-limited to V1 schemes, so the shared OpenAPI schema should not claim `argon2id-v2` is reachable for them

## Saturday 25th

### macOS and Windows wallet-unit CI shards (PV)

Issue: [#5329][i5329]

- Merged [fix(ci): resolve LOCAL_CLUSTER_CONFIGS from lib/unit on macOS #5331][5331] — every macOS CI run since Jul 17th was failing the `wallet-unit / Shelley` shard because it could not find the local-cluster config directory
- Merged [ci(windows): give the wallet-unit test job a cardano-node.exe #5332][5332] — bundle `cardano-node.exe` with the Windows wallet-unit test artifact so the `NetworkLayer` regression shard can start a real node

### Release hygiene (PV)

- Merged [chore(release): drop fixed items from Known Issues template #5324][5324] — remove ADP-2953 and ADP-1831 from the release template

## Sunday 26th

### CI fleet cleanup (PV)

- Merged [chore(ci): bump deprecated actions to current majors #5335][5335] — bump the last Node-20-targeted action pins across the workflow set
- Merged [ci(mithril): run nightly instead of on every master push #5336][5336] — Mithril Sync's ~4h mainnet sync was killed by `cancel-in-progress` on every master push and almost never completed; switch the trigger to a nightly schedule plus manual dispatch
- Merged [fix(ci): run Linux E2E on push to master #5338][5338] — Issue [#5337][i5337] — `linux-e2e.yml` was dispatch-only, so the README badge was frozen on a Feb 17th failure; add a `push: master` trigger

> **Week of Jul 27** — Housekeeping and release-hygiene week. Monday's mechanical
> version bump merges the v2026-07-23 release-candidate back to master, clearing the
> drift check. Tuesday drops a permanently-red Lean badge and opens a fix reseeding
> Byron `RndState.gen` from the system CSPRNG on checkpoint load. Wednesday is the
> busiest day: macOS Nix eval caches move off `/tmp` to survive periodic cleanup,
> `local-cluster` drops its `cardano-cli` library dependency, the Byron/Icarus OpenAPI
> passphrase narrowing lands, macOS integration tests start running on every master
> push, and a fix opens making `depositReturned` certificate-aware instead of a numeric
> heuristic. Thursday adds a macOS integration badge, SQLite unit-test timeout
> diagnostics, Windows E2E cancellation-safe temp cleanup (mirroring the earlier Linux
> fix), and PATH-first resolution for `mithril-client`; Friday closes the week by
> switching the wallet off four vendored `delta-*` packages onto published
> `delta-types`/`delta-store` releases.

## Monday 27th

### Release version bump (PV)

- Merged [chore(release): merge back release-candidate/v2026-07-23 version bumps #5339][5339] — mechanical cabal version bump merging the release-candidate branch back so the Release workflow's version-drift check stops failing

## Tuesday 28th

### Docs cleanup (PV)

- Merged [docs: remove stale Lean badge from README #5342][5342] — Issue [#5340][i5340] — the Lean badge's workflow is gated on a path no master push has ever matched, so it has never had a real run to report

### Byron RndState reseed (PV)

Issue: [#5303][i5303]

- Opened [fix: reseed Byron RndState.gen from CSPRNG on checkpoint load #5343][5343] — reseed `RndState.gen` from the system CSPRNG instead of restoring the predictable on-disk value on checkpoint load, under epic [#5304][i5304]

## Wednesday 29th

### macOS CI and local-cluster hygiene (PV)

- Merged [fix: persist macOS Nix eval caches #5344][5344] — Issue [#5242][i5242] — move the macOS Nix eval cache off `/tmp`, where periodic cleanup could corrupt its bare Git repository
- Merged [build(local-cluster): drop cardano-cli library dependency #5346][5346] — Issue [#5088][i5088] — replace the `cardano-cli` library's verification-key reader with `Cardano.Api.readFileTextEnvelope`; runtime use of the `cardano-cli` executable is unchanged
- Merged [ci: run macOS integration tests on master pushes #5348][5348] — Issue [#5126][i5126] — the dedicated macOS integration workflow now runs on every push to master, having been proven runnable on the self-hosted macOS ARM64 runner

### Byron/Icarus OpenAPI passphrase metadata (PV)

- Merged [fix: narrow Byron/Icarus OpenAPI passphrase encryption_method to reachable values #5327][5327] — Issue [#5322][i5322]

### depositReturned heuristic (PV)

Issue: [#5325][i5325]

- Opened [fix: make depositReturned certificate-aware instead of a numeric heuristic #5345][5345] — stop labeling any incoming tx whose in/out gap coincidentally matches the stake-key deposit as a deposit reclaim; require an actual stake-key deregistration certificate

## Thursday 30th

### macOS and Windows CI hygiene (PV)

- Merged [docs: add macOS integration badge to README #5353][5353] — Issue [#5352][i5352]
- Merged [test(sqlite): add progress and timeout diagnostics #5349][5349] — Issue [#5103][i5103] — add start/finish lines and explicit timeouts so a hanging SQLite unit-test example is actionable on first CI failure
- Merged [fix(ci): clean up Windows E2E temp directories on cancellation #5355][5355] — scope `TEMP`/`TMP`/`TMPDIR` to a job-private root and add fail-closed cleanup, mirroring the Linux fix in [#5195][5195]
- Merged [Use mithril-client from PATH when available, download as fallback #5356][5356] — Issue [#5246][i5246] — resolve `mithril-client` from `PATH` before falling back to the GitHub-release download

### Delta packages (PV)

- Opened [chore: use published delta-types and delta-store (#5063) #5357][5357] — Issue [#5063][i5063] — switch from the four vendored `lib/delta-*` trees to published `delta-types`/`delta-store` Hackage packages

## Friday 31st

### Delta packages (PV)

- Merged [chore: use published delta-types and delta-store (#5063) #5357][5357] — Issue [#5063][i5063] — remove the vendored `delta-chain`/`delta-table`/`delta-types`/`delta-store` trees now that the maintained libraries are on Hackage

[5294]: https://github.com/cardano-foundation/cardano-wallet/pull/5294
[5308]: https://github.com/cardano-foundation/cardano-wallet/pull/5308
[5310]: https://github.com/cardano-foundation/cardano-wallet/pull/5310
[5311]: https://github.com/cardano-foundation/cardano-wallet/pull/5311
[5312]: https://github.com/cardano-foundation/cardano-wallet/pull/5312
[5315]: https://github.com/cardano-foundation/cardano-wallet/pull/5315
[5316]: https://github.com/cardano-foundation/cardano-wallet/pull/5316
[5318]: https://github.com/cardano-foundation/cardano-wallet/pull/5318
[5320]: https://github.com/cardano-foundation/cardano-wallet/pull/5320
[5321]: https://github.com/cardano-foundation/cardano-wallet/pull/5321
[5195]: https://github.com/cardano-foundation/cardano-wallet/pull/5195
[5319]: https://github.com/cardano-foundation/cardano-wallet/pull/5319
[5323]: https://github.com/cardano-foundation/cardano-wallet/pull/5323
[5324]: https://github.com/cardano-foundation/cardano-wallet/pull/5324
[5327]: https://github.com/cardano-foundation/cardano-wallet/pull/5327
[5331]: https://github.com/cardano-foundation/cardano-wallet/pull/5331
[5332]: https://github.com/cardano-foundation/cardano-wallet/pull/5332
[5335]: https://github.com/cardano-foundation/cardano-wallet/pull/5335
[5336]: https://github.com/cardano-foundation/cardano-wallet/pull/5336
[5338]: https://github.com/cardano-foundation/cardano-wallet/pull/5338
[5339]: https://github.com/cardano-foundation/cardano-wallet/pull/5339
[5342]: https://github.com/cardano-foundation/cardano-wallet/pull/5342
[5343]: https://github.com/cardano-foundation/cardano-wallet/pull/5343
[5344]: https://github.com/cardano-foundation/cardano-wallet/pull/5344
[5345]: https://github.com/cardano-foundation/cardano-wallet/pull/5345
[5346]: https://github.com/cardano-foundation/cardano-wallet/pull/5346
[5348]: https://github.com/cardano-foundation/cardano-wallet/pull/5348
[5349]: https://github.com/cardano-foundation/cardano-wallet/pull/5349
[5353]: https://github.com/cardano-foundation/cardano-wallet/pull/5353
[5355]: https://github.com/cardano-foundation/cardano-wallet/pull/5355
[5356]: https://github.com/cardano-foundation/cardano-wallet/pull/5356
[5357]: https://github.com/cardano-foundation/cardano-wallet/pull/5357
[i5063]: https://github.com/cardano-foundation/cardano-wallet/issues/5063
[i5088]: https://github.com/cardano-foundation/cardano-wallet/issues/5088
[i5103]: https://github.com/cardano-foundation/cardano-wallet/issues/5103
[i5126]: https://github.com/cardano-foundation/cardano-wallet/issues/5126
[i5242]: https://github.com/cardano-foundation/cardano-wallet/issues/5242
[i5246]: https://github.com/cardano-foundation/cardano-wallet/issues/5246
[i5303]: https://github.com/cardano-foundation/cardano-wallet/issues/5303
[i5304]: https://github.com/cardano-foundation/cardano-wallet/issues/5304
[i5317]: https://github.com/cardano-foundation/cardano-wallet/issues/5317
[i5322]: https://github.com/cardano-foundation/cardano-wallet/issues/5322
[i5325]: https://github.com/cardano-foundation/cardano-wallet/issues/5325
[i5329]: https://github.com/cardano-foundation/cardano-wallet/issues/5329
[i5337]: https://github.com/cardano-foundation/cardano-wallet/issues/5337
[i5340]: https://github.com/cardano-foundation/cardano-wallet/issues/5340
[i5352]: https://github.com/cardano-foundation/cardano-wallet/issues/5352
