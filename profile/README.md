<p align="center">
  <a href="https://airnox.app"><img src="./assets/banner.png" alt="AirNox: air-gapped self custody" width="100%"></a>
</p>

<h1 align="center">AirNox is a non-custodial multichain wallet with an air-gapped offline signer</h1>

<p align="center">
  Bitcoin, Ethereum and other EVM networks, TRON, TON, Solana and Sui in one native desktop app.
</p>

<p align="center">
  <a href="https://airnox.app"><b>Website</b></a> &nbsp;|&nbsp;
  <a href="https://airnox.app/download/"><b>Download</b></a> 
</p>

## <a href="https://airnox.app"><img src="./assets/logo.png" alt="AirNox" width="32" height="32" align="top"></a>&nbsp;Get AirNox

### AirNox Wallet

The desktop app. Send and receive, compare swap quotes, schedule payments, use dApps, and give AI agents access within the limits you set.

<p>
  <a href="https://airnox.app/en/download/windows/"><img src="./assets/download-windows.svg" alt="Download for Windows" height="56"></a>
  <a href="https://airnox.app/en/download/macos/"><img src="./assets/download-macos.svg" alt="Download for macOS" height="56"></a>
  <a href="https://airnox.app/en/download/linux/"><img src="./assets/download-linux.svg" alt="Download for Linux" height="56"></a>
</p>

### AirNox Vault

The offline signer. It turns an Android device you keep offline into the place where your keys live and transactions are signed.

<p>
  <a href="https://airnox.app/en/download/#vault"><img src="./assets/download-android.svg" alt="Download for Android" height="56"></a>
</p>

### AirNox browser extension

Connects dApps to AirNox Wallet. The keys stay out of the browser, and you approve every request in the wallet.

<p>
  <a href="https://chromewebstore.google.com/detail/airnox/iehackechhijaodikojlnklcmjekokgg"><img src="./assets/store-chrome.svg" alt="Chrome Web Store: add to Chrome" height="56"></a>
  <a href="https://chromewebstore.google.com/detail/airnox/iehackechhijaodikojlnklcmjekokgg"><img src="./assets/store-brave.svg" alt="Chrome Web Store: add to Brave" height="56"></a>
  <a href="https://chromewebstore.google.com/detail/airnox/iehackechhijaodikojlnklcmjekokgg"><img src="./assets/store-opera.svg" alt="Chrome Web Store: add to Opera" height="56"></a>
  <a href="https://airnox.app/en/download/#extension"><img src="./assets/download-firefox.svg" alt="Download for Firefox" height="56"></a>
</p>

Get AirNox only from [airnox.app](https://airnox.app/download/), from this GitHub organization or from the Chrome Web Store links above. Every desktop release is signed: [check your download](https://github.com/AirNoxWallet/airnox-desktop-wallet#check-your-download) before you open it.

## How it works

1. **The computer prepares.** AirNox Wallet builds the transaction and passes it to the signer by QR code, Bluetooth LE or, on Linux, NFC.
2. **The offline device shows and signs.** AirNox Vault reads the transaction again and shows what it does. You accept or decline.
3. **Only the signature comes back.** The computer sends the signed transaction to the network. The keys never leave the offline device.

A wallet can also live on the computer, with its keys encrypted under your password. The specification of [AirGap protocol version 2](https://airnox.app/airgap-protocol-v2/) is public.

## Repositories

| Repository | What is in it |
| --- | --- |
| [airnox-desktop-wallet](https://github.com/AirNoxWallet/airnox-desktop-wallet) | Releases of AirNox Wallet for Windows, macOS and Linux, with release notes and signed checksums |
| [android-airnox-vault](https://github.com/AirNoxWallet/android-airnox-vault) | AirNox Vault for Android: the Kotlin source code and the signed APKs |
| [airnox-browser-extension](https://github.com/AirNoxWallet/airnox-browser-extension) | Source code of the browser extension for Chrome, Brave, Opera and Firefox |
| [skills](https://github.com/AirNoxWallet/skills) | Agent skill that teaches AI agents to work with the wallet's MCP server |
| [common](https://github.com/AirNoxWallet/common) | Shared data: network names, verified tokens and logos |

## Contact

Questions and ideas: [support@airnox.app](mailto:support@airnox.app). Vulnerabilities: [security@airnox.app](mailto:security@airnox.app), please not in a public issue.

AirNox never asks for your recovery phrase, your password or your keys.

<p>
  <a href="https://x.com/AirNoxWallet"><img src="./assets/social-x.svg" alt="AirNox on X" height="40"></a>
  <a href="https://t.me/airnoxwallet"><img src="./assets/social-telegram.svg" alt="AirNox on Telegram" height="40"></a>
</p>

<sub>The Android robot is reproduced from work created and shared by Google and used under the terms of CC BY 3.0. Names and logos of systems, browsers and networks are trademarks of their owners.</sub>
