# Installation and updates

## Requirements

- **Windows 10 (version 1809 / build 17763 or newer) or Windows 11**, 64-bit. This is what Tauri 2 supports; older Windows builds will not run it.
- **The WebView2 runtime.** Windows 11 ships it by default, and most up-to-date Windows 10 machines already have it through Microsoft Edge. If it is missing, the offline installer carries a full copy and the online installer downloads one - see below.
- **An e621 and/or e6AI account** is optional. It is only needed for voting, favoriting, dmail, comments, post sets, and blacklist sync. Plain browsing, searching, pools, the wiki and the forum all work signed out.

## Which download to pick

Every [release](https://github.com/ProcioneDeConti/monosodium-desktop/releases) has three flavors, and the two installers come as both an NSIS `.exe` and a WiX `.msi`. They are all the same compiled build - the only difference is how the WebView2 runtime is handled.

| File | Size | Use it when |
|------|------|-------------|
| `MonosodiumDesktop-<version>-offline-setup.exe` / `-offline.msi` | ~250 MB | You might not have the WebView2 runtime, or you want an install that needs no internet at all (air-gapped, locked-down machine). |
| `MonosodiumDesktop-<version>-online-setup.exe` / `-online.msi` | ~5 MB | The normal choice. Downloads the WebView2 runtime from Microsoft during setup only if it is not already present - on most machines it downloads nothing. |
| `MonosodiumDesktop-<version>-portable.exe` | ~12 MB | You want no installer at all. See below. |

`.exe` (NSIS) and `.msi` (WiX) do the same thing; pick whichever your environment prefers. NSIS is the more common choice for a personal machine.

## Installer vs portable

**The installers** register the app (Start Menu entry, uninstaller, file association for the app protocol) and install the WebView2 runtime if needed. Uninstall from *Settings -> Apps* like any other program. Your data is kept under `%LOCALAPPDATA%\Monosodium Desktop` - see [Data, privacy and security](Data-Privacy-and-Security).

**The portable exe** is a single self-contained file. No installer, no registry entries, no Start Menu shortcut. It stores its data in a `data` folder right next to the exe, so you can keep it on a USB stick or in a synced folder and carry your settings with it. If the folder the exe sits in is not writable (for example `C:\Program Files`), it falls back to `%LOCALAPPDATA%\Monosodium Desktop` and shows a small notice in *Settings -> Reset*. The portable build does **not** carry a WebView2 runtime copy, so it needs the runtime already installed.

## First run

1. On first launch you must accept the EULA before the app opens. If the EULA text changes in a later version you will be asked again.
2. The window opens on the default search for e621. Switch to e6AI from the **Account** menu.
3. Optionally sign in and set your content ratings - see [Accounts and sign-in](Accounts-and-Sign-In) and [Settings reference](Settings-Reference#content-ratings).

## Updating

The app does not update itself. To check, open **Menu -> Settings -> Updates** and press the check button - it asks GitHub whether there is a newer release and links you to it. Then download and run the new installer over the top, or replace the portable exe.

Your settings, logins, blacklist, saved searches, collections and stats are kept across updates (they live outside the install folder for the installer, and in the `data` folder for the portable build).

## Removing it

- **Installer:** uninstall from *Settings -> Apps*. This does not delete your data folder; remove `%LOCALAPPDATA%\Monosodium Desktop` by hand if you want a clean sweep, or use **Settings -> Reset** first (see [Data, privacy and security](Data-Privacy-and-Security#factory-reset)).
- **Portable:** delete the exe and its `data` folder.
- Downloaded images and videos are never touched by an uninstall or a reset - they stay wherever you saved them.
