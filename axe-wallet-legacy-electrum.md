![Axe Electrum and legacy wallet options guide](assets/axe-security-guide-article-banner.png)

# Axe Electrum and Legacy Wallet Options

What the earlier Electrum option was and how to move to Axe Wallet.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Use the current desktop release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> instead of an earlier client.

AXE Electrum was an earlier light-wallet option for AXE, with activity that stopped around 2020. The current supported path is Axe Wallet, a self-custodial desktop app for Windows, macOS, and Linux. If you still hold coins in an old Electrum-based wallet, restore them into Axe Wallet on a clean device and verify the addresses.

<!-- ARTICLE-BODY-BEGIN -->

## What the earlier Axe Electrum option was

AXE Electrum was an Electrum-based light wallet for AXE. It aimed to let users connect to a server and avoid a full chain download. Its public activity stopped around 2020, while Axe Core kept its own release line. Treat it as a legacy path, not the current product.

A light wallet depends on a server run by someone else. That model adds trust in the server and can stop working when the server list changes. Axe Wallet runs the full node software and keeps the keys on your device. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md">Axe Wallet download guide</a> lists the current files for each system.

## Move a seed or wallet backup into Axe Wallet

Start on a clean computer with the Axe Wallet release from the official page. If the earlier wallet gives you a 12-word BIP39 seed phrase, restore it inside Axe Wallet. If it gives you a wallet file, copy the file into the Axe Wallet data folder only after you close the app. Do not type the seed phrase into a web page or an online service.

The restore command uses the 12 words in order:

```text
-usehd=1 -mnemonic="word1 word2 word3 word4 word5 word6 word7 word8 word9 word10 word11 word12"
```

Only run it on your own device with the official app. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md">Axe Wallet seed phrase backup guide</a> explains how to write and store the new paper copy before you move funds.

## Check addresses and balances after migration

Wait for the chain sync to finish before you judge the balance. A fresh sync can take about 1 to 3 hours on an SSD with a broadband connection. Compare the receiving addresses in Axe Wallet with the addresses from the old wallet. If the addresses differ, stop and check which seed or file you restored.

Do not send a test payment until the restored receiving address matches your record. If the balance is missing after sync, check the network and the restore path. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-offline-cold-storage.md">Axe Wallet offline cold storage guide</a> explains how to keep the migrated wallet off the internet for holding.

## Keep the current desktop app for cold storage

After migration, write a fresh seed phrase in a new Axe Wallet if you want to separate the old wallet from the new one. Move the coins to the new address, test a restore, and encrypt the new wallet file with a separate passphrase. Retire the old seed so a legacy copy cannot be used to spend the new funds.

For cold storage, install Axe Wallet on a clean offline computer, keep the paper seed off that machine, and sign transactions offline. The current app can generate addresses, show balances, export backups, and sign raw transactions without a connection. Use the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page for updates and hashes.

## Avoid old downloads and fake migration pages

A legacy wallet is a target for fake update pages and "migration" offers. A real migration uses your own seed or wallet file with the official app, not a web form. Nobody needs your seed phrase to move coins to a new wallet. If a page asks for the words, close it and report the attempt through the community channels.

Do not install an old Electrum build from a mirror or a forum post. If you keep an old wallet only for records, move the funds first and keep the old file offline. Never send a seed phrase or private key to a person who offers to help migrate.

## FAQ

### Is AXE Electrum still the recommended wallet?

Use the current Axe Wallet desktop release. AXE Electrum is an earlier light-wallet option whose public activity stopped around 2020.

### Can I use my AXE Electrum seed in Axe Wallet?

Restore the 12-word BIP39 phrase inside Axe Wallet on your own device. Compare the receiving addresses before you send any coins.

### Does the migration need a website?

No. Restore from the seed or wallet file inside the official app. No website needs your seed phrase to migrate a wallet.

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

- [choose the current Axe Wallet download](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md)
- [back up the Axe Wallet seed phrase](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md)
- [use Axe Wallet offline for cold storage](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-offline-cold-storage.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
