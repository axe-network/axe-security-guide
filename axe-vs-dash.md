![Axe vs Dash comparison guide](assets/axe-security-guide-article-banner.png)

# Axe vs Dash: Feature Comparison

A neutral table of the shared Dash base and the changes Axe makes.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Compare features against the current app from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a>.

Axe is a fork of Dash and keeps masternodes and PrivateSend. Axe sets a 21,000,000 AXE maximum supply, removes the Dash treasury tax, and removes the centralized Spork and Alert keys. Both projects use masternodes for network services, but their governance and fee rules differ.

<!-- ARTICLE-BODY-BEGIN -->

## Shared fork base and what Axe changed

Axe started from the Dash codebase, so the wallet, masternode model, and PrivateSend mixing share a common design. The Axe project states that it removed the Dash treasury tax and the centralized Spork and Alert keys. Axe uses X11 proof-of-work and proof-of-service with masternodes.

The Axe repository is public and released under the MIT licence. Read the source and release notes to check a claim for yourself. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-privatesend.md">PrivateSend in Axe Wallet guide</a> explains the privacy feature both projects share.

## Supply, fees, and governance differences

Axe has a maximum supply of 21,000,000 AXE set in the source code. The project states there is no developer fee and no developer key. Dash uses a treasury tax on block rewards; Axe states it removed that tax and has no treasury superblock budget.

Axe governance uses on-chain masternode voting with one masternode as one vote. With no treasury superblock budget, the block rewards go to proof-of-work miners and proof-of-service masternodes. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-requirements.md">Axe masternode requirements</a> explain the 1,000 AXE collateral and server duties.

## Masternodes and collateral compared

Both networks use a collateral model, but the amount is project-specific. On Axe, the collateral is 1,000 AXE in one UTXO. A node that misses service checks can enter a penalty state, and moving the collateral removes the node. Axe operators self-host on standard Linux servers with no endorsed provider list.

Check the current parameters in the Axe code and release notes rather than an old blog table. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source for the wallet and node software. Do not copy a Dash config value into an Axe node.

## Privacy features and wallet choices

Axe Wallet includes opt-in PrivateSend mixing with fixed denominations of 0.001, 0.01, 0.1, 1, and 10 AXE. Standard transactions are public, and PrivateSend does not hide the IP address without Tor or a VPN. Dash also has a PrivateSend feature, but the coin supply and governance differ.

The Axe desktop wallet runs on Windows, macOS and Linux and holds the keys on your device. It also includes a built-in atomic swap for BTC and USDT and optional Tor or SOCKS5 proxy settings. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-vs-monero.md">Axe vs Monero comparison</a> covers a different privacy model.

## Read the table as a starting point

| Feature | Axe | Dash |
| --- | --- | --- |
| Fork base | Fork of Dash | Upstream project |
| Consensus | X11 PoW and PoSe with masternodes | Masternode network |
| Maximum supply | 21,000,000 AXE | Check current Dash documentation |
| Treasury tax | Removed, no treasury superblock budget | Treasury system in use |
| Developer fee | None, per project source | Check current Dash documentation |
| PrivateSend | Opt-in mixing through masternodes | PrivateSend feature |
| Wallet | Axe Wallet desktop for Windows, macOS and Linux | Dash wallet options vary |

The table is neutral and does not rank the projects. Verify current values from each project's own source. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-no-kyc.md">no-KYC wallet guide</a> explains the Axe account model.

## FAQ

### Is Axe just a copy of Dash?

Axe is a fork of Dash, and it changes the treasury tax, centralized keys, supply, and governance rules. Check the source for the full list of changes.

### Does Axe still use PrivateSend?

Yes. PrivateSend is an opt-in feature in Axe Wallet with fixed denominations through masternodes.

### How does Axe masternode collateral compare with Dash?

Axe uses 1,000 AXE in one UTXO. Check the current Dash documentation for the Dash amount, and do not copy one project's config into the other.

<!-- ARTICLE-BODY-END -->

## How to install Axe Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe">axe-core-wallet-v1.7.0.1-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `f54c4d124c80f6998144c1d751d7baff97900a78972e4af050397919474efc28`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg">axe-core-wallet-v1.7.0.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `983079d63f51fd793bca01723e58a1b9ff30e64d7c945b910a8158ea582e9c7f`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip && unzip -o app.zip && chmod +x axe-qt && ./axe-qt
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip">axe-core-wallet-v1.7.0.1-linux.zip</a>.
2. Extract the archive.
3. Run `axe-qt`.

Check the download: run the command below and compare the result with `e87a1265b9360574890b5dc864301c6904af1dae1ba8bc3ea1f5e6ae7fce7172`.

```bash
sha256sum app.zip
```


## Related guides

- [compare Axe and Monero privacy](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-vs-monero.md)
- [how PrivateSend works in Axe Wallet](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-privatesend.md)
- [check Axe masternode requirements](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-requirements.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
