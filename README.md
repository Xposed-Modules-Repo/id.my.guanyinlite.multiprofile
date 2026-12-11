# MultiProfile

**MultiProfile** is an Android app for per-app multi-account profiles, backup & restore, and device profile simulation — all in one place. Built for rooted phones with LSPosed.

## What it does

### Per-app Profiles (Data Profile)

- Create multiple data profiles for any installed app (Data Profile 1, 2, 3, ...).
- Each profile keeps its own app data in a separate slot (`data1`, `data2`, `data3`) inside the target app's `data/data`.
- Switch profiles with a single tap — the app moves the data folders with root, no re-login needed.
- Data Profile 1 keeps your original identity. Later profiles get a fresh device profile.

### Built-in Device Faker (LSPosed)

- The same APK is also an LSPosed module — no separate faker app needed.
- Every new Data Profile generates a full device profile: brand, model, fingerprint, Android ID, SIM country, hardware serial, Advertising ID, Media DRM ID, GSF ID, App Set ID, IP address.
- 60 real device profiles built in (Samsung, Pixel, Xiaomi, POCO, OnePlus, TECNO, Infinix, realme, vivo, OPPO, Nothing, Motorola, Sony, ASUS, Honor, and more).
- The faker config lives in `/data/adb/multiprofile/faker/<package>.json` (persistent across reboots) with a fallback in `/data/local/tmp`.
- The home screen shows a green glow when the module is active in at least one profiled app.

### Backup & Restore

- Back up any installed app (APK + data) into its own folder (`backup 1`, `backup 2`, `backup 3`, ...), renameable from the app.
- Up to 100 backups per app, newest first.
- Batch backup and batch restore (restores the newest backup for each selected app).
- Per-app popup with Restore / Data Only / Delete for each backup entry.
- Filter by status (All / Backed up / Not backed up), search with name lock, and a "Selected only" toggle.
- Backups are stored in `/sdcard/GuanYinBackup/`.

### Extract APK

- Extract the APK of any installed app (single APK, or split APKs as one `.apks` file).
- Fast app list with lazy icons and a custom loading spinner.
- After extraction: Go To Location, Open File, or Share.

### Launch

- Force-stop the target app first, then launch it fresh — so profile and faker changes take effect immediately.

## Requirements

- **Root** (KernelSU or Magisk) — required for profile switching, Android ID, backup/restore, and config writing.
- **LSPosed** (Vector LSPosed recommended) — required for the device faker. Enable the module in LSPosed, check the target apps in scope, then reboot.
- **Android 11+** (minSdk 30, targetSdk 34).

## Download

Get the latest release from [**Releases**](https://github.com/sys418/MultiProfile/releases) — download `MultiProfile-v1.0.apk`.

## Install

1. Download the APK from Releases.
2. Install it like a normal APK.
3. Open **LSPosed Manager** -> **Modules** -> enable **MultiProfile**.
4. Check the apps you want to fake in the module scope.
5. Reboot.
6. Open MultiProfile, grant root (Magisk / KernelSU).

## How to use

1. Open MultiProfile, tap an app, choose **Data Profile**.
2. Tap **+ Data Profile** to create a new profile (a fake identity is generated automatically).
3. Tap a profile to switch to it (or long-press an app on the home list to open Data Profile directly).
4. Use **Launch** from the per-app menu to restart the target app with the new profile.
5. Check the LSPosed status on the home screen — a green glow means the module is active.
6. For backups: tap **Backup & Restore**, tap an app to see its backups, or use batch backup / restore.

## Storage

| What | Where |
| --- | --- |
| Backups | `/sdcard/GuanYinBackup/<profile>/backups/` |
| Extracted APKs | `Downloads/GuanYinApkBackup/` |
| Faker config | `/data/adb/multiprofile/faker/<package>.json` (fallback: `/data/local/tmp/multiprofile/faker/`) |
| Profile slots | Inside the target app's `data/data` (`data1`, `data2`, `data3`) |

## Notes

- MultiProfile is a personal project. Use it on your own device, at your own risk.
- The faker changes what apps see (device model, IDs, etc.). Some apps (banking, e-wallets) have much stricter checks than a device-info app — a fake device alone does not guarantee they will work.
- Uninstalling MultiProfile does not delete profile slots in target apps or backups in `/sdcard/GuanYinBackup/`.

## About

Made by **GuanYinLITE** — [guanyinlite.my.id](https://guanyinlite.my.id)

Version: **1.0** (versionCode 1) · Package: `id.my.guanyinlite.multiprofile`
