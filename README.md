# Agent Sentinel — 1.0.5

A free macOS menu bar app that keeps your Mac awake while coding agents work, offers closed-lid protection and can use a backup hotspot when Wi-Fi fails.

[Download 1.0.5](https://github.com/BrunoBacelar/agent-sentinel-releases/releases/download/v1.0.5/Agent-Sentinel-1.0.5-macos-arm64.zip) · [Latest release](https://github.com/BrunoBacelar/agent-sentinel-releases/releases/latest) · [Website](https://agent-sentinel-app.pages.dev/en/) · [Installation guide](https://agent-sentinel-app.pages.dev/en/installation/)

## Free, with every feature included

No trial, subscription, activation key or Mac limit. Financial support is optional and does not unlock features.

## What it does

- Detects Codex, Claude Code and Cursor and configures integrations while preserving existing settings. Work detection uses task events, not simply whether an app is open.
- Keeps the Mac awake while valid agent tasks or tracked commands run, respecting pauses, battery and temperature limits.
- Provides **Turn off displays** directly in the menu bar panel. It also works without detected tasks and preserves automatic, manual and paused modes.
- Offers optional closed-lid protection through a macOS-authorized system service.
- **Follows your current Wi-Fi automatically**, rather than a fixed preferred network. Remembers the last observed non-hotspot network for returning from backup connectivity.
- Can try a configured backup hotspot during protected work. Passwords stay in Keychain.
- Optionally prevents idle screen locking and screensavers during active work; manual locking remains available.
- Uses the native design and Eye icon, with Portuguese (Portugal), English and Spanish interfaces. Does not read conversation content.

## What's new since 1.0.3

Version **1.0.5** adds automatic current Wi-Fi tracking and includes the display-sleep fixes from 1.0.4: a button directly in the panel, no task requirement just to switch displays off, preserved protection modes and corrected stale warnings.

## Requirements and current limits

- **macOS 14 or later, Apple Silicon.**
- Locally signed, without Apple notarization. Follow the installation guide without disabling system protections. Local-signature updates may require permissions to be approved again.
- macOS Location permission is used to identify Wi-Fi networks. The app does not store or transmit your position.
- Closed-lid protection requires its authorized system service. Keep the Mac ventilated. Operation with an external display and charger has been tested; general battery-only/no-display compatibility is not fully qualified.
- A December 2 field log continued while the lid was closed. Agent completion events were followed by protection release. The app was no longer protecting work when connectivity failed, so that run did **not** validate an app-initiated hotspot handoff.
- Hotspot association has been observed, but complete automatic Internet recovery remains under validation. The phone must expose its network and have working mobile data.
- Cursor task integration and installation on other Macs still need field validation.

See the [terms](https://agent-sentinel-app.pages.dev/en/terms/) and [privacy policy](https://agent-sentinel-app.pages.dev/en/privacy/).

## Verify the download

Each release includes a SHA-256 checksum file. For this release:

```sh
shasum -a 256 Agent-Sentinel-1.0.5-macos-arm64.zip
```

Compare the result with `SHA256SUMS-1.0.5.txt` attached to the release.

## About this repository

This repository hosts public installers, release notes and documentation only. Application source code is available in [BrunoBacelar/agent-sentinel](https://github.com/BrunoBacelar/agent-sentinel). Source availability does not itself grant an open-source licence.

Support: [bruno_bacelar@outlook.com](mailto:bruno_bacelar@outlook.com)
