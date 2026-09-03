# Troubleshooting

## The app won't start / shows a blank white window

Almost always a missing or broken **WebView2 runtime**.

- Install the **Evergreen WebView2 Runtime** from Microsoft, or use the **offline installer** from [Releases](https://github.com/ProcioneDeConti/monosodium-desktop/releases), which carries its own copy.
- On Windows 10, updating Microsoft Edge also installs it.
- You need **Windows 10 1809 or newer** - older builds are not supported. See [Installation and updates](Installation-and-Updates#requirements).

## The Ctrl+Shift+E hotkey does nothing

Another program already holds that global shortcut - often a **previous copy of this app still in the tray**. Right-click that tray icon and Quit, then relaunch. The app deliberately starts without the hotkey rather than crashing when the shortcut is taken.

## "Program directory not writable - files are stored in AppData"

Shown in **Settings -> Reset** for the portable exe when the folder it sits in (for example `C:\Program Files`) is read-only. The app falls back to `%LOCALAPPDATA%\Monosodium Desktop`. Move the exe somewhere writable (your user folder, a USB drive) if you want portable data.

## Clearing the cache or changing its size does nothing until I restart

Expected. The embedded browser locks its cache directory while the app runs, so both the size limit and "Clear cache" are applied on the **next launch**. Use the "Restart now" button that appears.

## The update check says "No releases published yet" or errors

The checker looks at `github.com/ProcioneDeConti/monosodium-desktop`. If the repository is private or has no published release, you get a neutral "No releases published yet" line. Otherwise check your connection.

## Images or searches are slow / I see "503" errors

e621's API has a hard limit of 2 requests per second and the app throttles itself below that. A burst of 503s usually means e621 itself is under load - wait and retry with the Refresh button. The app never bypasses its own rate limiter.

## A post I expect isn't showing

- Check your **content ratings** (Settings) - only Safe shows by default.
- Check the **blacklist** - use the tester in Settings with the post's ID or URL to see which rule hides it. Turn on **View options -> Show blacklisted posts** to reveal hidden posts with a caution stripe.

## I forgot my encryption password

There is no recovery. The only way back in is **Settings -> Reset** (which you can reach from the unlock screen's reset option), and that erases the encrypted data. Restore from a [backup](Data-Privacy-and-Security#backup--restore) if you have one.

## Voting / favoriting / commenting is greyed out

You are not signed in for the active site, or the API key is wrong. Re-check **Settings -> Accounts** - remember e621 and e6AI are separate logins.

## Closing the window doesn't quit the app

By design - it hides to the tray. Right-click the **tray icon -> Quit** to exit. See [Tray, hotkey and notifications](Tray-Hotkey-and-Notifications).

## Still stuck?

Open an [issue](https://github.com/ProcioneDeConti/monosodium-desktop/issues) with your Windows version, the app version (Settings footer or **Menu -> About**), and what you were doing.
