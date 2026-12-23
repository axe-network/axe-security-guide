![Axe Wallet security guide hub](assets/axe-wallet-setup-guide-hub-banner.png)

# Axe Wallet Security Guide

Verify downloads, avoid phishing, protect the seed phrase and understand wallet privacy.

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


> The project never asks for your seed phrase, private key or wallet password.

## Security essentials for Axe Wallet users

This guide set covers the practical safety work around a self-custodial Axe Wallet. It explains how to verify the official release, how copycat pages and fake messages try to steal a seed phrase, what to do when a seed phrase was exposed, and how the wallet protects keys on your own device. It also covers privacy with PrivateSend, network privacy with Tor or SOCKS5, public block explorers, the no-KYC account model and neutral comparisons with Dash and Monero.

The set includes 11 guides. Some help you check a file or a page before you install, some protect the 12-word seed phrase and the wallet passphrase, and some explain what the chain makes public. Each guide uses the owner release page and plain checks that you can run on your own computer. No guide asks you to send a seed phrase or private key to another person, and no guide promises fund recovery.

## Security and privacy guides by need

### Verify the app and recognise fakes

Use the [Axe Wallet official download guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-official-download.md) to compare the file name and SHA-256 value with the owner release page before you install.

Recognise copycat pages and messages with the [fake Axe Wallet and phishing guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-fake-phishing.md) and its warning about web-wallet pages that ask for the seed phrase.

Read the [Axe Wallet safety guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/is-axe-wallet-safe.md) for the self-custody model, the shipped security features and the risks that stay in your hands.

Follow the [Axe Wallet scam recovery guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-scam-recovery.md) if you entered a seed phrase on a fake page, to create a new wallet and move remaining AXE on a clean device.

### Protect the seed phrase and privacy

Review the [Axe Wallet seed phrase safety rules](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md) to keep the 12 words offline and to check a restore without exposing them.

Read the [Axe Wallet no-KYC guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-no-kyc.md) to see what the desktop wallet asks for, what stays on the public chain and where PrivateSend fits.

Use the [PrivateSend in Axe Wallet guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-privatesend.md) to understand opt-in mixing, the fixed denominations, the masternode rounds and the IP address limit.

Read the [Axe block explorer guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-block-explorer.md) to look up a transaction ID or address and avoid explorer pages that ask for keys.

### Compare wallet models and migrate

Read the [Axe vs Dash feature comparison](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-vs-dash.md) for the shared fork base, the supply and fee rules and the masternode differences.

Read the [Axe vs Monero privacy comparison](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-vs-monero.md) to compare opt-in PrivateSend mixing with a privacy-focused coin.

Use the [Axe Electrum and legacy wallet guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-legacy-electrum.md) to move coins from the earlier Electrum-based option into Axe Wallet on a clean device.

## Security problems and first actions

If you entered the 12-word seed phrase on a web page or sent it in a message, treat the wallet as open. On a clean device, install the [current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest), create a new wallet and move remaining AXE there; the [scam recovery steps](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-scam-recovery.md) give the order.

If a download page asks for a payment or a seed phrase before it shows a file, close it and return to the [official release page](https://github.com/axe-network/axe-core-wallet/releases/latest). The [download verification guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-official-download.md) shows the file name and hash check.

If you are unsure whether a payment is private, remember that standard AXE transactions are public. The [no-KYC guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-no-kyc.md) and the [PrivateSend guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-privatesend.md) explain the limits before you rely on mixing.

## Security questions

### Does support ever ask for a seed phrase?

No. The project and its community never ask for the seed phrase, private key or wallet password. Any request for the words is a theft attempt, as the [phishing guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-fake-phishing.md) explains.

### Is Axe Wallet open source?

Yes. Axe Core is open source under the MIT licence, and the main repository is public on GitHub. The [wallet safety guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/is-axe-wallet-safe.md) lists the security features that ship in the app.

### Can the project recover stolen coins?

No. A confirmed transaction cannot be reversed, and the project does not hold your keys. The [scam recovery guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-scam-recovery.md) explains what to do with remaining funds and what evidence to keep.

### Is PrivateSend private by default?

No. PrivateSend is opt-in, and standard transactions stay transparent on the public ledger. The [PrivateSend guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-privatesend.md) explains the fixed denominations, the masternode rounds and the IP address limit.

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


## About this security hub and license

The Axe Wallet Security Guide is the safety hub for the official desktop wallet. The guides link to the owner release page for the app and never name or link lookalike sites. This repository is released under the MIT licence, and the main app source is available under the same licence in [axe-core-wallet](https://github.com/axe-network/axe-core-wallet).
