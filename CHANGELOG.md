# Changelog

Public release notes for Flare Drive, newest first.

## 2.3.0 — 2026-12-25

- Look for the new white car and blue signal icon. In Settings > Appearance, choose an accent for buttons and highlights while keeping the Fjord backgrounds in light and dark mode.
- Status now shows an illustration of your car when Flare Drive recognises the model, along with the connection state and when the car was last read.
- In Plugins, compare the version last detected on the car with the available release, follow download progress and delete a download from your phone. Open Release options to find earlier versions when available.
- Saved reports now use the name of the operation you ran. The result of a head unit restart appears at the top of the operation screen.
- System copy is no longer available in Diagnostics. You can still save and share diagnostic reports.
- Flare Drive now rejects car links with an invalid head unit address and performs stricter checks on plugin downloads.

## 2.2.9 — 2026-11-26

- Diagnostic reports, the live log and log cleanup now read Android Auto's persistent service logs kept across head-unit restarts, while still working with older AA-EntryNav releases.

## 2.2.8 — 2026-11-24

- **BoostDeck**, **ShiftDeck**, **Bootmod3 Suite**, **MHD+ Suite** and **Engine Fault Codes** in **Plugins** now install on any head unit firmware, at your own risk.
- **App updates** now has its own row in **Settings**, and **Share compatibility results** moved to **Settings › Security & privacy**.

## 2.2.7 — 2026-11-23

- New in-app updates in **Settings › About › App info**: Flare Drive checks the signed catalog for newer versions, shows an update row on **Status** and a dot on **Settings** when one is available, verifies the download, and opens Android's installer.

## 2.2.6 — 2026-11-23

- Turning on **Sound through Android Auto** in **Plugins › Android Auto › Settings** now prompts to restart the head unit so song info in the cluster and on the Media tile starts straight away.
- **Use the car's GPS** in **Plugins › Android Auto › Settings** now notes that the phone's Location setting must stay on for navigation apps.

## 2.2.5 — 2026-11-23

- New opt-in **Share compatibility results** switch under **Settings › About** (off by default): sends anonymous pass or fail results for each firmware, iDrive version, and plugin version once online to help verify compatibility across EntryNav2 units.
- Removed the release list URL from **Settings › About › App info**.

## 2.2.4 — 2026-11-23

- Faster head-unit reads on connecting: status appears straight away while companion plugins are checked in parallel.
- Downloading a newer release for a plugin now deletes previous versions stored on the phone once the new download is verified.
- Removed the built-in default password and added opt-in on-device encrypted password saving backed by Android Keystore.
- Switched to a signed, minified release APK (3.53 MB).
- Fixed Status briefly showing "The last read failed" while the first read after connecting was still running.
- Fixed a stray symbol at the end of "Checking for updates…" and "Downloading…" on plugin pages.
