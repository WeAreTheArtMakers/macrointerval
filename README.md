# MacroInterval for macOS

**Do it once. Replay it.** MacroInterval records mouse movements, clicks, scrolling, and keystrokes. Replay a short data-entry sequence or repeat a UI check with the same pauses you recorded.

[![Watch the narrated MacroInterval guide. Install, record, and unlock.](guide-poster.jpg)](https://wearetheartmakers.github.io/macrointerval/#tour)

[Watch the guide with English or Turkish captions](https://wearetheartmakers.github.io/macrointerval/#tour) · [Download the macOS demo ZIP](https://github.com/WeAreTheArtMakers/macrointerval/releases/download/v2.0.1-preview/MacroInterval-2.0.1-macOS-preview.zip) · [Release notes and SHA-256](https://github.com/WeAreTheArtMakers/macrointerval/releases/tag/v2.0.1-preview)

## Install and try the demo

1. In **Assets** on the 2.0.1 release, choose **MacroInterval-2.0.1-macOS-preview.zip**. The same ZIP supports Apple silicon and Intel. The `.sha256` asset verifies the download. GitHub’s **Source code** archives contain the website files.
2. Unzip it and move **MacroInterval.app** to **Applications**. Open the app and confirm its **License** panel opens before paying.
3. If Gatekeeper stops the first launch, this preview has a local signature and lacks Apple notarization. If you trust the verified download, follow Apple’s guidance for the per-app **Open Anyway** option when macOS offers it. Hold off on payment if the app stays blocked. [Apple’s app-opening guide](https://support.apple.com/en-us/102445)

Sentinel is a separate utility that manages app quarantine and Gatekeeper. It's outside the standard MacroInterval setup. Use the macOS settings described by Apple for the first launch. [Sentinel’s official project](https://github.com/alienator88/Sentinel)

To verify the download, put the ZIP and its `.sha256` file in the same folder and run this command from that folder.

```sh
shasum -a 256 -c MacroInterval-2.0.1-macOS-preview.zip.sha256
```

## Record a routine and replay it

1. Open MacroInterval, grant Input Monitoring for recording, and grant Accessibility for playback when macOS asks.
2. Record a set of actions and stop when the routine ends. A three-second pause in the recording also lasts three seconds at 1×.
3. Pick a speed between 0.25× and 5×. Save the recording for later or play it back now. Use **⇧⌘Esc** to stop immediately.

Recordings stay on your Mac when saved. Choose **English** or **Türkçe** from the Language menu. The universal preview supports Apple silicon and Intel.

## Demo and full edition

| | Demo | Full |
| --- | --- | --- |
| Recording length | Up to 60 seconds | Up to 24 hours or 1 million events per recording, whichever comes first |
| Repeat playback | Up to 3 passes | Higher repeat counts or continuous loops |
| Original timing, playback speed, and local files | Included | Included |
| License | Free | One-time 1 USDC on Base, plus the network fee |

## Buy and activate the full edition

1. Choose **MacroInterval → Buy License — 1 USDC…**. The checkout opens with the installation ID from your License panel. If your default browser has no Base-compatible wallet extension, open the checkout in the browser with your wallet and copy the installation ID over.
2. Select **Pay with browser wallet**. Review **1 native USDC on Base Mainnet** and the network fee in **ETH on Base**. Use the checkout button so the payment is linked to your installation. Separate transfers and donations do not activate a license.
3. Wait for Base to finalize the transfer. If you leave the checkout or the page asks you to retry later, choose **I already paid**, enter your original installation ID and the Base transaction hash, and select **Check payment**. Keep the original hash and avoid sending a second payment.
4. After **Payment confirmed**, click **Open MacroInterval**. If the app does not open from the link, copy the license code and paste it into **MacroInterval → License**. **License active** confirms the unlock on that installation. [Hosted checkout](https://macrointerval-checkout.macrointerval-checkout.workers.dev/)

This repository hosts the project site and binary releases. The macOS application is proprietary. Please keep license codes, installation IDs, and personal recordings out of public issue reports. [Report an issue](https://github.com/WeAreTheArtMakers/macrointerval/issues)
