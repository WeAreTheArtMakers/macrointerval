# MacroInterval for macOS

**Do it once. Replay it.** MacroInterval records mouse movements, clicks, scrolling, and keystrokes. Replay a short data-entry sequence or repeat a UI check with the same pauses you recorded.

[![Watch the narrated MacroInterval guide. Install, record, and unlock.](guide-poster.jpg)](https://wearetheartmakers.github.io/macrointerval/#tour)

[Watch the guide with English or Turkish captions](https://wearetheartmakers.github.io/macrointerval/#tour) · [Download the macOS demo ZIP](https://github.com/WeAreTheArtMakers/macrointerval/releases/download/v2.0.2-preview/MacroInterval-2.0.2-macOS-preview.zip) · [Release notes and SHA-256](https://github.com/WeAreTheArtMakers/macrointerval/releases/tag/v2.0.2-preview)

## Install and try the demo

1. In **Assets** on the 2.0.2 release, choose **MacroInterval-2.0.2-macOS-preview.zip**. The same ZIP supports Apple silicon and Intel. The `.sha256` asset verifies the download. GitHub’s **Source code** archives contain the website files.
2. Unzip it and move **MacroInterval.app** to **Applications**. Open the app and confirm its **License** panel opens before paying.
3. If macOS blocks the preview on first launch, verify the official ZIP against its checksum. On macOS 13 or later, open Sentinel and drag the verified **MacroInterval.app** onto the app-specific **Unquarantine** area. Open MacroInterval from Applications. [Sentinel’s official project](https://github.com/alienator88/Sentinel)

To verify the download, put the ZIP and its `.sha256` file in the same folder and run this command from that folder.

```sh
shasum -a 256 -c MacroInterval-2.0.2-macOS-preview.zip.sha256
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
| License | Free | 1 USD equivalent in a supported crypto asset, plus the network fee |

## Buy and activate the full edition

1. Choose **MacroInterval → Buy License…**. Checkout opens with the installation ID from the License panel. Use a browser with an EVM wallet extension. On older previews, the same menu item may still display “1 USDC.”
2. Choose a network and payment token. Checkout quotes the **1 USD equivalent** at the current market rate. Select **Pay with browser wallet** and review the quoted amount and the wallet’s network fee. Base uses ETH on Base for gas. BNB Smart Chain uses BNB, Polygon PoS uses POL, Avalanche C-Chain uses AVAX, and Monad uses MON.
3. Wait for the network to finalize the payment. To return later, choose **I already paid**, select the original network, and enter the original installation ID and transaction hash. Select **Check payment**.
4. After **Payment confirmed**, click **Open MacroInterval**. If the app does not open from the link, copy the license code and paste it into **MacroInterval → License**. **License active** confirms the unlock on that installation. [Hosted checkout](https://macrointerval-checkout.macrointerval-checkout.workers.dev/)

This repository hosts the project site and binary releases. The macOS application is proprietary. Please keep license codes, installation IDs, and personal recordings out of public issue reports. [Report an issue](https://github.com/WeAreTheArtMakers/macrointerval/issues)
