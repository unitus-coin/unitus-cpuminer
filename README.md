![Unitus cpuminer](assets/unitus-wallet-desktop-node-app-banner.png)

# Unitus cpuminer: CPU Miner Builds for UNITUS Algorithms

CPU miner builds and settings for the Unitus mining algorithms: Argon2d, Yescrypt, Lyra2REv2, Skein and X11. The downloads below are the companion Unitus Wallet desktop app.

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


## What this repository does

This repository collects the CPU miner build information and algorithm settings for mining UNITUS (UIS). UNITUS is a fair-launch, multi-algorithm proof-of-work coin with no premine. The network accepts work on Argon2d, Yescrypt, Lyra2REv2, Skein and X11, and every algorithm can be merge-mined. A cpuminer build is the miner program that runs on your processor and sends shares to a pool or to your own node. This repository explains which builds support the Unitus algorithms, how to configure the pool address, port, worker name and payout address, and how to choose a thread count that uses the processor without slowing the rest of the system. The wallet that holds your payout address is the Unitus Wallet desktop application, which also runs a full node. Always download the wallet from the official release linked on this page, and verify its SHA-256 value before you run it.

## Who uses it

Home miners use these notes to start CPU mining on a desktop or laptop. Pool operators use the algorithm list to confirm the worker settings they publish on their pool pages. Developers use the notes to compare thread behavior between algorithms and processor classes. If you run a GPU miner for Lyra2REv2, Skein or X11, the same pool account and payout address apply, and the algorithm guides in the mining hub cover those builds.

## Setup

Start with a synced wallet and a receiving address. The companion Unitus Wallet runs the full node and holds the keys, and your miner sends rewards to the address you copy from the receive screen. Next pick one algorithm from the five network algorithms. Argon2d and Yescrypt are the two CPU-friendly choices, and each algorithm targets one block every five minutes. Pick a pool that lists the algorithm you chose, or point the miner at your own node if you mine solo. Enter the pool address, port, worker name and payout address in the miner configuration exactly as the pool shows them. A wrong port on a multi-algorithm pool is a common cause of rejected shares. Start with a low thread count, watch the log for accepted shares, and raise the threads only while the machine stays responsive.

## Contents

The repository holds the CPU miner build notes and the algorithm settings described on this page. The companion guides live in the Unitus Wallet account: use the wallet guides for installation, backup, encryption and sync, the node guides for the full node and configuration file, and the mining guides for the algorithm setup, pool connection, merge mining, rewards and calculator. The downloads block above points to the official Unitus Wallet release, which includes the wallet, the unitusd node daemon and the unitus-cli command-line client.

## Common questions

### Which miner should I use for Argon2d?
Use a cpuminer build that lists Argon2d support, and check its source and checksum before you run it. Set the pool address, port and worker, then test a low thread count and read the log for accepted shares.

### Can I use the same payout address for every algorithm?
Yes. A receiving address from your Unitus Wallet accepts payouts from any algorithm. Keep the wallet synced so the payouts appear in the transaction history.

### Why are my shares rejected?
A wrong port, a wrong algorithm name or a stale worker setting usually causes rejections. Check the first error line in the miner log and compare the worker settings with the pool dashboard.

## Documentation and license

The main application lives in [unitus-wallet](https://github.com/unitus-coin/unitus-wallet), with installation and security guides in [unitus-wallet-guides](https://github.com/unitus-coin/unitus-wallet-guides), node guides in [unitus-node-guides](https://github.com/unitus-coin/unitus-node-guides) and mining guides in [unitus-mining-guides](https://github.com/unitus-coin/unitus-mining-guides). The software is governed by the open-source license in the unitus-wallet repository; read the license file before you redistribute it.

## How to install Unitus Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe">unitus-wallet-v0.14.2.4-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: the SHA-256 checksum is on the [release page](https://github.com/unitus-coin/unitus-wallet/releases/latest).

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg">unitus-wallet-v0.14.2.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: the SHA-256 checksum is on the [release page](https://github.com/unitus-coin/unitus-wallet/releases/latest).

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip">unitus-wallet-v0.14.2.4-linux.zip</a>.
2. Extract the archive with your archive tool.
3. Open a terminal in the folder with the extracted files.
4. Make the program file executable: `chmod +x <program-file>`.
5. Start the program: `./<program-file>`.

Check the download: the SHA-256 checksum is on the [release page](https://github.com/unitus-coin/unitus-wallet/releases/latest).

```bash
sha256sum unitus-wallet-v0.14.2.4-linux.zip
```

