![Axe Wallet official download verification guide](assets/axe-security-guide-article-banner.png)

# How to Verify the Official Axe Wallet Download

Use the owner release page, compare the file name and SHA-256, and avoid fakes.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Use the official release page for every download: <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">open the current Axe Wallet release</a>.

The official Axe Wallet files are on the owner GitHub release page. Compare the file name and SHA-256 value with that page before you open the file. A download page that asks for a seed phrase, a payment, or a browser extension is not the official source.

<!-- ARTICLE-BODY-BEGIN -->

## Start from the owner GitHub release page

Open the release page from the project account and choose the file for your system. The page lists the Windows setup file, the macOS disk image, and the Linux archive, each with a SHA-256 value. Keep the page open while the download runs. Do not start from a search advert, a video description, or a link in a message.

The account name and repository name are part of the official address. If the address looks different, close it and come back to the release page from a bookmark you already trust. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-fake-phishing.md">fake Axe Wallet and phishing guide</a> explains the common copycat tricks.

## Compare the file name and SHA-256

After the download finishes, compute the SHA-256 hash of the file and compare it with the value on the release page. The values must match exactly. A single different character means the file is not the published release, so delete it and download again.

Do not rely on the file icon or the file size alone. A copycat can use the same name and a similar size. The hash is the proof that the file matches the release. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md">Axe Wallet download guide</a> shows where the file names and hashes sit on the page.

## Spot a page that is not the official source

Fake pages often use a similar domain, a fake chat window, or an urgent message that your wallet is at risk. They ask for a seed phrase to verify the wallet, a payment to unlock a download, or an extension that connects to the wallet. The real project does not ask for any of those things on a download page.

Check the address before you click and never enter a seed phrase into a web page. If a page shows a download button that is not on the release page, close it. A browser extension that reads every page can also capture a seed phrase, so keep wallet work in a clean browser profile with no extensions.

## Confirm the wallet is safe before first use

Install from the verified file, create the wallet, and write the 12-word seed phrase on paper. Add a wallet passphrase in Settings > Encrypt Wallet after the paper backup is safe. The wallet shows the peer count, sync progress, and lock state in the status bar.

Read the <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/is-axe-wallet-safe.md">Axe Wallet safety guide</a> for the security model and the risks that stay in your hands. A self-custodial wallet does not have a support team that can reset a password or recover a lost seed.

## Keep the release page for updates

Bookmark the release page and check it when you want to update. Compare the version in Help > About Axe Core with the release page. Do not install an update from a pop-up or an email link. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> link stays the single source for files and hashes.

If you suspect a page is impersonating the project, keep screenshots and report it through the community channels. Do not send funds to a site to test it. Never share a wallet seed or private key with anyone who offers to help.

## FAQ

### How do I know the SHA-256 value belongs to the release?

Compare it with the value on the owner release page you opened from the project account. Do not use a hash copied from a chat, a video, or a third-party page.

### Does the wallet need a browser extension?

No. Axe Wallet is a desktop app for Windows, macOS and Linux. A page that asks you to install an extension to use the wallet is not the official flow.

### What if the hash does not match?

Delete the file and download it again from the release page. Do not open a file with a different hash, even if the name looks correct.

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

- [spot a fake Axe Wallet or phishing page](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-fake-phishing.md)
- [is Axe Wallet safe to use](https://github.com/axe-network/axe-security-guide/blob/HEAD/is-axe-wallet-safe.md)
- [check Axe Wallet files for your system](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
