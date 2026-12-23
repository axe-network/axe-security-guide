![Axe Wallet PrivateSend guide](assets/axe-security-guide-article-banner.png)

# How PrivateSend Works in Axe Wallet

Opt-in mixing, fixed denominations, and the limits you need to know.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Use the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> to reach the PrivateSend settings.

PrivateSend is an opt-in mixing feature in Axe Wallet. It uses masternodes and fixed denominations of 0.001, 0.01, 0.1, 1, and 10 AXE to reduce the link between inputs and outputs. It needs pre-mixing rounds and masternode liquidity, and it does not hide your IP address without Tor or a VPN.

<!-- ARTICLE-BODY-BEGIN -->

## What PrivateSend mixing does

A standard AXE transaction is visible on the public ledger. PrivateSend adds a CoinJoin step through masternodes so several users mix inputs into a common transaction. The result is a set of outputs that are harder to trace back to a single sender. You choose to use the feature; a normal payment does not mix.

PrivateSend is decentralized mixing through the masternode network, not a hosted service. The wallet stays non-custodial and your keys remain on your device. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-no-kyc.md">Axe Wallet no-KYC guide</a> explains how the account model and the public chain work.

## Fixed denominations and masternode rounds

PrivateSend uses fixed denominations of 0.001, 0.01, 0.1, 1, and 10 AXE. The wallet breaks the amount into those sizes and mixes them in rounds. A larger payment needs more outputs and can take more time. Mixing also needs active masternode liquidity, so a quiet network can slow the rounds.

Keep a small amount for fees and avoid mixing during a network outage. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-vs-monero.md">Axe vs Monero privacy comparison</a> explains how this opt-in model differs from a coin built for privacy by default.

## Set up PrivateSend in the wallet

Start Axe Wallet from the official release and let it finish syncing. Open the wallet settings and find the PrivateSend controls. Select the amount and the number of rounds, then let the wallet prepare and mix the coins. Do not close the app while a mixing round is running.

Use a separate wallet for normal payments if you want clear records for everyday spending. Review the <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-desktop-features.md">Axe Wallet desktop features guide</a> for the security settings and the status bar. A passphrase in Settings > Encrypt Wallet protects the wallet file while the coins are idle.

## Know the privacy limits before you rely on it

PrivateSend is opt-in, and standard transactions stay transparent. Mixing does not hide the IP address without Tor or a VPN. Combine the feature with the wallet proxy settings if you want to protect the network route. Even then, the public blockchain still records the transactions that enter and leave the mixing rounds.

Do not promise privacy to another person or assume a single mixed payment hides a larger pattern. Use a new receiving address for each payment and avoid linking the same address across services. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source for the app and its hashes.

## Keep the wallet and keys safe

Write the 12-word seed phrase on paper and keep it offline. Never share the seed phrase or private key with anyone who offers to help with mixing. A support request for a seed phrase is a theft attempt. The project cannot recover funds from a stolen seed or reverse a confirmed transfer.

Keep the wallet on the current release. If you move to a new computer, restore from the seed phrase on a clean device and test the receiving addresses before you mix again. The wallet's security settings and PrivateSend work together, not as a replacement for a safe backup.

## FAQ

### Is PrivateSend on by default?

No. PrivateSend is an opt-in feature. A normal transaction uses the transparent public ledger.

### How long does PrivateSend take?

Mixing takes several rounds and depends on masternode liquidity. Leave the wallet open and connected while it runs.

### Does PrivateSend hide my IP address?

No. You need Tor or a VPN for network privacy. The wallet offers Tor and SOCKS5 proxy settings.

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
- [review Axe Wallet desktop features](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-desktop-features.md)
- [is Axe Wallet a no-KYC wallet](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-no-kyc.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
