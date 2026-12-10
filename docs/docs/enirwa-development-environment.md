# Enirwa — Development Environment

**Recorded:** December 9, 2026 (EST)  
**Status:** Source build verified; automated test results outstanding.

This guide reproduces the initial, unmodified Cardano-derived build. Enirwa is the network, Nir is its native currency, and ENIR is its ticker. The binaries retain upstream names until the rebranding phase.

## 1. Baseline and prerequisites

| Component | Verified value |
|---|---|
| Repository | https://github.com/enirwa/enirwa-node |
| Upstream | https://github.com/IntersectMBO/cardano-node |
| Branch | `enirwa/main` (default, tracks `origin/enirwa/main`) |
| Upstream release | `11.1.3` |
| Commit | `938cba990357ae7c4b7f95c8f75dd9d31174bbeb` |
| OS / architecture | Ubuntu 24.04.5 LTS / x86_64 |
| GHCup | 0.2.7.1 |
| GHC | 9.6.7 (Linux default in upstream `nix/haskell.nix`) |
| Cabal | 3.12.1.0 |
| CLI | 11.2.3.0 |
| Testnet package | 11.1.1 (reported in launcher stack trace) |

The reference workstation had 16 logical CPUs, 30 GiB RAM, and 315 GiB free on `/mnt/store` before building. Root had only 19 GiB free. Use a writable storage path with adequate capacity; these are observed resources, not minimum requirements. No Nix installation, bind mount or partition changes were needed.

## 2. Repository checkout

For a fresh checkout (skip if already present):

```bash
cd /mnt/store
git clone https://github.com/enirwa/enirwa-node.git
cd enirwa-node
git remote add upstream https://github.com/IntersectMBO/cardano-node.git
git fetch upstream --tags
git switch enirwa/main
git rev-parse HEAD
```

For exact historical reproduction, use a separate worktree or detached checkout of the commit above, not a reset of active development. Keep upstream `master` intact. The initial developer used dedicated SSH authentication for the organization and HTTPS for other repositories. Authentication and commit identity are independent; configure your own account and repository-local Git identity. Never commit credentials or tokens.

## 3. System dependencies

```bash
sudo apt update
sudo apt install -y build-essential curl git pkg-config libffi-dev \
  libgmp-dev libncurses-dev libtinfo-dev zlib1g-dev libssl-dev \
  autoconf automake libtool xz-utils autotools-dev \
  libsystemd-dev liblmdb-dev libsnappy-dev protobuf-compiler liburing-dev jq
```

The basic package list was already installed on the reference machine. The additional native packages were recommended during setup; the exact installed package inventory was not recorded. Do not remove unrelated packages or replace global cryptographic libraries.

## 4. Toolchain and isolated storage

```bash
mkdir -p /mnt/store/{.ghcup,.cabal,enirwa-build/tmp,enirwa-deps/src,enirwa-deps/install,enirwa-bin}
export GHCUP_INSTALL_BASE_PREFIX=/mnt/store
export CABAL_DIR=/mnt/store/.cabal
export TMPDIR=/mnt/store/enirwa-build/tmp
export PATH="/mnt/store/.ghcup/bin:$PATH"

# Official installer; inspect downloaded script before running if desired.
curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | \
  BOOTSTRAP_HASKELL_NONINTERACTIVE=1 BOOTSTRAP_HASKELL_MINIMAL=1 sh
ghcup install ghc 9.6.7
ghcup set ghc 9.6.7
ghcup install cabal 3.12.1.0
ghcup set cabal 3.12.1.0
ghc --version
cabal --version
```

GHCup's bootstrap installer is not itself version-pinned by this command; 0.2.7.1 was the observed installed version. GHC and Cabal are explicitly pinned.

## 5. Native cryptographic dependencies

The node's `flake.lock` pins `iohk-nix` to `74bae4f8427769ac0952b245b362f9e05520170c`. Its lock file identifies the following exact revisions:

