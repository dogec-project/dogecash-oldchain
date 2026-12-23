![DogeCash Oldchain Core repository](assets/dogecash-wallet-staking-proof-of-stake-desktop-app-banner.png)

# DogeCash Oldchain Core

The legacy DogeCash Core source repository for the old DOGEC chain, kept for history and reference.

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


> The downloads above are the companion DogeCash Wallet desktop app; current wallet builds live in the dogecash-wallet repository.

## What this repository does

The dogecash-oldchain repository keeps the C++ source tree of the earlier DogeCash Core wallet for the old DOGEC chain. It contains the node, the wallet, the build system and the support scripts from that period, preserved so the history of the project stays readable. The code follows the Bitcoin Core and Dash lineage that DogeCash was built on, with proof of stake, masternode support and the chain parameters of the old network. It is a source repository and a reference archive, not the place where current installers are published. Current wallet releases, the repair view, the fork warning, SHIELD transactions, exchange screens and bank cash-out live in the companion dogecash-wallet repository.

## Who uses it

Developers and researchers use this repository to compare the old chain rules with the current ones, to read the original masternode and staking code, and to keep build notes and scripts from the earlier network. It also helps long-time holders match old addresses, block times and coin specs to the period when those rules applied. Anyone who wants to install and use DogeCash today should use the current desktop wallet from the release page instead, because the old source tree does not carry the current chain rules, the fork warning or the exchange features.

## Setup

This repository is kept for reading and reference. Building the old source tree is a developer task for a machine with a C++ toolchain, the build dependencies listed in the documentation folder, and the configure and make build system of the original project. The tree includes an autogen script, a configure script, a makefile template and dependency build files that match the period of the old chain.

1. Read the INSTALL and doc files for the dependency list of the original build.
2. Run the autogen and configure steps on a supported build machine.
3. Build the daemon and the wallet with make from the source tree.
4. Keep the build on an isolated machine because the old chain rules differ from the current network.

The source tree expects the build tools and library versions of its own period, which differ from a modern distribution. A build on a current system often needs older compiler and library versions, so a container or a virtual machine that matches the period is a better place for an experiment than a daily-use computer.

For normal use, download the desktop wallet from the [latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest) instead. The [DogeCash Wallet main repository](https://github.com/dogec-project/dogecash-wallet) documents the current wallet, and the [DogeCash Staking Guides](https://github.com/dogec-project/dogecash-staking-guides) cover current staking and masternode rules.

## How the old chain differs from the current wallet

The old source tree predates the features that define the current DogeCash wallet. It does not include the exchange screens, the bank cash-out journey, the fork warning with a Repair action, the launch integrity check on wallet.dat or the cold staking delegation controls of version 5.5.2. Its coin specs also record the old supply caps of the earlier chain, while the current network follows its own rules set by the nodes and the release in dogecash-wallet. For a holder, the practical result is simple: the old tree answers historical questions about how the project started and how masternodes and staking were first implemented, and the current wallet answers how DOGEC works today.

## Contents

- **src/** holds the C++ source for the node, the wallet, the RPC layer and the consensus rules of the old chain.
- **depends/** and **contrib/** hold dependency build files and helper scripts from the original project.
- **doc/** holds the build notes, release notes and developer documentation of that period.
- **share/** holds supporting data and templates used by the build.
- **configure.ac**, **Makefile.am**, **autogen.sh** and **configure** form the build system.
- **blocks.sh**, **setupmn.sh** and **setupmn3.sh** are helper scripts for node and masternode setup from the old network period.
- **COPYING** and **LICENSE** hold the license text for the source tree.

The historical coin specs recorded in this tree include a Quark algorithm, a 60 second block time, difficulty retargeting every block, a proof-of-work phase cap of 2,000,000 DOGEC and a proof-of-stake phase cap of 21,000,000 DOGEC. Treat those values as historical reference for the old chain and check the current DogeCash wallet sources and release notes for the rules that apply today.

## Documentation and license

The current wallet documentation lives on the [DogeCash Wallet main repository](https://github.com/dogec-project/dogecash-wallet) and its release page. The [DogeCash Trust Guides](https://github.com/dogec-project/dogecash-trust-guides) cover the project status and the differences between DOGEC and other coins. This legacy source tree is released under the MIT license, carried in the COPYING file of the repository.
