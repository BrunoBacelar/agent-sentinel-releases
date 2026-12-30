# Agent Sentinel — 1.0.7

A free macOS menu bar app that keeps your Mac awake while coding agents work, offers closed-lid protection and can use a backup hotspot when Wi-Fi fails.

[Download 1.0.7](https://github.com/BrunoBacelar/agent-sentinel-releases/releases/download/v1.0.7/Agent-Sentinel-1.0.7-macos-arm64.zip) · [Latest release](https://github.com/BrunoBacelar/agent-sentinel-releases/releases/latest) · [Website](https://agent-sentinel-app.pages.dev/en/) · [Installation guide](https://agent-sentinel-app.pages.dev/en/installation/)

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
- Uses the native design and Eye icon, with Portuguese (Portugal), English and Spanish interfaces. Uses only event metadata; conversation content is not stored or sent.

## What's new in 1.0.7

- Fixed: with the lid closed and an external display and charger connected, the Mac slept and locked when the last agent finished, or after eight hours even with agents still working.
- With the lid closed and either the charger or the display missing, the service still asks macOS to sleep when protection ends.

## What's new in 1.0.6

- The icon and panel say whether you can close the lid, and warn when there is a risk.
- Sturdier closed-lid service: checked at launch, replaced after updates and registered again if macOS does not start it.
- Long tools, background tasks and subagents keep the Mac awake for up to 90 minutes without new events.
- Fixed the Location request that never appeared, which kept the backup hotspot from working on new installations.
- The app leaves alone a hotspot you chose yourself.

- New: the app opens at login. You can turn this off in System Settings.

**Updating:** quit the running version first, replace the app in Applications and open it with the lid open. Allow it in System Settings > General > Login Items & Extensions, allow notifications, and allow Location if you use the backup hotspot. Wait until the panel says the lid can be closed.

## Requirements and current limits

- **macOS 14 or later, Apple Silicon.**
- Locally signed, without Apple notarization. Follow the installation guide without disabling system protections. Local-signature updates may require permissions to be approved again.
- macOS Location permission is used to identify Wi-Fi networks. The app does not store or transmit your position.
- With the backup hotspot enabled, the app tests Internet access while protection is active at Apple and Cloudflare addresses.
- Closed-lid protection requires its authorized system service. Keep the Mac ventilated. Operation with an external display and charger has been tested; general battery-only/no-display compatibility is not fully qualified.
- With 1.0.7, the service started, held protection during agent work and recognised a closed Mac connected to displays and power as in use. The end of work in that condition, displays unplugged with only the charger connected, displays asleep, a closed lid on battery without a display, and an app-initiated switch to a phone hotspot, are **not yet proven** with this version.
- A December 2 field log, with an earlier version, continued while the lid was closed. Agent completion events were followed by protection release. The app was no longer protecting work when connectivity failed, so that run did **not** validate an app-initiated hotspot handoff.
- Hotspot association has been observed, but complete automatic Internet recovery remains under validation. The phone must expose its network and have working mobile data.
- Cursor task integration and installation on other Macs still need field validation.

See the [terms](https://agent-sentinel-app.pages.dev/en/terms/) and [privacy policy](https://agent-sentinel-app.pages.dev/en/privacy/).

## Verify the download

Each release includes a SHA-256 checksum file. For this release:

```sh
shasum -a 256 Agent-Sentinel-1.0.7-macos-arm64.zip
```

Compare the result with `SHA256SUMS-1.0.7.txt` attached to the release.

## About this repository

This repository hosts public installers, release notes and documentation only. Application source code is available in [BrunoBacelar/agent-sentinel](https://github.com/BrunoBacelar/agent-sentinel). Source availability does not itself grant an open-source licence.

Support: [bruno_bacelar@outlook.com](mailto:bruno_bacelar@outlook.com)
