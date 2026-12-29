# Judecoin

The current software release is **Judecoin Core v4.1.0**. Mainnet runs **protocol v17**.

For mainnet nodes and the command-line wallet, we recommend downloading the [official Judecoin release packages](https://github.com/Judecoin/judecoin/releases/tag/v4.1.0).

[Download a wallet](https://www.judecoin.info/downloads) · [Mainnet status](https://judeblock.io/statistics) · [Service Node guide](https://www.judecoin.info/service-nodes) · [Release notes](https://github.com/Judecoin/judecoin/releases)

## About Judecoin

Judecoin is a privacy-focused digital payment network. JUDE is the network's native asset, used for transfers, Service Node stakes and block rewards.

Mainnet uses [Pulse Proof of Stake (PoS)](https://www.judecoin.info/consensus-evolution). In each round, one Service Node proposes a block and the other selected Service Nodes verify and sign it. The target block interval is three minutes.

## Table of Contents

- [About Judecoin](#about-judecoin)
- [Development Resources](#development-resources)
- [Community Channels](#community-channels)
- [Documentation](#documentation)
- [Vulnerability Response](#vulnerability-response)
- [Research](#research)
- [Announcements](#announcements)
- [Translations](#translations)
- [Coverage](#coverage)
- [Introduction](#introduction)
- [About This Project](#about-this-project)
- [Supporting the Project](#supporting-the-project)
- [License](#license)
- [Contributing](#contributing)
- [Scheduled Software Upgrades](#scheduled-software-upgrades)
- [Release Staging Schedule and Protocol](#release-staging-schedule-and-protocol)
- [Compiling Judecoin from Source](#compiling-judecoin-from-source)
- [Installing Judecoin from a package](#installing-judecoin-from-a-package)
- [Running judecoind](#running-judecoind)
- [Internationalization](#internationalization)
- [Using Tor](#using-tor)
- [Pruning](#pruning)
- [Debugging](#debugging)
- [Known Issues](#known-issues)

## Development Resources

- Website: [judecoin.info](https://www.judecoin.info/)
- Community news: [github.com/Judecoin/information](https://github.com/Judecoin/information/tree/main/community-news)
- GitHub: [github.com/Judecoin/judecoin](https://github.com/Judecoin/judecoin)
- Block Explorer Ⅰ: [judeblock.org](https://www.judeblock.org/)
- Block Explorer Ⅱ: [judeblock.net](https://www.judeblock.net/)
- Block Explorer Ⅲ: [judeblock.io](https://judeblock.io/)

## Community Channels

- Discord: [discord.gg/wcwXGJPyha](https://discord.gg/wcwXGJPyha)
- Telegram Announcements: [t.me/JudecoinOfficial](https://t.me/JudecoinOfficial)
- Telegram Community: [t.me/JudecoinCommunity](https://t.me/JudecoinCommunity)
- X: [x.com/judecoin_](https://x.com/judecoin_)
- YouTube: [youtube.com/@Judecoin-Community](https://www.youtube.com/@Judecoin-Community)

## Documentation

- [Judecoin Wallet Resources and Downloads](https://github.com/Judecoin/wallet)
- [PoS Evolution and Service Node Documentation](https://github.com/Judecoin/pos-evolution)
- [Service Node registration, maintenance and recovery](https://www.judecoin.info/service-nodes)
- [Wallet and Service Node security](https://www.judecoin.info/security)

## Vulnerability Response

Responsible disclosure is encouraged.

If you discover a potential vulnerability, contact the maintainers through the Judecoin community channels to arrange a private report. For general software issues, use the repository's [issue tracker](https://github.com/Judecoin/judecoin/issues).

Please do not publicly disclose sensitive vulnerabilities before they have been reviewed. Remove recovery phrases, private keys and credentials from logs, screenshots and debugging output before sharing them.

## Research

Judecoin research and development may include work related to privacy, cryptography, protocols, fungibility, network behavior, wallet tools, and Service Node operation.

For roadmap-related research and development directions, please refer to the [Judecoin Roadmap](https://www.judecoin.info/roadmap).

Researchers, developers, and contributors are welcome to review the codebase, discuss technical improvements, and submit relevant contributions.

## Announcements

For software updates, release notes and upgrade information, follow [GitHub Releases](https://github.com/Judecoin/judecoin/releases) and [Judecoin Community News](https://www.judecoin.info/community-news).

Users, wallet operators, node operators and service providers should keep their software updated according to the guidance for each release. Service Node operators should also consult the [operator guide](https://www.judecoin.info/service-nodes).

## Translations

Judecoin wallet tools support multiple languages. Translation support and localization behavior may vary by wallet type and software release.

To help with translations, see the [command-line internationalization guide](docs/README.i18n.md).

## Coverage

Run these targets from the repository root. See the [test guide](tests/README.md) for prerequisites and instructions. Use separate build directories to avoid reusing cached CMake settings.

| Command | Purpose |
| --- | --- |
| `make release-test` | Build the Release configuration and run the tests. |
| `make coverage` | On supported toolchains, build the Debug configuration with coverage instrumentation and run the tests. Generate the coverage report separately. |

## Introduction

Judecoin envisions a future where privacy is effortless. From private digital currency to secure messaging and anonymity at the network level, that vision extends to how people pay, communicate and use online services in their daily lives.

Judecoin is a privacy-focused cryptocurrency and blockchain network built for private digital payments, censorship-resistant value transfer and decentralized participation. Users can control their own funds and help maintain the network.

When you pay a merchant, the merchant needs to confirm that the payment arrived, and nodes need to verify that the transaction is valid. Judecoin lets them do so without requiring you to disclose your other purchases and transfers to the public.

JUDE is the native currency of the Judecoin network. Users can hold, send and receive JUDE through a wallet or stake JUDE to participate in Service Node operations. Under Proof of Stake, Service Nodes propose and verify blocks and earn rewards in JUDE according to the protocol rules.

Work on the wider Judecoin ecosystem includes improving wallet infrastructure, researching atomic swaps and cross-chain value transfers, and developing network privacy tools. The goal of atomic swaps is to let two people exchange assets on different blockchains directly without entrusting their funds to a third party.

**Privacy**

Judecoin uses cryptography to limit the transaction information visible on the public blockchain. This makes it harder for observers to link payments through public records, helping protect a customer's purchase history, a merchant's receipts and the financial details of everyday transfers.

**Security**

Wallets use private keys to sign transactions. Nodes in the peer-to-peer network independently verify transactions and blocks against the consensus rules. Back up your wallet recovery information carefully and store the backup in a secure location to prevent unauthorized access.

**Censorship resistance**

Users can send JUDE directly to one another without relying on banks, payment platforms or other centralized intermediaries to approve or process transfers. Nodes determine whether a transaction is valid by applying the same protocol rules.

**Decentralization**

Anyone can run a Judecoin node and independently verify the integrity of the blockchain. Community members can also stake JUDE, operate Service Nodes, develop wallets and open-source tools, research the protocol or improve the documentation. These independent contributions help sustain the network over time.

## About This Project

This repository contains public Judecoin daemon and wallet sources, network components, build files and technical documentation. The [license](LICENSE) sets out the terms of use and redistribution.

The complete source code for the **Judecoin Core v4.1.0** release packages is not yet available in this repository. GitHub generates source archives from the public code at the corresponding tag. Mainnet users can download the [official release packages](https://github.com/Judecoin/judecoin/releases/tag/v4.1.0) directly.

The source build, testing and debugging instructions below are for development. Use an isolated environment with separate data directories and test wallets.

**Contributions to Judecoin's code and documentation are welcome.** Discuss larger changes with the maintainers before opening a pull request. Explain why the change is needed and how you tested it.

## Supporting the Project

Judecoin is a community-supported open-source project.

Before donating, verify the address below through official Judecoin channels. Check the recipient address and amount in your wallet before confirming the transfer.

**Judecoin donation address**

`J6GX4gh7ix1ft9xVvUci45cTPFPjaRihnNQ7Y8kRvAxCNGVh6Fw8Hw83aJ8hFZyYtvB2CBaBfNKK3gSr4zJkqox1Jm2TiLF`

## License

[![License](https://img.shields.io/badge/license-BSD3-blue.svg)](https://opensource.org/license/BSD-3-Clause)

Judecoin uses the [BSD 3-Clause License](LICENSE). See the license file in the repository root for the full terms.

Copyright (c) 2014-2026 The Judecoin Project.

Portions Copyright (c) The Cryptonote developers.

## Contributing

Read the [contribution guidelines](docs/CONTRIBUTING.md) before submitting changes.

You can improve documentation, report issues, test releases or submit code.

Describe the change clearly and include the relevant software version and platform.

## Scheduled Software Upgrades

Judecoin uses protocol upgrades (hard forks) to introduce new rules across the network. Users, node operators and service providers should follow the announced activation height, network and software requirements for each upgrade.

Block dates are in UTC. Protocol versions come from mainnet block headers. The software versions for each period are listed in chronological order and link to release notes, announcements or download records.

| Mainnet height | Block&nbsp;date&nbsp;(UTC) | Protocol | Minimum software version | Related releases | Details |
| ---: | --- | --- | --- | --- | --- |
| [1](https://www.judeblock.net/api/block/1) | 2021-10-01 | v14 | — | Linux&nbsp;wallet<br>[v0.1.2.0](https://github.com/Judecoin/information/blob/main/community-news/2021/About%20the%20Linux%20Wallet%20Upgrade%20Announcement-20211001.md)<br>[v0.1.2.1](https://github.com/Judecoin/information/blob/main/community-news/2021/Announcement%20on%20the%20Release%20of%20the%20New%20Wallet%20and%20the%20Launch%20of%20the%20Windows%20Wallet-20211113.md) | The Linux wallet was v0.1.2.0 at launch. The November 13 announcement lists v0.1.2.1. |
| [332,300](https://www.judeblock.net/api/block/332300) | 2023-08-23 | v15 | — | [v0.2.0.0](https://github.com/Judecoin/judecoin/releases/tag/v0.2.0.0)<br>[v0.2.1.0](https://github.com/Judecoin/judecoin/releases/tag/v0.2.1.0)<br>[v0.2.1.1](https://github.com/Judecoin/judecoin/releases/tag/v0.2.1.1)<br>[v0.2.1.2](https://github.com/Judecoin/judecoin/releases/tag/v0.2.1.2)<br>[v0.2.2.0](https://github.com/Judecoin/judecoin/releases/tag/v0.2.2.0)<br>[v0.2.2.1](https://github.com/Judecoin/judecoin/releases/tag/v0.2.2.1) | The project published [v0.2.0.0 packages](https://github.com/Judecoin/information/commit/9352041a17c61dd5ba6f9add94fff738f89a3803) on the day v15 took effect. A February 2026 announcement also refers to mainnet version [v3.0.0](https://github.com/Judecoin/information/blob/main/community-news/2026/Judecoin%20Lab%20update-20260214.md). |
| [795,250](https://www.judeblock.net/api/block/795250) | 2026-04-22 | v16 | — | [v3.1.0](https://github.com/Judecoin/wallet/commit/07f271ee194f792f939eef5e893dcba2f1f8f7a6)<br>[v3.1.1](https://github.com/Judecoin/information/blob/main/community-news/2026/Judecoin%20Lab%20update-20260424.md)<br>[v3.1.2](https://github.com/Judecoin/judecoin/releases/tag/v3.1.2)<br>[v3.2.0](https://github.com/Judecoin/judecoin/releases/tag/v3.2.0) | The network entered the hybrid PoW and PoS phase. On April 24, the project advised Service Node operators to upgrade to v3.1.1 and register again. |
| [882,300](https://www.judeblock.net/api/block/882300) | 2026-10-22 | v17 | — | [v4.0.0](https://github.com/Judecoin/judecoin/releases/tag/v4.0.0)<br>[v4.1.0](https://github.com/Judecoin/judecoin/releases/tag/v4.1.0) | With v4.0.0, Service Nodes took over block production under Pulse Proof of Stake. v4.1.0 fixed a shared-node voting issue. |

A dash indicates that no minimum software version is specified here. The recommended mainnet release is [Judecoin Core v4.1.0](https://github.com/Judecoin/judecoin/releases/tag/v4.1.0), published on 2026-10-30.

See [project announcements](https://www.judecoin.info/community-news) for the next upgrade's schedule, activation height and recommended version.

## Release Staging Schedule and Protocol

Maintainers coordinate the release branch and testing period for each protocol upgrade. Before backporting a fix from `master`, confirm the target branch and schedule with the maintainers.

Submit applicable bug fixes to both the development and release branches as directed by the maintainers. Optimizations and new features that require extensive review and testing should generally remain on the development branch.

Before release, use the [release checklist](docs/RELEASE_CHECKLIST.md) to confirm version numbers, upgrade plans, build artifacts, test results and user notifications.

## Compiling Judecoin from Source

### Dependencies

The table lists required and optional build dependencies.
Package names vary by distribution and release. A dash in the minimum version column means the
[top-level build](CMakeLists.txt) sets no explicit minimum version.
A dash in a package column means no package name is listed here.
"Vendored" includes Git submodules. The build uses a mix of system libraries,
bundled sources and dependencies built by [depends](contrib/depends/README.md).
For static linking, check that the required library archives (`.a`) are
available. Some distribution packages include only shared libraries (`.so`).

| Dependency | Minimum | Vendored | Debian/Ubuntu | Arch | Void | Fedora | Optional | Purpose |
| ------------ | ------------- | -------- | -------------------- | ------------ | ------------------ | ------------------- | -------- | --------------- |
| Git | — | No | `git` | `git` | `git` | `git` | No | Checkout and submodules |
| GCC / Clang | C11, C++17 | No | `build-essential` | `base-devel` | `base-devel` | `gcc` + `gcc-c++` | No | C/C++ compiler |
| CMake | 3.10 | No | `cmake` | `cmake` | `cmake` | `cmake` | No | Build configuration |
| pkg-config | — | No | `pkg-config` | `base-devel` | `base-devel` | `pkgconf-pkg-config` | No | Library discovery |
| Boost | 1.62 | No | `libboost-all-dev` | `boost` | `boost-devel` | `boost-devel` | No | C++ libraries |
| OpenSSL | — | No | `libssl-dev` | `openssl` | `openssl-devel` | `openssl-devel` | No | TLS, SHA-256 |
| libzmq | — | No | `libzmq3-dev` | `zeromq` | `zeromq-devel` | `zeromq-devel` | No | ZeroMQ library |
| OpenPGM [2] | — | No | `libpgm-dev` | `libpgm` | — | `openpgm-devel` | Yes | For ZeroMQ |
| libnorm [2] | — | No | `libnorm-dev` | — | — | — | Yes | For ZeroMQ |
| libunbound | — | No | `libunbound-dev` | `unbound` | `unbound-devel` | `unbound-devel` | No | DNS resolver |
| miniupnpc | — | Yes | `libminiupnpc-dev` | `miniupnpc` | `miniupnpc-devel` | `miniupnpc-devel` | No | UPnP |
| libsodium | — | No | `libsodium-dev` | `libsodium` | `libsodium-devel` | `libsodium-devel` | No | Cryptography |
| libunwind | — | No | `libunwind-dev` | `libunwind` | `libunwind-devel` | `libunwind-devel` | Yes | Stack traces |
| liblzma | — | No | `liblzma-dev` | `xz` | `liblzma-devel` | `xz-devel` | Yes | For libunwind |
| libreadline | — | No | `libreadline-dev` | `readline` | `readline-devel` | `readline-devel` | Yes | Input editing |
| ldns | — | No | `libldns-dev` | `ldns` | `libldns-devel` | `ldns-devel` | Yes | DNS utilities |
| expat | — | No | `libexpat1-dev` | `expat` | `expat-devel` | `expat-devel` | Yes | XML parsing |
| GTest | — | No | `libgtest-dev` [1] | `gtest` | `gtest-devel` | `gtest-devel` | Yes | Test suite |
| Python | 3 | No | `python3` | `python` | `python3` | `python3` | Yes | Functional tests |
| Doxygen | — | No | `doxygen` | `doxygen` | `doxygen` | `doxygen` | Yes | Documentation |
| Graphviz | — | No | `graphviz` | `graphviz` | `graphviz` | `graphviz` | Yes | Documentation |
| lrelease | — | No | `qt6-l10n-tools` | `qt6-tools` | `qt6-tools` | `qt6-linguist` | Yes | Translations |
| libhidapi | — | No | `libhidapi-dev` | `hidapi` | `hidapi-devel` | `hidapi-devel` | Yes | Hardware wallet |
| libusb | — | No | `libusb-1.0-0-dev` | `libusb` | `libusb-devel` | `libusbx-devel` | Yes | Hardware wallet |
| libprotobuf | — | No | `libprotobuf-dev` | `protobuf` | `protobuf-devel` | `protobuf-devel` | Yes | Hardware wallet |
| protoc | — | No | `protobuf-compiler` | `protobuf` | `protobuf` | `protobuf-compiler` | Yes | Hardware wallet |
| libudev | — | No | `libudev-dev` | `systemd` | `eudev-libudev-devel` | `systemd-devel` | Yes | Hardware wallet |

[1] For tests, [CMake](tests/CMakeLists.txt) expects the GoogleTest source
tree at `external/gtest`. Installing `libgtest-dev` alone does not populate
that path. Debian packages may already [include compiled libraries](https://packages.debian.org/bookworm/amd64/libgtest-dev/filelist).
Do not move files manually into `/usr/lib`.

[2] Install the development packages for OpenPGM or libnorm if your ZeroMQ
build requires them, particularly for static linking.

The project declares CMake 3.10 as its minimum. Some examples below require
a newer version of CMake. The `--parallel` option requires 3.12,
the `-S` and `-B` syntax requires 3.13, and `cmake --build --verbose`
requires 3.14. Use CMake 3.14 or later for all three features.

Tests that use CMake's [FindPython3](https://cmake.org/cmake/help/latest/module/FindPython3.html)
require CMake 3.12 or later with the standard modules. For translations, check
that `lrelease` is on the search path or set `LRELEASE_PATH` to its directory.
On older distributions the package may be `qttools5-dev-tools` or `qt5-tools`.

On Debian or Ubuntu, install the build dependencies and the optional
packages you need. The following example includes tests, documentation,
translations and hardware wallet libraries.

```bash
sudo apt update
sudo apt install git build-essential cmake pkg-config libboost-all-dev libssl-dev \
  libzmq3-dev libunbound-dev libsodium-dev libminiupnpc-dev libunwind-dev \
  liblzma-dev libreadline-dev libldns-dev libexpat1-dev libgtest-dev python3 \
  doxygen graphviz libpgm-dev libnorm-dev qt6-l10n-tools libhidapi-dev \
  libusb-1.0-0-dev libprotobuf-dev protobuf-compiler libudev-dev
```

On macOS, install the Xcode Command Line Tools and Homebrew. From the root
of the checkout, use the provided [Brewfile](contrib/brew/Brewfile).
Check any unavailable formulae against your Homebrew version.

```bash
brew update && brew bundle --file=contrib/brew/Brewfile
```

On a supported FreeBSD release, check the package names with `pkg search`
and install the build dependencies as root. Use `gmake` for the top-level
Makefile.

```bash
pkg install git gmake cmake pkgconf boost-libs libzmq4 libsodium unbound miniupnpc
```

### Cloning the repository

Clone recursively to pull in the required submodules.

```bash
git clone --recursive https://github.com/Judecoin/judecoin.git
```

From the parent directory of a new or existing clone, enter the repository
and check the submodules. Skip `cd judecoin` if you are already there.
Update the submodules again after switching revisions.

```bash
cd judecoin
git submodule update --init --recursive
git submodule status --recursive
```

Git records revisions for `miniupnp`, `randomx`, `rapidjson` and `supercop`.
The `unbound` and `trezor-common` entries in [.gitmodules](.gitmodules)
have no corresponding submodule commits in this tree. Automatic source
archives may omit submodule contents.

### Build instructions

Judecoin uses the CMake build system and a top-level [Makefile](Makefile) that
invokes CMake commands as needed. These commands describe the public
development tree.

#### On Linux and macOS

* Install the dependencies and open the repository root. If you are already
  in the checkout, skip the first line. Record the commit before building.

    ```bash
    cd judecoin
    git rev-parse HEAD
    git submodule update --init --recursive
    make USE_SINGLE_BUILDDIR=1 release
    ```

    To work on a particular revision, use `git checkout --detach <commit>`
    before recording the commit and updating submodules. Use `git checkout master` for the local
    development branch. It may contain changes incompatible with release software.

    If your machine has several cores and enough memory, enable
    a parallel build with `make -j2 USE_SINGLE_BUILDDIR=1 release`. As a
    starting estimate, allow one core and about 2 GB of RAM per job.
    Reduce the job count if memory is limited.

    If CMake reports an unknown command, check that the dependency and wallet
    sources use matching function names. The pinned [wallet backend dependency](https://github.com/monero-project/supercop/blob/633500ad8c8759995049ccd022107d1fa8a1bbc9/functions.cmake)
    exports `monero_crypto_*` functions. The [wallet build](src/crypto/wallet/CMakeLists.txt)
    calls `jude_crypto_*` functions, so configuration can stop at this step.

* With `USE_SINGLE_BUILDDIR=1`, the resulting executables can be found in
  `build/release/bin`. A normal Git checkout otherwise uses
  `build/<system>/<branch-or-revision>/release/bin`. The Makefile normalizes
  the directory name. Use separate build directories for different revisions.

* For a checkout in `$HOME/judecoin`, add
  `PATH="$PATH:$HOME/judecoin/build/release/bin"` to `.profile` if you want
  the single-directory build on your search path. Check which executable
  your shell resolves before use.

* Inspect the program options with `./build/release/bin/judecoind --help`.
  The `--detach` option runs the daemon in the background. Keep development
  builds isolated from mainnet, existing databases and real wallets.

* **Tests (optional).** Use an isolated environment and a separate checkout for test builds. The test target uses the same build directory as the regular release target.

    ```bash
    make USE_SINGLE_BUILDDIR=1 release-test
    ```

    Plain `make` selects `release-all`, which builds tests without running
    them. Check which tests are registered with `ctest -N` in the build directory.
    `core_tests` may take a few hours to complete.

    If the test build fails, check that `external/gtest` is populated and
    the configured filename `scaling_2026.cpp` matches the file in your
    checkout. The current tree contains `scaling_2021.cpp`. If RPC tests cannot
    find `juded`, check that the launcher points to the built `judecoind` executable.

* **Debug build (optional).** Build binaries suitable for debugging.

    ```bash
    make USE_SINGLE_BUILDDIR=1 debug
    ```

* **Static build (optional).** Request static linking where supported.

    ```bash
    make USE_SINGLE_BUILDDIR=1 release-static
    ```

    Use a fresh Release build directory when changing static or test options
    to avoid reusing cached settings. If a dependency needs position-independent
    code, you may need to rebuild its static library with `-fPIC`. Refer to
    the dependency's build instructions and check the final runtime dependencies.

* **Documentation (optional).** Generate HTML in `doc/html` (omit `HAVE_DOT=YES` if `graphviz` is not installed).

    ```bash
    HAVE_DOT=YES doxygen Doxyfile
    ```

#### On the Raspberry Pi

The original Raspberry Pi Zero instructions used a minimal Raspbian Stretch
image dated 2017-09-07 or later. Stretch and Jessie are [archived releases](https://www.debian.org/releases/).
For new builds use a maintained Raspberry Pi OS image with a C++17 toolchain.
For Raspbian Jessie, [see the historical notes below](#note-for-raspbian-jessie-users).

* Refresh the package index with `sudo apt-get update`. Review available
  upgrades before running `sudo apt-get upgrade`.

* Install the dependencies for Judecoin from the Debian column in the table above.

* On older images using [dphys-swapfile](https://manpages.debian.org/bookworm/dphys-swapfile/dphys-swapfile.8.en.html),
  the original low-memory setup used a 2 GB swap file. Check free space and
  available RAM before disabling swap. Record the original setting.

    ```bash
    sudo /etc/init.d/dphys-swapfile stop
    sudo nano /etc/dphys-swapfile
    ```

    Set `CONF_SWAPSIZE=2048` in the file, save it and restart the service.

    ```bash
    sudo /etc/init.d/dphys-swapfile start
    swapon --show
    ```

    On systems using a different swap manager, follow the OS documentation.
    Heavy swapping can shorten the life of an SD card.

* If an external disk draws power from USB, check the board's
  [power budget](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
  to avoid disk errors during synchronization. Use a powered hub or a drive
  with its own supply when needed. The old `max_usb_current=1` setting in
  `/boot/config.txt` applied only to certain older boards.

* Clone Judecoin and record the revision.

    ```bash
    git clone --recursive https://github.com/Judecoin/judecoin.git
    cd judecoin
    git rev-parse HEAD
    ```

* Build with one job on memory-constrained devices.

    ```bash
    make -j1 USE_SINGLE_BUILDDIR=1 release
    ```

* An early Raspberry Pi build took 4–6 hours. Times vary with the board, storage,
  compiler and available memory.

* The resulting executables can be found in `build/release/bin`.

* For a checkout in your home directory, you can add
  `PATH="$PATH:$HOME/judecoin/build/release/bin"` to `.profile`.

* Check `./build/release/bin/judecoind --help` before considering
  `--detach` for an isolated development instance.

* Restore the original swap setting after the build if appropriate. Remove
  temporary Boost sources only after confirming the installed libraries and
  headers are in a separate directory.

#### Note for Raspbian Jessie users

These historical steps describe a Raspberry Pi 2 with a minimal Raspbian
Jessie image. Jessie's packaged Boost is too old for this tree. A newer Boost
alone does not supply the required CMake version or C++17 compiler.

* With a working package archive, the original setup used `sudo apt-get update`
  and `sudo apt-get upgrade`. For systems still using `dphys-swapfile`,
  follow the same memory and disk checks as above.

    ```bash
    sudo /etc/init.d/dphys-swapfile stop
    sudo nano /etc/dphys-swapfile
    ```

    Save `CONF_SWAPSIZE=2048` in the configuration file, then restart the service.

    ```bash
    sudo /etc/init.d/dphys-swapfile start
    ```

* Install the other dependencies, omitting `libunwind` and `libboost-all-dev`
  for this legacy setup. The following example also needs `wget` and `bzip2`.

* The historical example used [Boost 1.72.0](https://www.boost.org/releases/1.72.0/).
  Use a separate installation prefix to avoid removing system Boost packages.
  Verify the [archive checksum](https://archives.boost.io/release/1.72.0/source/boost_1_72_0.tar.bz2.json) before extracting it.

    ```bash
    cd "$HOME"
    wget https://archives.boost.io/release/1.72.0/source/boost_1_72_0.tar.bz2
    echo '59c9b274bc451cf91a9ba1dd2c7fdcaf5d60b1b3aa83f2c9fa143417cc660722  boost_1_72_0.tar.bz2' | sha256sum -c -
    ```

    Continue only if the checksum matches.

    ```bash
    tar xjf boost_1_72_0.tar.bz2
    cd boost_1_72_0
    ./bootstrap.sh --prefix="$HOME/opt/boost-1.72.0"
    ./b2 -j1 cxxflags=-fPIC cflags=-fPIC
    ```

* The original build took about 8 hours. Install the libraries with the
  same flags and point CMake to the chosen prefix.

    ```bash
    ./b2 -j1 cxxflags=-fPIC cflags=-fPIC install
    export BOOST_ROOT="$HOME/opt/boost-1.72.0"
    cd "$HOME"
    ```

* The older forced rebuild and installation took about another 4 hours.
  Reusing the same build flags avoids an unnecessary rebuild.

* From here, follow the [general Raspberry Pi instructions](#on-the-raspberry-pi)
  from the step that clones Judecoin.

### On Windows

For the Windows x64 binaries published with Judecoin Core v4.1.0, see the [release page](https://github.com/Judecoin/judecoin/releases/tag/v4.1.0). The following steps build the public source for development.

The [MSYS2 environment](https://www.msys2.org/) provides a POSIX-like shell. The MinGW-w64 toolchain builds native Windows applications that can run outside the shell when their required runtime libraries are available.

**Preparing the build environment**

* Install [MSYS2](https://www.msys2.org/) on a supported x64 Windows system. Open the **MSYS2 UCRT64** terminal from the Start menu. Use the same [environment](https://www.msys2.org/docs/environments/) for the compiler, CMake and libraries.

* [Update MSYS2](https://www.msys2.org/docs/updating/) with pacman. If the updater asks to close the terminal, reopen UCRT64 and run the command again to complete the upgrade.

    ```bash
    pacman -Syu
    ```

* Install Git, the UCRT64 toolchain, [CMake and Ninja](https://www.msys2.org/docs/cmake/), and the development libraries from the [UCRT64 package repository](https://packages.msys2.org/packages/?repo=ucrt64).

    ```bash
    pacman -S --needed git make mingw-w64-ucrt-x86_64-toolchain \
      mingw-w64-ucrt-x86_64-{cmake,ninja,pkgconf,boost,openssl,zeromq} \
      mingw-w64-ucrt-x86_64-{unbound,libsodium,miniupnpc,hidapi}
    ```

* For hardware wallet builds that need Protobuf and USB support, also install the corresponding development packages.

    ```bash
    pacman -S --needed mingw-w64-ucrt-x86_64-{protobuf,libusb}
    ```

* For a legacy 32-bit Windows target, use a separate i686 toolchain and matching libraries. MSYS2 has been phasing out its 32-bit environments. The cross-compilation examples below include a Win32 target.

**Cloning**

* Clone the repository recursively to include the submodules.

    ```bash
    git clone --recursive https://github.com/Judecoin/judecoin.git
    ```

**Building**

* Change to the cloned directory.

    ```bash
    cd judecoin
    ```

* To build a specific [tag](https://github.com/Judecoin/judecoin/tags), check it out and update its submodules. The example selects the public v4.1.0 source tag. Skip this step to keep the current revision.

    ```bash
    git checkout --detach refs/tags/v4.1.0
    git submodule update --init --recursive
    ```

* For a 64-bit release build, run these commands in UCRT64. Use a separate build directory for each target and configuration.

    ```bash
    cmake -S . -B build/win64/release -G Ninja -DCMAKE_BUILD_TYPE=Release -DSTATIC=ON -DARCH=default
    cmake --build build/win64/release --parallel 2
    ```

* After a successful build, look for the executables in `build/win64/release/bin`.

* **Optional** — To build with debugging information, select the Debug configuration.

    ```bash
    cmake -S . -B build/win64/debug -G Ninja -DCMAKE_BUILD_TYPE=Debug -DSTATIC=ON -DARCH=default
    cmake --build build/win64/debug --parallel 2
    ```

* Debug executables go in `build/win64/debug/bin`. For a 32-bit build, run the same release or debug commands in a configured i686 environment, replacing `win64` with `win32` in both paths. The compiler and libraries determine the architecture. Changing the directory name alone has no effect.

### On FreeBSD

Follow the Linux source build instructions above and use GNU Make (`gmake`) in place of the system make. Check package names against your FreeBSD release. A starting set of dependencies is shown below.

```bash
pkg install git gmake cmake pkgconf boost-libs libzmq4 libsodium unbound miniupnpc
```

From the repository root, run `gmake USE_SINGLE_BUILDDIR=1 release`. The executables go in `build/release/bin`. Check the FreeBSD package catalog for any third-party `judecoin-cli` port or package and confirm its maintainer and version before installing.

If LMDB reports `Failed to open lmdb environment: Function not implemented` inside a jail, check whether the jail permits System V semaphores. Where permitted, the jail administrator can use `sysvsem="new"` in the [jail configuration](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8) to give the jail its own semaphore namespace.

### On OpenBSD

Install the required packages for your OpenBSD release. For example, start with the following packages and check that CMake can locate the OpenSSL and Unbound development files.

```bash
pkg_add git cmake gmake zeromq libiconv boost libsodium miniupnpc
```

The `doxygen` and `graphviz` packages are optional. Install the `xbase` set if your packages require it. Python tests that import Requests need the matching Python package, typically `py3-requests`.

To build with static libraries, run `env BOOST_ROOT=/usr/local gmake release-static`. If the required static archives are unavailable, use `gmake release` in a fresh build directory.

A compiler running under a restrictive user memory limit can report the following error.

```
LLVM ERROR: out of memory
c++: error: unable to execute command: Abort trap (core dumped)
```

Check the [shell resource limits](https://man.openbsd.org/ksh.1) with `ulimit -a`. If the data limit is too low and the hard limit permits it, try `ulimit -S -d 2000000` (about 2 GB) in the build shell and retry with fewer parallel jobs.

### On NetBSD

Use [pkg_info](https://man.netbsd.org/pkg_info.1) to display a short description of each installed package in the list below. To check whether a particular package is installed, use a query such as `pkg_info -e 'cmake-[0-9]*'`. Install missing packages using `pkg_add` or your pkgsrc tree. Readline is optional and provides command-line editing.

```bash
pkg_info -c libexecinfo boost-headers boost-libs protobuf readline libusb1 zeromq git-base pkgconf gmake cmake libsodium unbound miniupnpc | more
```

Third-party dependencies usually live under `/usr/pkg/`. Adjust the prefix in the example for a custom installation. Clone the repository recursively, select the desired revision and update the submodules as above. Build from the repository root.

```bash
gmake USE_SINGLE_BUILDDIR=1 BOOST_ROOT=/usr/pkg LDFLAGS="-Wl,-R/usr/pkg/lib" release
```

With `USE_SINGLE_BUILDDIR=1`, executables go in `build/release/bin`. In a regular Git clone, omitting that setting gives a path such as `build/NetBSD/master/release/bin` on the master branch.

### On Solaris

Older Solaris toolchains may require GNU ld. If the system linker fails, install GNU binutils and configure CMake with the actual path to GNU ld. Check the verbose link command because some compiler drivers select the linker themselves.

```bash
mkdir -p build/release
cd build/release
cmake -DCMAKE_LINKER=/path/to/ld -DCMAKE_BUILD_TYPE=Release ../..
cmake --build . --verbose
cd ../..
```

### On Linux for Android (using Docker)

The [Android host configuration](contrib/depends/hosts/android.mk) targets API level 21. The [NDK recipe](contrib/depends/packages/android_ndk.mk) selects r27c and its Linux x86_64 toolchain. Use a Linux x86_64 build environment with the cross-compilation prerequisites below and `unzip`. These commands build native programs for Android. Packaging a wallet APK is a separate step.

From the repository root, select the appropriate ARM target.

```bash
# ARM 32-bit
make depends target=arm-linux-android
# ARM 64-bit
make depends target=aarch64-linux-android
```

To build inside Docker, set `ANDROID_BUILD_IMAGE` to a trusted Linux builder image containing those tools. The example mounts the source directory read-write and runs as the current user. For ARMv7, replace `target=aarch64-linux-android` in the command with `target=arm-linux-android`.

```bash
docker run --rm --user "$(id -u):$(id -g)" -e HOME=/tmp \
  -v "$PWD:/src" -w /src "$ANDROID_BUILD_IMAGE" \
  make depends target=aarch64-linux-android
```

The mounted directory retains the executables under `build/arm-linux-android/release/bin` or `build/aarch64-linux-android/release/bin` after the container exits.

### Building portable statically linked binaries

Many native builds optimize for the build machine's processor. The [Makefile](Makefile) provides a common target that passes `-DSTATIC=ON` and `-DARCH=default` to CMake. Run it with the compiler and static libraries for your target architecture.

```bash
make USE_SINGLE_BUILDDIR=1 release-static
```

For native Linux builds, use an x86_64 or i686 toolchain for the corresponding x86 target. On ARM, match the processor and ABI to ARMv8, ARMv7 or ARMv6. For ARMv6, use a compatible native toolchain or a dedicated toolchain file. The ARMv7 hard-float example below requires a newer CPU. For Windows, use the MinGW-w64 configuration above.

Static linking still depends on the availability of compatible archives. Check the resulting executable's runtime dependencies and test it on the oldest CPU and operating system you intend to support.

### Cross Compiling

On Linux, the [depends build system](contrib/depends/README.md) builds target libraries and generates a CMake toolchain file. Run the commands below from the repository root. A typical Debian or Ubuntu build host needs these tools in addition to the target-specific packages.

```bash
sudo apt install build-essential git cmake pkg-config python3 autoconf automake \
  libtool curl ca-certificates patch perl unzip xz-utils bzip2 bc
```

Choose one target. Package names are examples for APT-based distributions and may vary by release. For MinGW-w64, use matching GCC and G++ compilers with the POSIX thread model.

* `make depends target=x86_64-linux-gnu` for 64-bit Linux with a native x86_64 toolchain.
* `make depends target=x86_64-w64-mingw32` for 64-bit Windows with `g++-mingw-w64-x86-64`.
* `make depends target=x86_64-apple-darwin` for Intel macOS with `clang`, `llvm` and `lld`.
* `make depends target=arm64-apple-darwin` for Apple silicon macOS with `clang`, `llvm` and `lld`.
* `make depends target=i686-linux-gnu` for 32-bit Linux on an x86 host with `g++-multilib`.
* `make depends target=i686-w64-mingw32` for 32-bit Windows with `g++-mingw-w64-i686`.
* `make depends target=arm-linux-gnueabihf` for ARMv7 Linux with `g++-arm-linux-gnueabihf`.
* `make depends target=aarch64-linux-gnu` for ARMv8 Linux with `g++-aarch64-linux-gnu`.
* `make depends target=riscv64-linux-gnu` for 64-bit RISC-V Linux with `g++-riscv64-linux-gnu`.
* `make depends target=x86_64-unknown-freebsd` for 64-bit FreeBSD with `clang` and the FreeBSD sysroot.
* `make depends target=arm-linux-android` for 32-bit ARM Android with the NDK toolchain.
* `make depends target=aarch64-linux-android` for 64-bit ARM Android with the NDK toolchain.

The [Darwin recipe](contrib/depends/hosts/darwin.mk) specifies a macOS 11.0 SDK and deployment target. The [FreeBSD recipe](contrib/depends/packages/freebsd_base.mk) uses a FreeBSD 12.3 sysroot. Check the availability of these older toolchains and compatibility with the intended runtime.

The top-level `make depends` target sets `USE_DEVICE_TREZOR_MANDATORY=1`. Check that the required device support and target dependencies are available. For example, the Win64 build uses `contrib/depends/x86_64-w64-mingw32/share/toolchain.cmake` and writes executables to `build/x86_64-w64-mingw32/release/bin`.

On Windows, you can also use a Linux distribution such as Ubuntu under [Windows Subsystem for Linux](https://learn.microsoft.com/windows/wsl/install). Install the Linux build tools there and choose a Windows target to produce Windows executables.

Linux binaries can still link dynamically to libc. A binary built on a recent distribution may require newer glibc symbols than an older system provides. To support an older release, build against a compatible sysroot and test on that release.

## Installing Judecoin from a package

For mainnet, use the official [Judecoin Core v4.1.0 release](https://github.com/Judecoin/judecoin/releases/tag/v4.1.0). Choose the archive for your operating system. The [downloads page](https://www.judecoin.info/downloads) also lists desktop and mobile wallets.

* [Linux x64](https://github.com/Judecoin/judecoin/releases/download/v4.1.0/judecoin-linux-x64-v4.1.0.tar.bz2)
* [Windows x64](https://github.com/Judecoin/judecoin/releases/download/v4.1.0/judecoin-win-x64-v4.1.0.zip)

Find the downloaded filename in the [release metadata](https://api.github.com/repos/Judecoin/judecoin/releases/tags/v4.1.0). In the `digest` field, compare the 64 hexadecimal characters after `sha256:` with the hash printed by the command for your platform. Letter case does not matter. If the digest is missing or the values differ, stop before extracting the archive. A matching hash confirms that the file matches GitHub's record. It does not verify a publisher signature.

On Linux, check the archive in the download directory.

```bash
sha256sum judecoin-linux-x64-v4.1.0.tar.bz2
```

After checking the result, make sure the destination directory does not already exist, then extract the archive and confirm the version.

```bash
tar -xjf judecoin-linux-x64-v4.1.0.tar.bz2
cd judecoin-x86_64-linux-gnu-v4.1.0
./judecoind --version
```

On Windows, use PowerShell in the download directory.

```powershell
Get-FileHash .\judecoin-win-x64-v4.1.0.zip -Algorithm SHA256
```

Once the hashes match, make sure the archive's top-level directory does not already exist in the destination. Extract the ZIP file and check the version.

```powershell
Expand-Archive .\judecoin-win-x64-v4.1.0.zip -DestinationPath .
Set-Location .\judecoin-x86_64-w64-mingw32-v4.1.0
.\judecoind.exe --version
```

Both archives contain four programs. Windows filenames end in `.exe`.

| Program | Purpose |
| --- | --- |
| `judecoind` | Synchronize and validate the blockchain. Service Node operation requires additional configuration and registration. |
| `judecoin-wallet-cli` | Manage a wallet interactively. Start it in a second terminal after the daemon synchronizes. |
| `judecoin-wallet-rpc` | Provide wallet services to applications. Require authentication and restrict access to trusted local clients. |
| `judecoin-sn-keys` | Manage Service Node keys. Keep key files and any output containing private keys confidential. |

**Third-party packages.** Distribution packages are maintained separately. Availability and version vary. Check the package origin, maintainer and version before installing. The commands below query package metadata and do not establish that a Judecoin v4.1.0 package is available.

* Debian 12 (Bookworm) or later

    ```bash
    apt-cache policy judecoin
    ```

* Arch Linux

    ```bash
    pacman -Si judecoin
    ```

* Void Linux

    ```bash
    xbps-query -R judecoin
    ```

* Guix

    ```bash
    guix show judecoin
    ```

* macOS (Homebrew)

    ```bash
    brew info --formula judecoin
    ```

* Docker

    The repository [Dockerfile](Dockerfile) targets `x86_64-linux-gnu`. Use a clean, dedicated clone with its submodules. The builder runs Git inside the image, so the build context must include the clone’s `.git` directory. Make sure it contains no credentials or private configuration. The resulting image is for isolated development. Keep production databases, wallets and keys outside the build context and container.

    Choose one build command. The first uses all available cores. The second limits the build to one job to reduce peak memory use.

    ```bash
    docker build -t judecoin-dev .
    docker build --build-arg NPROC=1 -t judecoin-dev .
    ```

    Run one of these examples at a time. Both use the default non-root user, a dedicated Docker volume and an isolated network. The first runs in the foreground. The second runs in the background.

    ```bash
    docker run --rm -it --network none -v judecoin-dev-chain:/home/judecoin/.bitjudecoin judecoin-dev \
      --data-dir=/home/judecoin/.bitjudecoin --offline --restricted-rpc
    docker run -d --name judecoin-dev-node --network none -v judecoin-dev-chain:/home/judecoin/.bitjudecoin judecoin-dev \
      --data-dir=/home/judecoin/.bitjudecoin --offline --restricted-rpc --non-interactive
    ```

    The image uses `/home/judecoin/.bitjudecoin` for the chain and declares `/wallet` for wallet data. For bind mounts, give the container user write access to the dedicated host directories. Running as root changes file ownership and can leave data under `/root/.bitjudecoin`.

    The Dockerfile specifies P2P port `16060` and restricted RPC port `16063`. The examples override its startup arguments and publish no ports. The [Service Node guide](https://www.judecoin.info/service-nodes) assigns `16063` to Service Node communication. Check the actual listener and its role before publishing any port. Keep administrative RPC private.

    Allow space for source dependencies, intermediate objects and image layers. Build time and disk use depend on the host and cache. Blockchain storage is separate.

Packaging for your favorite distribution would be a welcome contribution!

## Running judecoind

For the official package, open a terminal in the extracted directory. Check the version and options before starting a new instance. Only one daemon should use a given data directory at a time. To run a regular node in the foreground on Linux, use the following commands.

```bash
./judecoind --help
./judecoind
```

On Windows, use `.\judecoind.exe --help` and `.\judecoind.exe` in PowerShell. Once synchronization is complete, start `./judecoin-wallet-cli` on Linux or `.\judecoin-wallet-cli.exe` on Windows from a second terminal in the same directory.

For a Linux background process, first check that the selected binary supports `--detach`. Use this command instead of the foreground command.

```bash
./judecoind --log-file judecoind.log --detach
```

For Service Node operation, follow the [official setup and recovery guide](https://www.judecoin.info/service-nodes). It covers the public IP, connectivity, synchronization, registration, staking and backups. Starting a regular node does not register it as a Service Node. Use `./judecoind status` to check synchronization and `./judecoind print_sn_status` to inspect a configured Service Node on Linux.

**Source builds.** With Unix Makefiles, CMake places the executables in the build directory's `bin/` subdirectory. From that build directory, inspect `./bin/judecoind --help`. For a development run, use a fresh data directory in an isolated environment.

```bash
./bin/judecoind --offline --data-dir ./judecoin-dev-data
```

Options can be specified on the command line or in a configuration file passed with `--config-file`. In the file, use one `argumentname=value` per line. Omit the leading dashes, for example `log-level=1`.

For systemd, the repository provides [judecoind.service](utils/systemd/judecoind.service) for `/etc/systemd/system/` and [judecoind.conf](utils/conf/judecoind.conf) for `/etc/`. The unit expects `/usr/bin/judecoind`, the `judecoin` user and group, and an accessible home directory. The sample config uses `/var/lib/judecoin` for data and `/var/log/judecoin/` for logs. Check ownership and paths before installation. The official Service Node example uses different paths. Keep the unit and configuration file together as a matched pair. With `Type=simple`, run in the foreground without `--detach`.

On macOS, if a locally built `judecoin-wallet-cli` or `judecoind` crashes during a refresh, check whether it supports `--max-concurrency 1`. Limiting concurrency can help diagnose the problem. The v4.1.0 Core release provides Linux and Windows packages only.

## Internationalization

See [README.i18n.md](docs/README.i18n.md) for translation files and instructions for updating the command-line tools' messages.

## Using Tor

> The public source includes experimental [Tor integration](docs/ANONYMITY_NETWORKS.md). In the mixed configuration, IPv4 carries block traffic and transactions received from peers. Tor can relay transactions submitted through local RPC. This does not route all traffic through Tor. A wallet connection to a daemon's onion RPC service is separate from the daemon's P2P connections.

The examples below describe the public source and assume an isolated test environment with Tor installed. Check the options, proxy settings and network policy for your binary and operating system before use. Do not assume that the examples cover Service Node traffic.

When using torsocks, review the following configuration parameters and environment variables.

* `--p2p-bind-ip 127.0.0.1` on the command line or `p2p-bind-ip=127.0.0.1` in `judecoind.conf` limits the IPv4 P2P listener to loopback. Check IPv6 and RPC listeners separately.
* `--no-igd` or `no-igd=1` disables UPnP port mapping.
* `DNS_PUBLIC=tcp` selects the DNS servers listed in [src/common/dns_utils.cpp](src/common/dns_utils.cpp). Use `DNS_PUBLIC=tcp://x.x.x.x` to specify a resolver by IPv4 address. Selecting TCP alone does not guarantee that DNS travels through Tor.
* `TORSOCKS_ALLOW_INBOUND=1` permits incoming connections. See the [Debian Bookworm torsocks manual](https://manpages.debian.org/bookworm/torsocks/torsocks.8.en.html) and check whether your local configuration already permits the required loopback connections before enabling this option. Keep wallet RPC on a private interface.
* When running torsocks with the [systemd service](utils/systemd/judecoind.service), omit `--detach`.
* When a wallet connects to a remote daemon through a local Tor proxy such as `127.0.0.1:9050`, use `--untrusted-daemon` unless you control and trust the remote service.

Example for a compatible daemon in the current directory, with local IPv4 listeners and a dedicated test directory.

```bash
DNS_PUBLIC=tcp torsocks ./judecoind --p2p-bind-ip 127.0.0.1 --no-igd \
    --rpc-bind-ip 127.0.0.1 --data-dir ./judecoin-tor-test
```

The [Tor helper script](contrib/tor/judecoin-over-tor.sh) expects an existing Tor installation. It writes its own configuration and starts both processes. Check its executable search path, onion addresses, port mappings and background mode before use.

### Using Tor on Tails

Tails restricts network connections, including some connections to local services. Check the current policy and the daemon's actual RPC listener before connecting a wallet. Do not create a firewall exception solely because the Docker example uses port `16063` for RPC. If local access is blocked, leave the firewall in place and review the Tails configuration.

If Persistent Storage is unlocked and the Persistent Folder feature is enabled, use a dedicated directory there. This example assumes a compatible binary and torsocks configuration. It does not change firewall rules.

```bash
DNS_PUBLIC=tcp torsocks ./judecoind --p2p-bind-ip 127.0.0.1 --no-igd \
    --rpc-bind-ip 127.0.0.1 --data-dir "$HOME/Persistent/judecoin-tor-test"
```

## Pruning

The full Judecoin blockchain data directory grows as new blocks are added. A pruned node stores less historical data and can serve only part of that history to other peers. Keep a full copy if your application needs complete historical records.

The public source defines the `--prune-blockchain` daemon option and the separate [`jude-blockchain-prune` utility](src/blockchain_utilities/CMakeLists.txt). The Linux and Windows packages for Core v4.1.0 do not include this utility. Before using the daemon option, check that the installed version lists it in `--help` and follow its release instructions.

- **Initial sync.** If supported, enable `--prune-blockchain` when starting the first sync in a new data directory. This avoids storing the full database locally before converting it.
- **Existing blockchain.** A compatible daemon can prune eligible data in place. The separate utility builds a pruned copy and then swaps database directories. Plan for enough space to hold both databases during that operation. In-place pruning may leave space available for reuse inside the database without immediately shrinking its file.

Before converting existing data, stop writes, make a consistent backup and test recovery on a separate copy. Check the tool version, network and database format. Never point a development build or an incompatible LMDB utility at a live mainnet database.

## Debugging

Use these instructions to diagnose installation failures, hangs and crashes. Record the operating system, release or source revision, build options and steps to reproduce the problem. Use the executable and debug symbols that match the failure. Reproduce problems with disposable data in an isolated environment. The examples use the public development build's `--offline` option. Check that your executable supports it before use.

Core dumps, logs and backtraces may contain private keys, credentials, wallet information and local paths. Keep them private and remove sensitive data before sharing any excerpts.

### Obtaining stack traces and core dumps on Unix systems

We generally use `gdb` (the GNU debugger) to obtain stack traces and `ulimit` to control the size of core dumps. The examples below assume a Linux shell. Other Unix systems may use different debuggers or crash handlers.

**If the process stalls**

Start the test binary. When it stops responding, identify the process ID of the affected instance. If several instances are running, check their paths and arguments before attaching.

```bash
pidof judecoind
```

Replace `PID` with one numeric process ID. Attaching a debugger temporarily pauses the process.

```bash
gdb /path/to/judecoind -p PID
```

In GDB, print the stack trace for every thread, detach and exit.

```text
thread apply all bt
detach
quit
```

**If the program crashes or reports a segmentation fault**

Check the current limit and the Linux core dump handler. If local policy permits, enable core dumps for the test process in the same shell before starting it.

```bash
ulimit -c
cat /proc/sys/kernel/core_pattern
ulimit -c unlimited
```

The limit applies to processes started from that shell. The configured `core_pattern` controls where a dump goes. A leading `|` routes it to a handler. A relative filename such as `core` or `core.%p` refers to the crashing process's working directory. Check available space and permissions. Changing the system-wide handler affects other programs.

Reproduce the crash. If the system writes a file, open it with the matching executable.

```bash
gdb /path/to/judecoind /path/to/dumpfile
```

Use `bt` to display the current thread's backtrace or `thread apply all bt` for every thread.

If systemd manages the core dumps, locate the correct entry by time, executable and process ID. Replace `PID` with the recorded process ID.

```bash
coredumpctl list judecoind
coredumpctl info PID
coredumpctl debug PID
```

Older versions may use `coredumpctl gdb PID`. See the [coredumpctl manual](https://www.freedesktop.org/software/systemd/man/latest/coredumpctl.html) for the commands supported by your installation.

#### To run Judecoin within GDB

Start with `gdb /path/to/judecoind`. To pass command-line options, put `--args` before the executable and its arguments.

```bash
gdb --args /path/to/judecoind --offline --data-dir /path/to/test-data
```

Type `run` at the GDB prompt. If the process stops, use `bt` to inspect the current stack. See the [GDB manual](https://www.sourceware.org/gdb/current/onlinedocs/gdb.html/Invoking-GDB.html) for more invocation options.

### Analysing memory corruption

Two tools are useful for investigating memory errors. Use separate builds and disposable test data for each.

#### ASan

Configure a fresh Debug build with `-DSANITIZE=ON`. The [CMake configuration](CMakeLists.txt) enables AddressSanitizer and UndefinedBehaviorSanitizer on compatible toolchains.

```bash
cmake -S . -B build/asan -DCMAKE_BUILD_TYPE=Debug -DSANITIZE=ON
cmake --build build/asan --parallel 2
```

Reproduce the problem using the instrumented executable. Expect additional CPU and memory use. Save the first diagnostic and its stack trace, together with the compiler version and build options.

#### Valgrind

Install Valgrind and use a Debug build with symbols and without sanitizer instrumentation.

```bash
valgrind --tool=memcheck /path/to/judecoind --offline --data-dir /path/to/test-data
```

Execution can be much slower under Valgrind. Start with a small, repeatable case and inspect the first reported memory error.

### LMDB

The following steps build on guidance from @HYC for diagnosing suspected blockchain database corruption.

Work on a consistent, offline copy. Use LMDB tools that match the database format used by the daemon that created it. If a tool reports `MDB_VERSION_MISMATCH`, check compatibility before proceeding. A version mismatch alone does not establish corruption.

The bundled LMDB source provides `mdb_stat` and `mdb_dump`. They are separate from the normal daemon build. To build them from the repository root, use the following command.

```bash
make -C external/db_drivers/liblmdb mdb_stat mdb_dump
```

If these tools match the database, point them at the copy's LMDB environment directory. Replace the example path with the directory containing the copied data file.

```bash
DB_COPY=/path/to/offline-copy/lmdb
external/db_drivers/liblmdb/mdb_stat -ea "$DB_COPY"
```

The `-e` option prints environment information and `-a` includes all named tables. Check the entry counts for `blocks`, `block_heights` and `block_info` against the same chain state. Counts are a starting point for diagnosis.

For closer inspection, dump the relevant tables. The output can be large and should stay private.

```bash
external/db_drivers/liblmdb/mdb_dump -s blocks "$DB_COPY"
external/db_drivers/liblmdb/mdb_dump -s block_info "$DB_COPY"
```

In the default hexadecimal format, the data section contains alternating key and value lines. The [LMDB implementation](src/blockchain_db/lmdb/db_lmdb.cpp) uses different key layouts for these tables, including duplicate-sorted records. Compare logical block heights and metadata according to the applicable schema. A literal line-by-line key comparison can be misleading.

## Known Issues

### Protocols

#### Socket-based

A process on the same machine may be able to reach services bound to `localhost` or `127.0.0.1`. Treat local applications and remote clients as separate trust boundaries.

- Run `judecoind` on a secured host. Prefer a dedicated machine and a dedicated, unprivileged service account.
- Avoid browsing the web, opening email links or loading untrusted content on the node host. Other applications on that machine may be able to reach local interfaces.
- For public remote nodes, expose only a restricted RPC listener. The public source supports `--restricted-rpc`. Check the installed binary's options, bind addresses and actual access controls. Keep administrative RPC and wallet RPC private.
- Review firewall rules and proxy settings whenever a listener changes. Verify the effective permissions from the intended client network.

#### Blockchain-based

A transfer can appear in a wallet before it becomes spendable. Unlock conditions can depend on the transaction, the output type and the network rules that applied when it was created.

Use `show_transfers` in the command-line wallet to inspect a payment. Check the confirmations, unlock information and unlocked balance before treating the funds as available. Where the wallet displays a remaining block count, the corresponding time is an estimate. Block intervals can vary.
