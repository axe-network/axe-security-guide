![Axe Wallet scam recovery guide](assets/axe-security-guide-article-banner.png)

# Axe Wallet Scam Recovery: What to Do If You Think You Were Scammed

Stop exposure, move remaining AXE to a new wallet, keep evidence, and report.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Download the current release on a clean device from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a>.

If you entered a seed phrase on a fake page or sent coins to a scam address, stop using the exposed wallet. Create a new wallet on a clean device and move all remaining AXE there right away. The project cannot recover stolen funds or reverse a confirmed transfer, so the first hours matter most.

<!-- ARTICLE-BODY-BEGIN -->

## Stop the exposure first

Close the fake page or chat and disconnect the device from remote support tools. Do not enter the seed phrase again to check or verify anything. If the seed was shared in a message, delete the message only after you save evidence, not before.

Change any wallet password that you typed on the same device. A password alone cannot restore a wallet, but an attacker who has both a seed and a password can move funds faster. Move to a clean device for the recovery steps.

## Move remaining funds to a new wallet

On a clean computer, install the current Axe Wallet release from the official page and verify the SHA-256 value. Create a brand-new wallet with a new 12-word seed phrase. Write the new words on paper and keep them offline. Send all remaining AXE to the new address as soon as the network confirms.

Do not reuse the old seed, even for a small amount. Do not let anyone help by importing the old seed. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md">Axe Wallet seed phrase safety rules</a> explain how to keep the new phrase private.

The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/is-axe-wallet-safe.md">Axe Wallet safety guide</a> lists the shipped security features of the desktop app.

## Record evidence and report the attempt

Save screenshots, site addresses, message headers, and transaction IDs. Do not share the seed phrase or private key in the report. The public transaction IDs and the address you sent to are enough for the community to understand the attempt. Report the page or account through the community channels you already trust.

Check the transaction on the public chain to see whether funds moved and where. A confirmed transaction cannot be cancelled. Do not pay a second "recovery fee" to anyone who claims to reverse the transfer. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-fake-phishing.md">fake Axe Wallet and phishing guide</a> explains the common page tricks.

## Avoid recovery offers that ask for keys

A real helper does not need your seed phrase or private key. Anyone who asks for the seed, a wallet file, or a remote login is trying to take the remaining coins. No blockchain project can promise to recover lost funds or reverse a transfer.

If a person claims to be support, stop and contact the community through the official channels you found before the incident. Do not trust a contact that came from the fake page. Keep the evidence and report the new contact too.

## Rebuild the setup safely

After the move, test the new seed phrase with a restore on a clean device, then encrypt the new wallet with a separate passphrase. Keep the new phrase offline and never type it into a site. Use the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page for the app, and check the hash each time you update.

Review how the attacker reached you: a fake search advert, a message, an extension, or a copycat domain. Remove the route so the same mistake does not repeat. A new wallet only helps if the device and the habits are clean.

## FAQ

### Can the project recover my stolen coins?

No. A confirmed transaction cannot be reversed, and the project does not hold your keys. Anyone who promises recovery for a fee is not helping.

### Why do I need a new wallet after sharing a seed?

Anyone who saw the 12 words can restore the wallet and move the coins. A new wallet gives you a fresh seed that the attacker does not know.

### Should I share the transaction ID with support?

Yes, a public transaction ID is safe to share for diagnosis. Never share the seed phrase, private key, or wallet password.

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

- [recognise fake Axe Wallet pages](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-fake-phishing.md)
- [keep the Axe seed phrase safe](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md)
- [review Axe Wallet security features](https://github.com/axe-network/axe-security-guide/blob/HEAD/is-axe-wallet-safe.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
