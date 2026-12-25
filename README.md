<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/focus-banner-dark.png">
  <img src="docs/social/focus-banner-light.png" width="840" alt="Focus Profiles: one hotkey, your whole working context.">
</picture>

[![Release](https://img.shields.io/github/v/release/zyvorai/focus?label=release&color=0071e3)](https://github.com/zyvorai/focus/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Documentation](#documentation) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/focus/)

</div>

A native macOS menu-bar app. One profile per project, one hotkey per profile, and a dry run that shows what a switch would do before it does anything.

## Quickstart

You need macOS 27 or later on Apple silicon. The app works without a key.

```bash
brew install --cask zyvorai/tap/focus-profiles
```

Or download the DMG and its `.sha256` file from the [latest release](https://github.com/zyvorai/focus/releases/latest), check it, and drag the app to Applications. The DMG is Developer ID signed and notarized by Apple. Full steps: [Install](docs/INSTALL.md).

For a 30-day trial key, write to [sales@zyvor.dev](mailto:sales@zyvor.dev?subject=Focus%20Profiles%20trial%20key) and enter it under **Licence…**.

## What you get

| A profile can | How |
|---|---|
| **Place windows** | Through the Accessibility API (no private Spaces API). Positions are fractions of the main display's usable area. **Switch Back** restores the windows the last switch moved. |
| **Open terminals and tabs** | Terminal windows in a folder running a command (Terminal or iTerm2), and browser tabs in Safari or Google Chrome (http and https only). |
| **Set the network context** | Connect or disconnect a VPN from System Settings (`scutil --nc`) and switch the kube context (`kubectl config use-context`). |
| **Open things** | Files, folders and pages, optionally in a chosen app. It can also run Apple Shortcuts and hide the other apps. |
| **Dry run** | `FocusProfiles --dry-run`, or the Dry Run button, prints what a switch would do, including what would be skipped. It moves, launches and prompts for nothing. |
| **Permissions when needed** | Accessibility and per-app Automation are asked when a profile first needs them. Refused steps are skipped and listed; the rest still runs. |
| **Plain files** | One JSON file per profile in `~/Library/Application Support/Focus Profiles/Profiles/`. |

## Privacy

- No networking code. The only entitlement is Automation (`com.apple.security.automation.apple-events`); check it with `codesign -d --entitlements - /Applications/FocusProfiles.app`. The app is not sandboxed.
- It does not read window contents, record the screen, watch keystrokes, or read your browser tabs or terminal output.
- A terminal command in a profile is typed into a new terminal window exactly as written, so only keep commands you trust.

## Limits

- Early release: beyond its automated self-tests, the interactive click-through, the Accessibility and Automation prompts, VoiceOver and a clean-Mac install have not been tested by us.
- Window placement is as good as the target app allows: an app that refuses to be resized or has no window is skipped and reported.

## Documentation

| Topic | Pages |
|---|---|
| Install, permissions and uninstall | [Install](docs/INSTALL.md) |
| Privacy | [Privacy](docs/PRIVACY.md) · [Security](SECURITY.md) |
| Licence, pricing and trial | [Licensing](docs/LICENSING.md) |
| Questions and changes | [FAQ](docs/FAQ.md) · [Changelog](CHANGELOG.md) |

## Trial and licence

30-day trial key: sales@zyvor.dev. Without a key, or after a trial, no data is lost and the app keeps working; up to 3 devices are free for your own internal operations, production included, under the [Free Use Addendum](FREE-USE-ADDENDUM.md); other production use beyond 3 nodes (see the [Free Use Addendum](FREE-USE-ADDENDUM.md)) needs a commercial license. INR 1,999 per Mac, one-time, incl. 18% GST in India and one year of updates (about US$20 excl. tax outside India). Teams of 5 or more Macs: INR 1,699 per Mac (about US$17 excl. tax), minimum 5 Macs (INR 8,495, about US$86), by invoice. Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Standard orders: pay online with Razorpay (UPI, card, netbanking). Bigger orders, team and volume orders, and customers outside India: we send a US-dollar invoice and you pay through Skydo (international bank transfer, or card/ACH through a secure Skydo link). Custom pricing: contact sales@zyvor.dev. Buy: [zyvor.dev/buy](https://zyvor.dev/buy#focus-profiles). Licensed under the [Zyvor Production Licence v2.0](LICENSE); see [NOTICE](NOTICE) and [docs/LICENSING.md](docs/LICENSING.md).

**The Focus Profiles source code is private.** This repository holds documentation and the website.

Copyright © 2026 Zyvor AI Labs Private Limited · [zyvor.dev](https://zyvor.dev)

## License

**Free, with no order** ([Focus Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.
