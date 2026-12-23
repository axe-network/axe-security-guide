![Axe block explorer guide](assets/axe-security-guide-article-banner.png)

# How to Use an Axe Block Explorer

Find a transaction ID, check confirmations, and avoid explorer scams.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Use the current app from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> for transaction IDs and confirmations.

A block explorer shows public AXE transactions, addresses, blocks, and confirmations. Copy a transaction ID from Axe Wallet and search for it on a public explorer. Never enter a seed phrase or private key on an explorer page, and do not treat a third-party explorer as an official project service.

<!-- ARTICLE-BODY-BEGIN -->

## Find a transaction ID in Axe Wallet

Open Axe Wallet and go to the transaction history. Each send or receive row has a transaction ID. Copy the full ID from the wallet and keep it with your records. The wallet status bar also shows the current block height and sync progress, which helps you compare the wallet with the public chain.

Use the current release so the transaction view matches the public data. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source for the app.

The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-desktop-features.md">Axe Wallet desktop features guide</a> explains the wallet status bar and history view.

## Look up a transaction or address

Open a public block explorer you trust and paste the transaction ID into its search field. The result shows the amount, the block, the input and output addresses, and the number of confirmations. You can also paste a public address to see its balance and transaction list.

An explorer is read-only. It does not know your wallet, and it does not need your keys. Do not use an explorer that asks you to connect a wallet or enter a seed phrase. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-official-download.md">official Axe Wallet download check</a> explains how to verify the project source.

## Use the explorer to check sync and confirmations

Compare the block height in Axe Wallet with the latest block on the explorer. If the wallet is far behind, it may still be syncing. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-sync-not-working.md">Axe Wallet sync troubleshooting guide</a> explains how to check peers, the build, and the data folder.

After you send a transaction, the explorer shows confirmations as new blocks arrive. A transfer is irreversible once it confirms, so check the address and amount in the wallet before you send. An explorer cannot cancel or reverse a transaction.

## Avoid explorer pages that ask for keys

A real explorer only needs a public transaction ID or address. A page that asks for a seed phrase, private key, wallet file, or password is not an explorer. Close it and report it if it claims to be official. Never enter the 12 words to "verify" a wallet or unlock a transaction.

Third-party explorers are separate services. Do not assume a domain, logo, or ad on an explorer is official. Use the release page for downloads and the public chain for read-only checks. The project does not run a hosted wallet or a custody service.

## Keep your records and privacy

Save the transaction IDs and the explorer result for payments you may need to prove later. Sharing a public address or transaction ID is possible, but it also reveals your activity to anyone who sees it. Use a new address for each payment and keep your main balance separate from public links.

Do not share a seed phrase or private key with an explorer, a support agent, or a person who offers to trace funds. The project cannot recover funds from a wrong address or a stolen seed. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the only app source.

## FAQ

### Do I need an account to use a block explorer?

No. A public explorer is read-only and does not need an account or a wallet connection.

### Can an explorer recover a wrong transfer?

No. A blockchain explorer only shows public data. A confirmed transfer cannot be reversed.

### Is an explorer an official Axe service?

Do not assume so. Use the owner release page for the app, and treat third-party explorers as separate read-only services.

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

- [review Axe Wallet desktop features](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-desktop-features.md)
- [verify the official Axe Wallet download](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-official-download.md)
- [fix Axe Wallet sync problems](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-sync-not-working.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
