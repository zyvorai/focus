<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Focus Profiles: one hotkey, your whole working context.">

[![Release](https://img.shields.io/github/v/release/zyvorai/focus?label=release&color=0071e3)](https://github.com/zyvorai/focus/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Documentation](#documentation) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/focus/)

</div>

**Switch projects with one keystroke, and see what it will do before it does it.**

A native macOS menu-bar app. One profile per project, one hotkey per profile, and a dry run that shows what a switch would do before it does anything.

## Quickstart

You need macOS 27 or later on Apple silicon. The app works without a key.

```bash
brew install --cask zyvorai/tap/focus-profiles
```

Or download the DMG and its `.sha256` file from the [latest release](https://github.com/zyvorai/focus/releases/latest), check it, and drag the app to Applications. The DMG is Developer ID signed and notarized by Apple. Full steps: [Install](docs/INSTALL.md).

For a 30-day trial key, write to [sales@zyvor.dev](mailto:sales@zyvor.dev?subject=Focus%20Profiles%20trial%20key) and enter it under **Licence…**.

## What you get

<table>
<tr>
<td width="33%" valign="top">

**Place windows**

Through the Accessibility API (no private Spaces API). Positions are fractions of the main display's usable area. **Switch Back** restores the windows the last switch moved.

</td>
<td width="33%" valign="top">

**Open terminals and tabs**

Terminal windows in a folder running a command (Terminal or iTerm2), and browser tabs in Safari or Google Chrome (http and https only).

</td>
<td width="33%" valign="top">

**Set the network context**

Connect or disconnect a VPN from System Settings (`scutil --nc`) and switch the kube context (`kubectl config use-context`).

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Open things**

Files, folders and pages, optionally in a chosen app. It can also run Apple Shortcuts and hide the other apps.

</td>
<td width="33%" valign="top">

**Dry run**

`FocusProfiles --dry-run`, or the Dry Run button, prints what a switch would do, including what would be skipped. It moves, launches and prompts for nothing.

</td>
<td width="33%" valign="top">

**Permissions when needed**

Accessibility and per-app Automation are asked when a profile first needs them. Refused steps are skipped and listed; the rest still runs.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Plain files**

One JSON file per profile in `~/Library/Application Support/Focus Profiles/Profiles/`.

</td>
</tr>
</table>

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

**The Focus Profiles source code is private.** This repository holds documentation and the website.

Copyright © 2026 Zyvor AI Labs Private Limited · [zyvor.dev](https://zyvor.dev)

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

The app runs without a key; for a 30-day trial key write to sales@zyvor.dev. No data is lost when it ends.
