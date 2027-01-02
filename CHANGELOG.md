# Changelog

All notable changes to Beyond the Devices are documented in this file. Versions
follow the **macOS app** release train; the Android companion is released
alongside it and keeps its own Play Store version codes.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.4] - 2027-01-02

macOS artifact: `BeyondTheDevices-2.0.4.dmg`
SHA-256: `642dc4780d933d28f62dbdf8d6a72e9e84d8e3dd1c289f2a729fa14736afed58`

### Changed

- **A new home online.** Updates, downloads and links now live at
  btd.madebyvc.com. This release moves the built-in updater there directly —
  after installing, future updates come straight from the new address.
- No functional changes in this release.

## [2.0.3] - 2027-01-01

macOS artifact: `BeyondTheDevices-2.0.3.dmg`
SHA-256: `b49415034ba0bb5811de460ad4ed7b597d212c2afcbe59346db6c5cb3b9159f9`

### Added

- **Redesigned Overview dashboard.** The hero card now pairs device status with
  link health and feature controls, with larger live status tiles and a clear
  local-link footer. Quick actions use quieter tiles, and empty states across
  Clipboard, Now Playing, Activity and Unread are consistent and actionable.
- **Richer live cards.** Populated notifications and activity use two-column
  layouts on wide cards, and clipboard rows show direction and pin states.
- **Sidebar on Overview.** The left rail now stays visible on every pane,
  including Overview.

[2.0.3]: https://github.com/VatsalDC/beyond-the-devices-public/releases/tag/v2.0.3

## [2.0.2] - 2026-12-14

macOS artifact: `BeyondTheDevices-2.0.2.dmg`
SHA-256: `057672178841bf6eb7615351b14864f53874ffb202d951edbe8b801b5539be0e`

### Fixed

- **Hotspots.** The Mac and phone no longer need to be on the normal home
  Wi-Fi. The link works over a phone hotspot, a hotspot shared by another
  device, and Wi-Fi networks without validated internet, instead of waiting
  for a network it would never see.
- **Reconnecting after a network change.** The Mac advertises over Bonjour
  again, so moving between networks no longer strands the phone on a stale
  address. The pairing survives; no re-pair is needed.
- **Launch.** The mark now spins on the Android 12+ system splash while the app
  assembles, then zooms into the app, instead of holding a slow multi-second
  intro. The pre-12 intro was cut to under half a second.

### Changed

- **App Casting is on hold.** It is no longer advertised or offered in this
  build while the remaining work is finished. Existing features are unaffected.
- **Launch offer extended.** The Android Premium Pass launch discount is 50%
  off — US$2.49 instead of US$4.99 — until 24 December 2026 at 00:00 UTC.

[2.0.2]: https://github.com/VatsalDC/beyond-the-devices-public/releases/tag/v2.0.2

## [1.3.1] - 2026-11-27

macOS artifact: `BeyondTheDevices-1.3.1.dmg`
SHA-256: `ab941bca3538bdf23035b040222adf759a686a099356a309218671a6a4f4cd8f`

### Fixed

- **Keychain pre-prompt** — the "One-Time Security Setup" screen now appears
  only when the app actually has no stored identity. A normal update reuses the
  existing key, so the app no longer announces a macOS password prompt that
  never comes.
- **File browsing cancellation** — changing folders no longer aborts an
  in-flight download, video stream or pending file operation. Only a lost
  session or a device switch tears those down.
- **Notification read state** — a re-post of the same alert keeps its read
  state, changed content becomes unread, and the unread badge clears when the
  notifications inspector is opened.
- **Media stream cleanup** — the local video stream server stops when its helper
  process exits instead of streaming into nothing.
- **Device switching** — in-flight downloads, ranges and file operations fail
  cleanly when the paired phone changes.

### Changed

- **Bounded history** — the message archive keeps the newest 1,000 messages
  across all conversations, and in-memory chats follow the same limit, so a
  long-running app no longer grows without bound.
- **Local media server** — the stream server binds to loopback only and validates
  content types before serving a file.

### Removed

- Unused notification/media feature indicators in the Mac rail that could never
  reflect real state.

[1.3.1]: https://github.com/VatsalDC/beyond-the-devices-public/releases/tag/v1.3.1

## [2.0.0] - 2026-12-08

macOS artifact: `BeyondTheDevices-2.0.0.dmg`
SHA-256: `94d88f7d202ebc51d5145bdb49bece01ab16c6287f7c68bdb39cb65a7bece963`

### Added

- **Find My Device, both ways** — ring your phone from the Mac or your Mac
  from the phone. Rings even when silenced, auto-stops after 30 seconds,
  and the Stop action stays reachable without the link.
- **One-tap sign-in codes** — mirrored notifications carrying a verification
  code gain a Copy code action on the Mac.
- **Richer notifications** — 96x96 app icons ride along with mirrored
  notifications, and swiping one away on the Mac clears it on the phone.
- **Battery alerts** — each side warns once per discharge cycle when the
  peer drops to 15% while unplugged.
- **Clipboard search and pins** — filter the Mac history live; pins float to
  the top and survive the 40-item cap.

### Changed

- **Steadier reconnects** — a manual Mac address fallback for VPN-blocked
  networks, and duplicate-safe retries on every side-effecting action.
- **Correct launch pricing** — the Premium Pass shows and charges Play's
  live offer price, including the launch offer discount.

## [1.3.0] - 2026-11-22

macOS artifact: `BeyondTheDevices-1.3.0.dmg`
SHA-256: `f93213ddbc778c7a809498f51009b5276ee143b6796a373b22fdc3b67eedd7d1`

### Added

- **Home-screen widgets** — battery rings for your phone and Mac, a Mac
  battery bar, a Command Center for sync and playback, and Now Playing, on the
  phone's home screen.
- **Per-widget appearance** — long-press a widget to set its opacity, from
  fully solid to fully clear, independently of the others.
- **One-time Security Setup screen** — the Mac app now explains the Keychain
  prompt before macOS shows it on first launch (and once per updated build).

### Changed

- **Charging detection** — charging is now reported whenever the Mac is on
  power, not only while the battery is actively filling, so a Mac holding at
  80% on the charger reads as charging.
- **Widget colour** — widgets follow the battery level: green when charging or
  healthy, yellow in the middle, orange when low, red when critical.

[1.3.0]: https://github.com/VatsalDC/beyond-the-devices-public/releases/tag/v1.3.0
