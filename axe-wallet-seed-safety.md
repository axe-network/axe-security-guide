![Axe Wallet seed phrase safety guide](assets/axe-security-guide-article-banner.png)

# Never Share Your Axe Seed Phrase: Safety Rules

What the 12 words control, where to keep them, and what to do if they leak.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Install the app only from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a>.

The 12-word seed phrase controls every coin in an Axe Wallet. Write it by hand, keep it offline, and never type it into a website, chat, or support form. A restore happens only inside the wallet app on a device you control.

<!-- ARTICLE-BODY-BEGIN -->

## What the 12-word seed phrase controls

Axe Wallet uses a 12-word BIP39 mnemonic to rebuild the wallet keys. Anyone who has the words in the right order can restore the wallet on another computer and spend the coins. The phrase is not a password and cannot be changed. A new phrase means a new wallet.

Treat the phrase like the key to a safe. Do not store it in a screenshot, a note app, an email draft, or a cloud drive. A photo syncs to other devices, and a cloud note can be read from an account that is easier to steal than the paper.

## Rules that keep the phrase private

Write the words by hand and check the order twice. Keep the paper in a locked place away from the computer. If you make a second copy, put it in a separate trusted location. Do not tell anyone the words, including a person who claims to be support, a moderator, or a developer.

The project and its community never ask for a seed phrase to fix a wallet, speed a sync, or recover coins. A request for the words is a theft attempt. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md">Axe Wallet seed phrase backup guide</a> shows how to write the paper and test it.

## Check a restore without exposing the words

A restore test proves the backup is complete. Use the Axe Wallet app on your own computer. Follow <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-restore-seed-phrase.md">restore Axe Wallet from a seed phrase</a> for the app steps. Never use a web page to check a seed phrase, even one that looks like a wallet.

After the test, compare the receiving addresses with the original wallet. If the addresses match, the paper copy is correct. Delete the test wallet after the check so the same seed does not sit in two wallets on the same machine.

## What to do if the phrase was exposed

If you typed the words on a fake site, sent them in a message, or took a photo that synced, treat the wallet as open. On a clean device, install the current release and create a new wallet with a new seed. Move all remaining AXE to the new address right away. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-scam-recovery.md">scam recovery steps</a> list the order of actions and the evidence to keep.

Do not reuse the exposed seed and do not pay a recovery fee. A confirmed transfer cannot be reversed, and nobody can recover a stolen seed. Create the new wallet on a device that has no remote support tool or unknown browser extension.

## Keep the backup current without exposing it

A new wallet needs a new paper backup. A passphrase change does not change the seed phrase, but a move to a new device is a good time to check the paper. Keep the paper away from the device that holds the encrypted wallet file.

Use the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page for updates. A fake update prompt is a common way to make a user type the seed. Update from the release page, compare the hash, and never enter the words into an update window.

## FAQ

### Can I change my 12-word seed phrase?

Only by creating a new wallet with a new phrase and moving the funds there. The existing phrase cannot be edited and stays tied to the wallet.

### Is it safe to store the seed in a password manager?

A password manager is better for passwords. The seed phrase should stay on paper or metal, offline, because an account breach could expose the whole phrase.

### Does the project need my seed for support?

No. Support never needs the seed phrase, private key, or wallet password. Share public addresses and transaction IDs only.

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

- [back up the Axe Wallet seed phrase](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md)
- [restore Axe Wallet from a seed phrase](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-restore-seed-phrase.md)
- [what to do if you were scammed](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-scam-recovery.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
