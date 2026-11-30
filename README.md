<p align="center">
  <img src="icon.png" width="128" alt="FindMyHistory icon">
</p>

<h1 align="center">FindMyHistory</h1>

<p align="center">A jailbreak tweak that locally records the location, battery, and firmware history of your AirTags inside Apple's Find My app. All data stays on-device.</p>

<p align="center">
  <a href="https://github.com/liamschwie/FindMyHistory/releases"><img src="https://img.shields.io/github/v/release/liamschwie/FindMyHistory?include_prereleases&label=release&color=7c3aed" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/iOS-15.0%2B-7c3aed" alt="iOS 15.0+">
  <img src="https://img.shields.io/badge/jailbreak-rootful%20%7C%20rootless%20%7C%20roothide-7c3aed" alt="Rootful, rootless and RootHide">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPLv3-7c3aed" alt="GPLv3"></a>
</p>

## Features

FindMyHistory shows your AirTag history as a timeline and map trail with export. **All data stays on-device**, inside Find My's own sandbox container. Nothing is uploaded. AirTags only — owned and shared-with-you; never unknown/tracking-alert beacons, AirPods, or devices.

- **History timeline**: the clock matches Apple's close-button style and is prepared before the card's opening transition for already-confirmed AirTags. History shows the tag name, calendar-day sections,
  times with seconds, readable sources and accuracy. Tap a fix to show it on the map with its accuracy circle.
- **Map trail**: full time-ordered polyline, with 24h / 7d / 30d / All windows. The map loads when selected. Large
  histories show fewer pins while retaining every fix in the trail and export.
- **Battery categories**: decoded Find My states in one battery summary above the history list, with category labels and export. The AirTag
  card reuses Apple's native battery renderer in a separate indicator beside last-seen text on the verified
  iOS 17.3.1 Find My build. Native refreshes leave this indicator alone; location rows have no repeated battery icons. Unknown
  stays unknown; the icon does not claim an exact percentage.
- **Item Details**: expandable firmware, serial, ownership and separate legacy raw battery at the latest recorded fix. The summary shows fix count, date range and age of the latest fix.
- **Export**: CSV or JSON via the share sheet, with escaped text fields and fractional timestamp/accuracy precision.
  Files are prepared off the main thread, errors are shown, and temporary files are cleaned after sharing.
- **In-app Settings** (gear button): master logging on/off, retention (30/90/180/365 days / Forever), per-AirTag
  on/off toggles, precise accuracy formatting, and clear-all-data. Disabled tags remain selectable after clearing.
- **Consistent updates**: saved fixes, clearing and accuracy-format changes refresh open history. Superseded range
  queries and exports cannot replace newer selections. Pull-to-refresh reloads saved history only.
- **Reliable storage**: failed batches remain pending for retry; clearing runs on the logger queue and discards queued
  pre-clear fixes only after successful deletion. No history is deleted when updating the tweak.

## How It Works

Client-side capture in Apple's SearchParty layer (see `Tweak.xm`):
`SPOwnerSessionLocationFetch -receivedUpdatedLocation:` (locations) and
`SPBeaconManagerSimpleBeaconUpdateInterface -receivedSimpleBeaconUpdates:` (name/battery/firmware/serial/owner).
A native `SPBeaconManager` snapshot loads AirTag metadata at startup and on foreground entry. Previously confirmed
AirTag identities also load from saved history, without treating old battery/firmware as current.
Updates are joined in memory and written to WAL SQLite in a batched transaction (5 s debounce, force-flushed on
background/terminate under a background-task assertion). No main-thread I/O — the logging path, the History queries,
and every settings write run on background queues. Every hook is guarded — if a Find My update removes a hooked class *or selector*, the tweak
logs a warning, skips, and the History screen shows a visible "needs an update" banner instead of failing silently.

The item-detail History button is injected via `MSHookMessageEx` on `FindMy.FMItemDetailContentViewController`;
the tag identity comes from a single known-offset read of `itemViewModel.identifier` (no memory scanning).

## Known limitation — capture is foreground-only

