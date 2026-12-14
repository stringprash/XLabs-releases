# XLabs

**Your own team of AI bots, in a desktop app.** This repository hosts the XLabs desktop installers and the feed that installed apps read to update themselves.

[![Latest release](https://img.shields.io/github/v/release/stringprash/XLabs-releases?label=latest&color=10b981)](https://github.com/stringprash/XLabs-releases/releases/latest)

## Download

| Platform | Download | Notes |
|---|---|---|
| **Windows 10/11 (x64)** | [XLabs-setup.exe](https://github.com/stringprash/XLabs-releases/releases/latest/download/XLabs-setup.exe) | One-click, per-user install. No admin rights needed. |
| macOS | Coming soon | |
| Linux | Coming soon | |

The link above always gives the newest version. Older versions are on the [releases page](https://github.com/stringprash/XLabs-releases/releases).

## Install on Windows

1. Download **XLabs-setup.exe** and run it.
2. The installer is not code-signed yet, so Windows SmartScreen shows **"Windows protected your PC"**. Choose **More info → Run anyway**.
3. XLabs opens when the install finishes. It is added to the Start menu as **XLabs**.

## Sign in

XLabs signs in with your XLabs account in your web browser:

1. Click **Sign in** in the app. Your browser opens the XLabs sign-in page.
2. Enter your email and the 6-digit code we send you.
3. The browser shows **"You're signed in"**. Go back to XLabs; you can close that tab.

The app keeps its own session for 30 days. Signing out of the website does not sign you out of the app, and signing out of the app (**Settings → App → XLabs account → Sign out**) does not sign you out of the website.

## Updates

XLabs updates itself from this repository. When a newer version is published, the app downloads it in the background and installs it when you restart XLabs (or when you choose **Restart** on the update notice).

## Where XLabs keeps your data

| What | Where (Windows) |
|---|---|
| Bots, chats and settings | `%USERPROFILE%\.xlabs` |
| App preferences and logs | `%APPDATA%\XLabs` |
| Program files | `%LOCALAPPDATA%\Programs\xlabs` |

Uninstalling XLabs (**Settings → Apps → XLabs → Uninstall**) leaves `.xlabs` in place, so your bots and chats are still there if you install it again.

## Release notes

### 0.2.0

- First XLabs desktop release for Windows.
- Sign in through the browser with your XLabs email code.
- Automatic updates from this repository.
- Its own data folder (`~/.xlabs`), so it runs alongside other apps.

> **Test build:** 0.2.0 signs in with the account site at `http://127.0.0.1:3000`, so it can only sign in on a computer running that site.

---

### For maintainers: publishing a release

Each release must carry the installer, its `.blockmap` and `latest.yml`, or installed apps stay on their version.

1. Raise `version` in `package.json` (a published version is never rebuilt).
2. Build with the account site baked in:
   ```powershell
   $env:XLABS_ACCOUNT_ORIGIN = "https://<account-site>"
   pnpm package:win
   ```
3. Check `release\win-unpacked\resources\app-update.yml` names `stringprash/XLabs-releases` and has no `publisherName` (an unsigned build with one rejects every update).
4. Publish:
   ```powershell
   cd release
   Copy-Item XLabs-<version>-setup.exe XLabs-setup.exe
   gh release create v<version> --repo stringprash/XLabs-releases --title "XLabs <version>" --latest `
     XLabs-<version>-setup.exe XLabs-<version>-setup.exe.blockmap latest.yml XLabs-setup.exe
   ```
