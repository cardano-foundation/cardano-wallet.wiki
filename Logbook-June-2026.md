# Logbook — June 2026

## Tuesday 9th

### Unsigned Shelley builder merged + CI fix (PV)

Issue: [#5290][i5290]

- Merged [cardano-api removal: migrate unsigned Shelley tx builder #5292][5292] — closed [#5290][i5290]
- Merged [fix(ci): clean docker boot sync after cancellation #5296][5296]

## Tuesday 23rd

### Version bump + CSPRNG recovery phrase (PV)

- Merged [chore(release): merge back v2026-05-11 version bump #5299][5299]
- Merged [Generate suggested recovery phrase with the system CSPRNG #5298][5298]

## Thursday 25th

### CSPRNG hardening + NixOS runners (PV)

Issue: [#5304][i5304]

- Merged [Generate session keys with the system CSPRNG #5306][5306]
- Opened [ci: run linux CI on nix-enabled-runners #5305][5305]
- Opened [Harden Byron RndState: seed from the system CSPRNG and redact the generator #5307][5307]

## Friday 26th

### NixOS runners + Byron CSPRNG hardening (PV)

- Merged [ci: run linux CI on nix-enabled-runners #5305][5305]
- Merged [Harden Byron RndState: seed from the system CSPRNG and redact the generator #5307][5307]

[5292]: https://github.com/cardano-foundation/cardano-wallet/pull/5292
[5296]: https://github.com/cardano-foundation/cardano-wallet/pull/5296
[5298]: https://github.com/cardano-foundation/cardano-wallet/pull/5298
[5299]: https://github.com/cardano-foundation/cardano-wallet/pull/5299
[5305]: https://github.com/cardano-foundation/cardano-wallet/pull/5305
[5306]: https://github.com/cardano-foundation/cardano-wallet/pull/5306
[5307]: https://github.com/cardano-foundation/cardano-wallet/pull/5307
[i5290]: https://github.com/cardano-foundation/cardano-wallet/issues/5290
[i5304]: https://github.com/cardano-foundation/cardano-wallet/issues/5304