| Library | Repository | Commit | Observed version |
|---|---|---|---|
| libsodium | input-output-hk/libsodium | `dbb48cce5429cb6585c9034f002568964f1ce567` | 1.0.18 |
| secp256k1 | bitcoin-core/secp256k1 | `acf5c55ae6a94e5ca847e07def40427547876101` | 0.3.2 |
| blst | supranational/blst | `6d960cd05d6fe2b5bc9ba161edf0c1a131b87c4c` | 0.3.15 |

Use the IOHK fork of libsodium, not a generic replacement. To inspect the upstream pins:

```bash
cd /mnt/store/enirwa-node
jq -r '.nodes[.nodes.root.inputs.iohkNix].locked.rev' flake.lock
cd /mnt/store/enirwa-deps
curl -fSL https://raw.githubusercontent.com/input-output-hk/iohk-nix/74bae4f8427769ac0952b245b362f9e05520170c/flake.lock -o iohk-nix-flake.lock
jq -r '.nodes as $n | ["sodium","secp256k1","blst"][] as $lib | $n[$n.root.inputs[$lib]] | {library:$lib, owner:.locked.owner, repository:.locked.repo, commit:.locked.rev}' iohk-nix-flake.lock
```

Prepare the prefix:

```bash
export ENIRWA_DEPS=/mnt/store/enirwa-deps/install
export PKG_CONFIG_PATH="$ENIRWA_DEPS/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
export LD_LIBRARY_PATH="$ENIRWA_DEPS/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
mkdir -p "$ENIRWA_DEPS"/{lib/pkgconfig,include}
```

### libsodium

```bash
cd /mnt/store/enirwa-deps/src
git clone https://github.com/input-output-hk/libsodium.git
cd libsodium
git checkout dbb48cce5429cb6585c9034f002568964f1ce567
DO_NOT_UPDATE_CONFIG_SCRIPTS=1 ./autogen.sh
cp /usr/share/misc/config.guess build-aux/config.guess
cp /usr/share/misc/config.sub build-aux/config.sub
chmod +x build-aux/config.guess build-aux/config.sub
bash build-aux/config.guess
bash build-aux/config.sub x86_64-linux-gnu
./configure --prefix="$ENIRWA_DEPS" --libdir="$ENIRWA_DEPS/lib" && \
  make -j4 && make check && make install
```

The configuration-script replacement is the workaround that resolved the observed `cannot run /bin/bash ./build-aux/config.sub` error. It does not change the pinned cryptographic source. Stop if any stage fails.

### secp256k1

```bash
cd /mnt/store/enirwa-deps/src
git clone https://github.com/bitcoin-core/secp256k1.git
cd secp256k1
git checkout acf5c55ae6a94e5ca847e07def40427547876101
./autogen.sh
./configure --prefix="$ENIRWA_DEPS" --libdir="$ENIRWA_DEPS/lib" \
  --enable-module-schnorrsig --enable-experimental && \
  make -j4 && make check && make install
```

### blst

```bash
cd /mnt/store/enirwa-deps/src
git clone https://github.com/supranational/blst.git
cd blst
git checkout 6d960cd05d6fe2b5bc9ba161edf0c1a131b87c4c
./build.sh
install -m 644 libblst.a "$ENIRWA_DEPS/lib/"
install -m 644 bindings/blst_aux.h bindings/blst.h bindings/blst.hpp "$ENIRWA_DEPS/include/"
cat > "$ENIRWA_DEPS/lib/pkgconfig/libblst.pc" <<'PC'
prefix=/mnt/store/enirwa-deps/install
exec_prefix=${prefix}
libdir=${exec_prefix}/lib
includedir=${prefix}/include
Name: libblst
Description: Multilingual BLS12-381 signature library
URL: https://github.com/supranational/blst
Version: 0.3.15
Cflags: -I${includedir}
Libs: -L${libdir} -lblst
PC
```

Verify all three resolve to the isolated prefix:

