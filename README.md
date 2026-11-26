# Dovetail beta for Windows

Dovetail is an auto-scheduling calendar: you enter tasks and fixed events, and it lays the tasks into your free time
around your Google and Microsoft calendars.

This repository only holds the installers and updates. The beta is invite-only: you can sign in once your email
address has been added.

## Install

1. Open the [latest release](https://github.com/rasimon22/dovetail-releases/releases/latest) and download the installer
   for your PC:
   - **`DovetailApp-win-Setup.exe`** for most PCs (Intel or AMD).
   - **`DovetailApp-win-arm64-Setup.exe`** for ARM PCs (Snapdragon, e.g. Copilot+ PCs). Not sure? Settings → System →
     About → "System type".
2. Run it. The beta installers aren't signed yet, so Windows may say it "protected your PC". Choose **More info** →
   **Run anyway**.
3. Dovetail installs for your Windows user only (no admin rights needed) and opens. Sign in with Google or Microsoft;
   sign-in finishes in your browser.

Windows 10 (version 1809) or later is required.

## Using it

- Closing the window keeps Dovetail running in the notification area (tray). Click the tray icon to bring it back;
  right-click it to quit.
- After signing in you can connect more Google or Microsoft accounts from Settings, and their calendars are added.
- Signing in on another PC with any of your connected accounts brings up the same calendars and tasks.

## Updates

Dovetail checks for updates on its own and downloads them in the background. An update installs the next time you
quit and reopen Dovetail, or right away from **Restart to update** in the tray menu. Your version is shown at the
bottom of Settings → Server.

## Uninstall

Settings → Apps → Installed apps → Dovetail → Uninstall. Your local settings stay in `%LOCALAPPDATA%\Dovetail`; delete
that folder too to remove everything from this PC.

## Problems?

If Dovetail misbehaves, the files `crash.log` and `update.log` in `%LOCALAPPDATA%\Dovetail` help explain why. Send
them along with what you were doing.
