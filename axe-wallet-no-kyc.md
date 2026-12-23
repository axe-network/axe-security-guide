![Axe Wallet no-KYC wallet guide](assets/axe-security-guide-article-banner.png)

# Is Axe Wallet a No-KYC Wallet?

What self-custody means, what the wallet asks for, and where the chain is public.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Get the self-custodial app from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a>.

Axe Wallet is a self-custodial desktop wallet, so you create and use a wallet without an account with the project. It does not ask for identity documents to open the app. Self-custody does not make the chain private by itself, and PrivateSend mixing is an opt-in feature.

<!-- ARTICLE-BODY-BEGIN -->

## What no-KYC means for a desktop wallet

KYC means a provider verifies your identity before it lets you use an account. Axe Wallet is software on your computer, not a custodial account. The project does not hold your coins and does not open an account for you. You create the wallet locally and keep the keys on the device.

That is why the app can be used without an identity check. A hosted exchange or a custodial service may still ask for documents, but those are separate services outside Axe Wallet. Do not confuse the wallet with an exchange account.

## Create and use a wallet without an account

Install the app from the official release page, open it, and create a wallet. Write the 12-word seed phrase on paper before you receive AXE. The app asks for no email, phone number, or identity document to create the wallet. It shows your receiving address, balance, and transaction history after sync.

The wallet can send and receive AXE and includes a peer-to-peer swap for BTC and USDT. The swap is non-custodial and does not require a third-party account. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/is-axe-wallet-safe.md">Axe Wallet safety guide</a> explains the self-custody model and the backup rules.

## Privacy limits of a public blockchain

AXE transactions are recorded on a public blockchain. A standard transaction shows the sending address, receiving address, and amount to anyone who looks. Self-custody keeps the keys private, but it does not hide the transaction trail. Anyone who links an address to you can follow the public record.

PrivateSend is an opt-in mixing feature, and it is not the default. Fixed denominations and masternode mixing can reduce the link between inputs and outputs. PrivateSend does not hide your IP address without Tor or a VPN. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-privatesend.md">PrivateSend in Axe Wallet guide</a> explains the feature and its limits.

## Opt-in PrivateSend and network privacy

Open the wallet settings to find PrivateSend. It uses fixed denominations of 0.001, 0.01, 0.1, 1, and 10 AXE and needs masternode liquidity. Mixing takes time and adds transactions. Use it only when you understand the trade-off, and keep a separate wallet for normal payments if you want clear records.

The wallet also supports Tor or SOCKS5 proxy settings. The proxy hides the network route, not the blockchain record. For both layers, combine a proxy or VPN with PrivateSend and avoid reusing the same address for unrelated payments.

## Be careful with exchanges and third-party services

A no-KYC wallet does not make every service no-KYC. A hosted exchange, a swap desk, or a broker can have its own identity checks and records. Read the terms of any service before you send coins to it. The project does not endorse or operate those services.

Use the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page for the app on every computer you own.

The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-vs-monero.md">Axe vs Monero privacy comparison</a> explains how opt-in mixing differs from a privacy-focused coin. The project cannot recover funds from a wrong transfer or a lost seed.

## FAQ

### Does Axe Wallet ask for identity documents?

No. The desktop wallet does not ask for identity documents to create or use a wallet. A separate exchange or hosted service may have its own rules.

### Is every AXE transaction private?

No. Standard transactions are public on the chain. PrivateSend is an opt-in mixing feature and does not hide your IP address without Tor or a VPN.

### Does the wallet hide my IP address?

Not by default. The wallet offers Tor or SOCKS5 proxy settings, and PrivateSend does not mask the IP address on its own.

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

- [how PrivateSend works in Axe Wallet](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-privatesend.md)
- [review Axe Wallet security features](https://github.com/axe-network/axe-security-guide/blob/HEAD/is-axe-wallet-safe.md)
- [compare Axe and Monero privacy](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-vs-monero.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
