# Trade Circle releases

Native local trading journal for Android 12 and newer.

[Download the latest APK](https://github.com/prvenx/trade-circle-updates/releases/latest).

Install over the existing app without uninstalling. Export an encrypted backup before upgrading. Version 3.1.1 and newer include the update feed: Settings → App updates → Check for updates.

## Version 3.2.0: local storage and transfer

Supabase, online accounts and friend-count sharing have been removed. Journal data and charts stay on your phone. Settings → Save backup to Drive or device creates one encrypted file containing all trades and charts. Choose Google Drive in Android's file picker, or save locally. The Drive app handles its own account sign-in. Settings → Share backup to another phone provides an encrypted file through Android sharing. On the new phone choose Restore and enter the same backup password.

Backup is manual, not automatic cloud sync. There is no app backup subscription; your Drive quota and network charges apply. Confirm Drive upload and successful restoration before deleting your old phone's data. Physical-device Drive/sharing tests are pending.

This repository hosts public app releases only. It never stores private journal files or signing keys.

## Desktop 1.0.0

[Download Mac (Apple Silicon) and Windows (x64)](https://github.com/prvenx/trade-circle-updates/releases/tag/desktop-v1.0.0).

Dedicated offline desktop app with bundled runtime, journal, charts, analytics, CSV and encrypted backup compatible with Android. Mac: open the DMG and drag the app to Applications. Windows: extract the entire ZIP and run Trade Circle.exe. Desktop updates are manual downloads.

Mac UI and 36 core checks passed. Windows package was cross-built and checked but has not been run on Windows. Mac is not notarized/Developer ID signed; Windows is not publisher-signed. See the release's readiness report and installation instructions. Android's latest-release update feed remains unchanged.
