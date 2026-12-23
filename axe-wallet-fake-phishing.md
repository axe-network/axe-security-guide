![Axe Wallet fake wallet and phishing guide](assets/axe-security-guide-article-banner.png)

# Fake Axe Wallet and Phishing: How to Stay Safe

Recognise copycat pages, protect the seed phrase, and act fast on exposure.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Compare every download link with the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a>.

Fake wallet pages, copycat domains, and social accounts that ask for a seed phrase are the main theft risk for any self-custodial wallet. The real Axe Wallet project never asks for your seed phrase, private key, or wallet password. Verify every download from the release page and stop any request for the words.

<!-- ARTICLE-BODY-BEGIN -->

## How fake wallet pages and messages work

A fake page copies the look of a wallet site and adds an urgent reason to act: a security alert, an airdrop, a migration, or a support chat. Some pages show a fake wallet window and ask you to enter the 12-word seed phrase to restore or verify the wallet. Once the words are entered, the attacker can move every coin.

Copycat domains and fake web-wallet or airdrop accounts exist. The project does not run a web wallet and does not ask for a seed phrase in a browser. Treat any page that requests the phrase as a theft attempt, even if the address looks close to the real one.

## Check a download before it touches your device

Open the owner GitHub release page and compare the file name and SHA-256 value. Use the same page for the Windows setup file, the macOS disk image, and the Linux archive. If a message sends a direct file or a short link, close it and use the release page. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-official-download.md">Axe Wallet official download verification</a> steps show the full check.

Do not disable browser warnings or operating system protections to open a file. Do not install an extension that connects to the wallet. If a download page asks for a payment before the file arrives, it is not the official project.

## Protect the seed phrase from every request

Write the 12-word phrase on paper and keep it offline. Never type it into a web page, a chat, a support form, or a remote session. A support person who asks for the seed phrase is not from the project. A moderator who asks for a wallet password is trying to steal the funds.

Store the paper away from the computer and keep the wallet encrypted with a separate passphrase. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md">Axe Wallet seed phrase safety rules</a> list the common tricks and the checks before a restore. Any request for the words ends the conversation.

## Act fast if you entered a seed phrase

Stop using the device for wallet work and disconnect it from untrusted apps. On a clean device, download the current Axe Wallet release and create a brand-new wallet with a new 12-word seed. Move all remaining AXE to the new address immediately. Do not reuse the exposed seed.

If funds already left, record the transaction IDs and report the attempt through the community channels. Nobody can reverse a confirmed transfer or recover a stolen seed. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-scam-recovery.md">Axe Wallet scam recovery steps</a> list the order of actions and what evidence to keep.

## Keep support conversations safe

Share public addresses and transaction IDs when you ask for help. Do not share the seed phrase, private key, wallet file, or password. A helper who asks for a screen share should not open the wallet on your device. Use the official release page and the public community channels you already trust.

The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the only place you need for the app. If a link asks for a seed phrase before it shows a download, close it. The project will not ask for the words to fix a wallet or speed a sync.

## FAQ

### Does Axe Wallet have a web wallet?

No. It is a desktop app for Windows, macOS and Linux. A web page that shows a wallet window is not the official product.

### Will support ever ask for my seed phrase?

No. Never share the seed phrase, private key, or password with anyone. The project cannot recover funds with those words and does not need them.

### I entered my seed on a fake page. What now?

Create a new wallet on a clean device and move remaining AXE there right away. Save the transaction IDs and report the page through the community channels.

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
- [what to do if you were scammed](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-scam-recovery.md)
- [keep your Axe seed phrase safe](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
