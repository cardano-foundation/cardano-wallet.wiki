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

[5308]: https://github.com/cardano-foundation/cardano-wallet/pull/5308
[5310]: https://github.com/cardano-foundation/cardano-wallet/pull/5310
[5311]: https://github.com/cardano-foundation/cardano-wallet/pull/5311
[5312]: https://github.com/cardano-foundation/cardano-wallet/pull/5312
[5315]: https://github.com/cardano-foundation/cardano-wallet/pull/5315
