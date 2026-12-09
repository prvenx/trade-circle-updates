# Trade Circle Android releases

Native local trading journal for Android 12 and newer.

[Download the latest APK](https://github.com/prvenx/trade-circle-updates/releases/latest).

Install over the existing app without uninstalling. Export an encrypted backup before upgrading. Version 3.1.1 and newer include the update feed: Settings → App updates → Check for updates.

## Version 3.2.0: local storage and transfer

Supabase, online accounts and friend-count sharing have been removed. Journal data and charts stay on your phone. Settings → Save backup to Drive or device creates one encrypted file containing all trades and charts. Choose Google Drive in Android's file picker, or save locally. The Drive app handles its own account sign-in. Settings → Share backup to another phone provides an encrypted file through Android sharing. On the new phone choose Restore and enter the same backup password.

Backup is manual, not automatic cloud sync. There is no app backup subscription; your Drive quota and network charges apply. Confirm Drive upload and successful restoration before deleting your old phone's data. Physical-device Drive/sharing tests are pending.

This repository hosts public app releases only. It never stores private journal files or signing keys.
