# Enirwa — Cardano Fork and Development Plan

**Date:** December 9, 2026  
**Status:** Updated after initial local functional validation; automated tests and fully evidenced restart outstanding  
**Initial milestone:** Enirwa v0.1.0

> Economic sovereignty is an inalienable human right.

**Enirwa — Equality. Freedom. Harmony.**

## 1. Objective

Build Enirwa as an independent Layer 1 blockchain derived from Cardano's open-source technology, rather than as a token on the existing Cardano network. Enirwa will have its own genesis state, network parameters, native currency, validators and governance system.

Enirwa is the network. Nir is the currency. ENIR is the ticker.

Initially retain Cardano's Haskell implementation, Ouroboros proof-of-stake consensus and ledger rules. Establish a working independent development network before making substantive protocol changes.

## 2. Upstream architecture

| Repository | Purpose |
| --- | --- |
| [cardano-node](https://github.com/IntersectMBO/cardano-node) | Core node integration |
| [cardano-cli](https://github.com/IntersectMBO/cardano-cli) | Command-line interface |
| [cardano-ledger](https://github.com/IntersectMBO/cardano-ledger) | Monetary and transaction rules |
| [ouroboros-consensus](https://github.com/IntersectMBO/ouroboros-consensus) | Proof-of-stake consensus |
| [ouroboros-network](https://github.com/IntersectMBO/ouroboros-network) | Peer-to-peer networking |
| [cardano-api](https://github.com/IntersectMBO/cardano-api) | Application interfaces |
| [plutus](https://github.com/IntersectMBO/plutus) | Smart contract infrastructure |

Start by forking `cardano-node`. Keep its upstream dependencies intact until Enirwa-specific changes require separate forks.

```mermaid
flowchart TD
    N[enirwa-node] --> C[Ouroboros consensus]
    N --> L[Cardano ledger]
    N --> P[Peer-to-peer networking]
    L --> S[Plutus]
    CLI[enirwa-cli] --> N
    W[Enirwa Wallet] --> N
```

## 3. Repository setup

### 3.1 Create a GitHub organization

Create an organization at https://github.com/organizations/plan. The organization `enirwa` has been created. Trademark and other name clearance remain outstanding.

Proposed eventual repository structure:

```text
enirwa/
├── enirwa-node
├── enirwa-cli
├── enirwa-ledger
├── enirwa-api
├── enirwa-wallet
├── enirwa-network
├── enirwa-config
├── enirwa-docs
└── enirwa-improvement-proposals
```

Create only `enirwa-node` initially.

### 3.2 Fork Cardano Node

1. Open https://github.com/IntersectMBO/cardano-node.
2. Select **Fork**.
3. Select the Enirwa organization as owner.
4. Name the repository `enirwa-node`.
5. Keep **Copy the default branch only** checked (the approach used).
6. Select **Create fork**.

### 3.3 Clone and configure upstream

For a fresh checkout (already completed on the reference workstation):

```bash
git clone https://github.com/enirwa/enirwa-node.git
cd enirwa-node

git remote add upstream https://github.com/IntersectMBO/cardano-node.git
git fetch upstream --tags
git remote -v
```

Maintain the upstream remote to incorporate security patches, bug fixes and other relevant improvements.

### 3.4 Select a stable baseline

Choose a tested stable release from https://github.com/IntersectMBO/cardano-node/releases rather than an arbitrary development commit.

```bash
git tag --sort=-version:refname | grep -E '^v?[0-9]+\.[0-9]+\.[0-9]+$'
# Historical branch creation; do not recreate an existing branch.
git switch -c enirwa/main 11.1.3
git push -u origin enirwa/main
```

The selected baseline is `11.1.3` at `938cba990357ae7c4b7f95c8f75dd9d31174bbeb`. `enirwa/main` is published and the default branch; `master` is preserved. Other branches below remain proposals.

| Branch | Purpose |
| --- | --- |
| `enirwa/main` | Stable Enirwa development |
| `enirwa/develop` | Experimental development |
| `upstream-sync` | Integration of upstream changes |
| `feature/*` | Individual features |

## 4. Build the unmodified node

Completed on Ubuntu 24.04.5 LTS (x86_64), using GHC 9.6.7, Cabal 3.12.1.0 and the pinned IOHK libsodium, secp256k1 and blst revisions. GHCup and Cabal storage were isolated on `/mnt/store`; Nix was not required. Node 11.1.3, CLI 11.2.3.0 and the testnet utility executed successfully. Source remained clean.

See [development environment](enirwa-development-environment.md) for reproducible commands, exact commits and build verification. The upstream automated test suite result remains unconfirmed.

## 5. Establish an independent blockchain

Generate a new genesis state rather than inheriting Cardano's transaction history or ADA balances. Configure the required Byron, Shelley, Alonzo and Conway genesis files as applicable to the selected release and supported eras.

| Parameter | Purpose |
| --- | --- |
| Network magic | Distinguishes Enirwa's network |
| System start | Blockchain creation time |
| Maximum supply | Maximum quantity of Nir |
| Initial distribution | Allocation of genesis funds |
| Slot length | Duration of a consensus slot |
| Epoch length | Duration of a staking epoch |
| Active slot coefficient | Expected block production frequency |
| Security parameter | Chain stability and security |
| Transaction fees | Cost of using the network |
| Staking rewards | Participation incentives |
| Treasury | Ecosystem development funding |
| Governance | Protocol decision-making rules |

Use internally consistent development parameters and keep production monetary policy and governance decisions open. Do not change consensus, ledger rules and networking simultaneously.

## 6. Launch Enirwa Devnet

Completed two independent five-node local networks (three producers and two relays). See [development networks](enirwa-devnet.md) for generation, genesis parameters, transaction evidence and restart procedures.

| Network | Magic | Security parameter | Slot | Outcome |
|---|---:|---:|---:|---|
| Devnet 001 | 20261209 | 5 | 0.1s | First transfer and five-node agreement verified; restart stalled at block 526. Original genesis and backup preserved. |
| Devnet 002 | 20261210 | 2160 | 1s | Transfer verified; all five nodes agreed at block 36 and returned original transaction output after intended restart. |

Devnet 002 uses 432000-slot epochs and a calculated 36-hour forecast horizon. Explicit shutdown, backup and restart logs are outstanding; longer outages are untested. The observed recovery evidence is encouraging but not a guarantee. Both networks are local functional tests, not evidence of decentralization or production security.

## 7. Rebrand the software

Once the independent chain is operational, progressively replace user-facing Cardano branding.

| Original | Enirwa |
| --- | --- |
| `cardano-node` | `enirwa-node` |
| `cardano-cli` | `enirwa-cli` |
| `cardano-testnet` | `enirwa-testnet` (proposed) |
| `cardano-tracer` | `enirwa-tracer` (proposed) |
| ADA | Nir |
| ADA ticker | ENIR |
| Lovelace | To be determined |
| Cardano Network | Enirwa Network |

Review executable names, Haskell package definitions, configuration files, address prefixes, logging, environment variables, documentation, build scripts and deployment infrastructure. Avoid indiscriminate global search-and-replace, because internal names may be tied to upstream dependencies and compatibility requirements.

### Licensing and attribution

Cardano Node is distributed under Apache 2.0. Preserve required upstream copyright and license notices, applicable `NOTICE` files and notices identifying modified files. Review the licenses of each dependency separately. Enirwa may establish copyright over its original contributions without removing required upstream attribution.

Review the [upstream license](https://github.com/IntersectMBO/cardano-node/blob/master/LICENSE) at the selected release before redistribution.

## 8. Development roadmap

### Phase 1 — Foundation

- [x] Create Enirwa GitHub organization.
- [x] Fork cardano-node.
- [x] Select stable upstream release.
- [x] Compile unmodified node.
- [x] Compile and verify CLI and testnet utility.
- [ ] Run upstream tests and retain results.

### Phase 2 — Independent blockchain

- [x] Define development network parameters.
- [x] Generate independent genesis files.
- [x] Launch Enirwa Devnet.
- [x] Produce blocks.
- [x] Transfer native currency between addresses.
- [x] Verify five-node chain-tip and transaction-output agreement.
- [x] Preserve historical Devnet 001.
- [x] Verify later Devnet 002 genesis integrity and transaction persistence evidence.
- [ ] Capture explicit shutdown, backup and restart logs in a controlled persistence test.
- [ ] Test longer interruption recovery.

### Phase 3 — Enirwa identity

- [ ] Rename node executable.
- [ ] Fork and rebrand CLI.
- [ ] Implement address and currency conventions.
- [x] Draft initial Enirwa development documentation.
- [ ] Review and commit documentation; add rebranding-specific instructions.
- [ ] Establish version 0.1.0 and test branded binaries against the baseline.

### Phase 4 — Protocol development

- [ ] Design Nir monetary policy.
- [ ] Define staking and rewards.
- [ ] Design governance.
- [ ] Evaluate consensus modifications.

### Phase 5 — Public testnet

- [ ] Recruit independent stake pool operators.
- [ ] Deploy public relays.
- [ ] Launch testnet faucet.
- [ ] Establish block explorer.
- [ ] Conduct security testing.

### Phase 6 — Mainnet

- [ ] Complete independent security audits.
- [ ] Finalize genesis distribution.
- [ ] Establish decentralized infrastructure.
- [ ] Publish mainnet genesis.
- [ ] Launch Enirwa Network.

## 9. Initial release target — Enirwa v0.1.0

> An independently running proof-of-stake blockchain derived from Cardano, capable of producing blocks and transferring Nir between addresses without relying on the Cardano network.

Prioritize a functioning independent development network over premature changes to consensus, monetary policy or governance.

## 10. Open decisions and limitations

- The repository, baseline and initial build are verified. Other repository names and proposed branches remain subject to project decisions.
- The development networks are independent but inherit Cardano protocol rules. Enirwa-specific software changes have not yet begun.
- Upstream automated test results, explicit Devnet 002 shutdown/backup/restart evidence and extended interruption recovery remain outstanding.
- Production genesis parameters, monetary policy, governance, currency subdivision and address conventions remain undecided. The development supply and fees are not adopted monetary policy.
- Retain upstream attribution and license notices. Audit dependency licenses before distribution. Name, trademark, ticker, domain and social handle clearance remain outstanding.
- The v0.1.0 target is a development milestone, not a mainnet release or audited product.

## 11. Next implementation sequence

1. Review and commit the documentation without network databases or private keys.
2. Confirm upstream tests and capture controlled restart evidence.
3. Inventory user-facing names, build targets, package references and compatibility-sensitive identifiers.
4. Rename the node executable in a scoped feature branch; preserve upstream internals where appropriate. Rebuild and compare functional behavior.
5. Plan the CLI fork and version mapping. Decide currency subdivision and address conventions separately; test serialization and interoperability effects before changes.
6. Validate the branded node on a new or compatible isolated Devnet, document migration behavior and prepare a development release.

See [development log](enirwa-development-log.md) for the observed milestones and troubleshooting history.

## References

- Enirwa — Project Identity (December 9, 2026), internal project document.
- [Cardano Node upstream repository](https://github.com/IntersectMBO/cardano-node)
- [Cardano Node releases](https://github.com/IntersectMBO/cardano-node/releases)
- [Cardano node installation documentation](https://developers.cardano.org/docs/operate-a-stake-pool/node-operations/installing-cardano-node/)
- [Cardano local testnet documentation](https://docs.cardano.org/cardano-testnets/local-testnet)
- [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
