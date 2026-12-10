# Enirwa — Development Log

> Economic sovereignty is an inalienable human right.

**Enirwa — Equality. Freedom. Harmony.**

## December 9, 2026 — Foundation and independent blockchain

All dates are local EST unless explicitly marked UTC. This record is reconstructed from the development session's command output; times are included only where reported.

### Repository and identity

- Project naming established: Enirwa network, Nir native currency, ENIR ticker.
- Created the Enirwa organization and `enirwa/enirwa-node` fork from `IntersectMBO/cardano-node`, copying the default branch only.
- Selected Cardano 11.1.3, commit `938cba990357ae7c4b7f95c8f75dd9d31174bbeb`, as the initial baseline, rather than newer tags whose production status had not been established in the session.
- Created `enirwa/main`, pushed it and set it as default. `origin/HEAD` confirmed the change. Original `master` preserved.
- Configured organization-specific SSH authentication while retaining existing HTTPS authentication for other projects. Verified SSH identity, remote routing and successful branch push. Commit identity configured locally. GitHub CLI account selection remains independent of Git SSH routing.

### Build environment

Reference workstation: Ubuntu 24.04.5 LTS, x86_64, 16 logical CPUs, 30 GiB RAM. Root filesystem 96% full with 19 GiB available; `/mnt/store` initially had 315 GiB available.

Nix and a persistent bind mount were considered, then rejected as unnecessary for this build. GHCup and Cabal were installed on `/mnt/store`, along with an isolated cryptographic library prefix. No mount or partition changes were made. GHC 9.6.7 was identified directly from the pinned upstream `nix/haskell.nix`. Cabal 3.12.1.0 and GHCup 0.2.7.1 were verified.

Pinned `iohk-nix`: `74bae4f8427769ac0952b245b362f9e05520170c`. Native library versions: IOHK libsodium 1.0.18, secp256k1 0.3.2, blst 0.3.15, each checked through pkg-config at the dedicated prefix. Full commits and commands are in [the development environment guide](enirwa-development-environment.md).

At approximately 22:00, the node reached linking and was subsequently executed successfully. Output confirmed Cardano Node 11.1.3 and the exact baseline commit. Shared libraries resolved from the isolated prefix. The source tree remained clean. Build footprint was approximately 6.1 GiB (Cabal 3.1G, GHCup 2.6G, dist-newstyle 369M); root free space remained 19G and storage free space was 309G. CLI 11.2.3.0 and the testnet utility also compiled and executed successfully.

### Issues and resolutions

| Issue | Resolution / result |
|---|---|
| GitHub key upload HTTP 404 | Granted `admin:public_key` to the organization account and uploaded the authentication key. Signing-key scope warning was not relevant. |
| libsodium configure could not run `config.sub` | Replaced config.guess/config.sub with Ubuntu autotools-dev copies after regenerating configuration. Installed library verified; original script failure cause not proven. |
| secp256k1 `./configure` missing | Ran autogen.sh; configure existed and build/install succeeded. |
| Cabal-7130 for `exe:cardano-cli` | Used `cabal build cardano-cli`; executable verified. |
| testnet could not find `dist-newstyle/cache/plan.json` | Set explicit `CARDANO_CLI` and `CARDANO_NODE` paths in the environment script; preserved failed partial initialization and retried. |
| Empty funding-address variable | Reloaded address from genesis wallet file and explicitly selected node socket. Balance query succeeded. |
| First signed transaction not yet on-chain | Submitted the signed transaction; verified recipient and sender outputs. |
| Devnet 001 stalled after restart | Watchdog reported 30-second forecast horizon; preserved original genesis and backup, created independent Devnet 002 with revised consensus timing. |

### Devnet 001 — first independent chain

- Network magic 20261209; genesis start `2026-12-10T03:20:55Z` (22:20:55 EST).
- Three block producers and two relays; independent genesis, Conway ledger.
- At 22:24:13, observed block 89, epoch 3, slot 1966, 100% sync.
- First manually submitted transaction transferred 100 development Nir. Transaction ID `14085501ed763bc468c8bb57e5f4cbef387a370289bddd65b1f265501eccaaf4`.
- Fee reconciled at 336 base units. Sender change 14,999,902.999664 Nir; recipient 100 Nir.
- All five nodes agreed at block 359, epoch 15, slot 7571, and returned the same recipient output.
- Original genesis checksums saved; six files verified. Pre-restart backup named `run-001-pre-restart-20261209-224000` reported present (37M).
- Restart launched but chain stalled at block 526, slot 11214. The watchdog ended the run. Genesis checksums still passed, and existing databases were present. Original chain preserved; post-restart transaction recovery not demonstrated.

### Devnet 002 — production-inspired timing

The testnet source hardcoded security parameter 5. Created a new sandbox with magic 20261210, 1-second slots, 432000-slot epochs, active coefficient 0.05, and three producers/two relays. Before initial launch, changed Byron and Shelley security parameters to 2160. Original generated configuration backed up. No Haskell source modification or recompilation required.

- At 23:00:50, observed block 5, epoch 0, slot 63 and 100% sync. All five nodes subsequently matched at block 9, slot 121.
- Six final genesis checksum checks passed.
- Submitted and confirmed a 100 Nir transaction: `9db9c7b39618e3911f21f55f7bfa11e2518c909db6008695cd4de490e295875c`. Estimated fee 336 base units. Recipient output 0 verified.
- Recorded pre-restart tip at block 24, slot 338. Subsequent verification showed unchanged genesis and original recipient UTxO. At 23:07:27 block 29 was reported; at 23:08:12 block 30 was reported.
- Final snapshot: all five nodes matched block 36, epoch 0, slot 622, hash `29672d447ec64c8f6abdd7e5530f9d0c0e2a539bdc7069a8531d0dc523bfa4ac`, 100% sync; all returned the same 100 Nir output.

The observed data is consistent with successful short restart recovery. However, explicit Devnet 002 shutdown, backup and restart output and downtime duration were not supplied. Record these in a controlled follow-up before declaring the restart test fully evidenced. The calculated 36-hour forecast horizon is not a recovery guarantee.

### End-of-session status

- [x] Working unmodified node, CLI and testnet binaries.
- [x] Independent genesis, block production and native currency transfers.
- [x] Five-node chain-tip and transaction-output agreement.
- [x] Devnet 001 genesis and pre-restart backup preserved.
- [x] Devnet 002 revised configuration accepted; later ledger and block progression verified.
- [ ] Obtain automated upstream test results.
- [ ] Record a fully evidenced controlled restart and backup for Devnet 002; test longer outages separately.
- [ ] Commit development documentation.
- [ ] Begin scoped software rebranding and establish version 0.1.0.

No production readiness, economic security, decentralization or audited cryptographic correctness is claimed. The project remains a local experimental fork using upstream protocol rules. Production supply, monetary policy, governance, address prefixes, smallest currency denomination and launch parameters remain undecided.

## Related documents

- [Development environment](enirwa-development-environment.md)
- [Development networks](enirwa-devnet.md)
- [Fork and development plan](enirwa-cardano-fork-plan.md)