```bash
for lib in libsodium libsecp256k1 libblst; do
  pkg-config --modversion "$lib"
  pkg-config --variable=libdir "$lib"
done
```

Expected versions: 1.0.18, 0.3.2, 0.3.15; all library directories `/mnt/store/enirwa-deps/install/lib`.

## 6. Reusable environment

Create `/mnt/store/enirwa-env.sh` with the following contents. Source it only in Enirwa development terminals.

```bash
#!/usr/bin/env bash
export GHCUP_INSTALL_BASE_PREFIX=/mnt/store
export CABAL_DIR=/mnt/store/.cabal
export TMPDIR=/mnt/store/enirwa-build/tmp
export ENIRWA_DEPS=/mnt/store/enirwa-deps/install
export PATH="/mnt/store/enirwa-bin:/mnt/store/.ghcup/bin:$PATH"
export PKG_CONFIG_PATH="$ENIRWA_DEPS/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
export LD_LIBRARY_PATH="$ENIRWA_DEPS/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export CARDANO_CLI=/mnt/store/enirwa-bin/cardano-cli
export CARDANO_NODE=/mnt/store/enirwa-bin/cardano-node
```

The explicit executable variables resolve the testnet launcher's failure to find Cabal `plan.json` outside the source tree.

## 7. Compile and verify

```bash
source /mnt/store/enirwa-env.sh
cd /mnt/store/enirwa-node
cabal update
flags=(--with-compiler=ghc-9.6.7 --extra-include-dirs="$ENIRWA_DEPS/include" --extra-lib-dirs="$ENIRWA_DEPS/lib" -j4)
cabal build exe:cardano-node "${flags[@]}"
cabal build cardano-cli "${flags[@]}"
cabal build exe:cardano-testnet "${flags[@]}"
```

Build each target successfully before copying binaries. `exe:cardano-cli` failed with Cabal-7130; the package selector `cardano-cli` worked.

```bash
cp -p "$(cabal list-bin exe:cardano-node)" /mnt/store/enirwa-bin/
cp -p "$(cabal list-bin cardano-cli)" /mnt/store/enirwa-bin/
cp -p "$(cabal list-bin exe:cardano-testnet)" /mnt/store/enirwa-bin/
cardano-node --version
cardano-cli --version
cardano-testnet --help
ldd "$CARDANO_NODE" | grep -E 'sodium|secp256k1|blst|not found'
git status --short
git rev-parse HEAD
```

Observed node: 11.1.3, linux-x86_64, ghc-9.6, baseline revision above. CLI: 11.2.3.0. libsodium.so.23 and libsecp256k1.so.2 resolved from the isolated prefix; no missing shared libraries were reported. blst was statically installed. The working tree was clean. Build footprint: Cabal 3.1G, GHCup 2.6G, node build directory 369M; root free space remained 19G at reported precision.

## 8. Tests and reproducibility limitations

Run the upstream node suite before modifying source; verify target names against the selected checkout:

```bash
cabal test cardano-node:test:cardano-node-test "${flags[@]}" --test-show-details=direct
```

No automated suite result was supplied. Do not mark it passed. Functional Devnet evidence is recorded in [enirwa-devnet.md](enirwa-devnet.md). The commands reproduce the observed approach, not a fully audited clean-machine build; capture OS package versions, Cabal solver plan and binary hashes for future release reproducibility. Four parallel jobs were selected to limit impact on other workloads.

## References

- [Pinned Cardano Node source](https://github.com/IntersectMBO/cardano-node/tree/938cba990357ae7c4b7f95c8f75dd9d31174bbeb)
- [Cardano installation guide](https://developers.cardano.org/docs/get-started/cardano-node/installing-cardano-node/)
- [GHCup](https://www.haskell.org/ghcup/)
- [Pinned iohk-nix](https://github.com/input-output-hk/iohk-nix/tree/74bae4f8427769ac0952b245b362f9e05520170c)