History is recorded **only while Find My is open/refreshing**. AirTag locations are fetched by the `searchpartyd`
daemon and handed to the app on refresh (mostly foreground), so you must open Find My to record new points.
AirTags also don't report continuously — location comes from nearby iPhones and is throttled by Apple — so history
is inherently sparse, not a live track. Passive daemon hooks do not themselves request fresh reports. An active,
bounded background wake/fetch is still being investigated; this release adds no scheduler or permanent keepalive.

Startup no longer depends only on a later simple-beacon update: a native snapshot bootstraps the AirTag catalog.
Buffered recovery files from the earlier investigation are validated and imported transactionally on-device; failed
imports retain their file and replay is deduplicated. Integration checks after installation are still pending.

Decoded battery categories are `unknown`, `highPower`, `fresh`, `earlyLife`, `lateLife`, `replace`, and `dead`.
Apple's approximate display fill is reused; it is not a measured charge percentage or a battery-health estimate.
Historical `battery_raw` values use a separate, unverified path and are never converted retroactively. New exports
append `battery_status`. Reports may be cached. The native card icon is guarded by the exact Find My binary UUID
and runtime field layout; other builds retain the original card and can show categories in History.

## Compatible Versions

Tested only on iPhone 15 Pro Max, iOS 17.3.1, Relaxin/RootHide (ElleKit). iOS 16.5.1–17.3.1 is plausible but unverified, and Find My's internals may differ on other versions.

## Installation

### From a .deb (Releases)

1. Download the package for your jailbreak from [Releases](https://github.com/liamschwie/FindMyHistory/releases):

   | Jailbreak | Package ends in |
   | --- | --- |
   | Rootless (Dopamine, palera1n) | `_iphoneos-arm64.deb` |
   | RootHide (Dopamine RootHide, Relaxin) | `_iphoneos-arm64e.deb` |
   | Rootful (unc0ver, checkra1n, palera1n rootful) | `_iphoneos-arm.deb` |

2. Install it with Sileo, Zebra, or Filza.
3. Open Find My.

Logs: `idevicesyslog -m '[FMH]'`.

### Building from source

Requires [Theos](https://theos.dev/docs/installation). RootHide packages also need [RootHide Theos](https://github.com/roothide/theos).

```bash
git clone https://github.com/liamschwie/FindMyHistory.git
cd FindMyHistory
make package FINALPACKAGE=1    # rootless package in packages/
./scripts/build-release.sh     # rootful, rootless and RootHide packages in packages/
```

## Data, privacy & uninstall

- DB: `<Find My data container>/Library/Application Support/FindMyHistory/history.sqlite` (WAL), resolved at runtime
  via `NSHomeDirectory()`. One row per AirTag fix:
  `tag_id, tag_name, lat, lon, h_acc, timestamp, source, battery_raw, battery_label, firmware, is_owned, serial_number, created_at`.
- Only your AirTags, only on your device, only inside Find My's sandbox. No keychain access, no accessory keys,
  no network. Owner email handles are used in memory only to classify owned/shared and are never written to the DB.
- **Uninstall**: remove the package (`dpkg -r com.liamschwie.findmyhistory` or via Sileo) — it installs only
  `FindMyHistory.dylib` + `.plist`. The history DB lives in Find My's container; use **Settings → Clear all history**
  first if you want it gone.

## Status

v0.2.5 prepares History before the item-card transition using a main-queue snapshot of confirmed AirTag identities.
The button no longer waits for the post-animation metadata callback or logger queue. Saved identities publish at
database startup; live metadata refreshes update the snapshot. Unconfirmed items retain the existing metadata-gated
fallback, and the action resolves the currently selected tag. A signed native lifecycle check on the test phone
found exactly one button ready before each of five transitions (about 1 ms of setup). Host tests and both builds
pass. Full updated-package install/relaunch remains to be confirmed. Background refresh remains disabled.

## Requirements

- Jailbroken iOS 15.0 or later (rootful, rootless, or RootHide)
- A tweak injection platform such as ElleKit, Substitute, or Substrate

## License

This project is made available under the [GNU GPLv3](LICENSE).

<sub>Made by [liamschwie](https://github.com/liamschwie) · [More tweaks](https://github.com/search?q=user%3Aliamschwie+topic%3Ajailbreak-tweak&type=repositories)</sub>
