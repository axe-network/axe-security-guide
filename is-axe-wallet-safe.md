![Is Axe Wallet safe security guide](assets/axe-security-guide-article-banner.png)

# Is Axe Wallet Safe? Security Features Explained

Self-custody, wallet encryption, open-source code, and the limits of safety.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Install the current release and check the hash from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a>.

Axe Wallet is a self-custodial desktop wallet with a 12-word seed phrase, optional wallet encryption, Coin Control, and open-source code under the MIT licence. It is safe when you download it from the official release page and protect the seed phrase. The project cannot recover a lost seed or reverse a transfer.

<!-- ARTICLE-BODY-BEGIN -->

## What self-custody means for safety

Axe Wallet keeps the private keys on your own device. The project does not hold your coins, and no company account can freeze or reset the wallet. That model removes custody risk from a third party, but it puts backup and device security in your hands.

The wallet uses a 12-word BIP39 seed phrase to restore the keys. Write the words by hand and store them offline. If the seed is lost, the coins are unreachable. If the seed is leaked, anyone can spend the coins. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md">Axe Wallet seed phrase safety rules</a> cover the protection steps.

## Security features built into Axe Wallet

Open Settings to reach wallet encryption. The app uses optional AES-256-CBC encryption and lets you change the passphrase. A forgotten passphrase cannot be recovered, so the paper seed phrase remains the final recovery path. The app also supports an encrypted wallet backup and manual Coin Control for selecting exact UTXOs.

The wallet offers Tor or SOCKS5 proxy settings for network traffic. PrivateSend is an opt-in mixing feature through masternodes, but it does not hide your IP address without Tor or a VPN. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-no-kyc.md">no-KYC wallet guide</a> explains what the wallet asks for and what stays public on the chain.

## Risks that stay in your hands

A self-custodial wallet is only as safe as the device and the backup. Malware, a fake page, a stolen seed, and a weak passphrase can take funds. A wrong address or a confirmed transfer cannot be reversed. The project cannot promise recovery or refund a transaction.

Verify every download from the official release page and compare the SHA-256 value. Do not run the wallet on a computer you do not trust. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-official-download.md">official Axe Wallet download check</a> shows how to compare the file before you install it.

## How to check the app and source

Axe Core is open source under the MIT licence and the main repository is public on GitHub. You can read the code, check the release notes, and build from source if you want. The release page lists the files and hashes for each platform. Use Help > About Axe Core or Tools > Information to see the installed version.

Read the code review and release history for yourself before you use a large amount. A public repository does not prove a file is safe, so compare the release hash and do not install from an unknown fork. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the only download source the project points to.

## Make the safety setup practical

Use one clean computer for wallet work, keep the operating system updated, and avoid browser extensions that can read every page. Back up the seed phrase on paper or metal, test a restore, and encrypt the wallet file with a separate passphrase. Do not reuse a password from another service.

If you suspect the seed was exposed, create a new wallet on a clean device and move remaining AXE there. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-scam-recovery.md">scam recovery steps</a> explain how to report the attempt and what not to share. Never send funds to recover funds.

## FAQ

### Can the project recover my coins?

No. A self-custodial wallet has no recovery path for a lost seed or a wrong transfer. Keep a backup and test it before you need it.

### Is the wallet encrypted by default?

The app offers optional AES-256-CBC encryption. Set a passphrase in Settings > Encrypt Wallet after you back up the seed phrase.

### Is the source code public?

Yes. Axe Core is open source under the MIT licence and the main repository is public on GitHub.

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

- [verify the official Axe Wallet download](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-official-download.md)
- [keep your Axe seed phrase safe](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md)
- [is Axe Wallet a no-KYC wallet](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-no-kyc.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
