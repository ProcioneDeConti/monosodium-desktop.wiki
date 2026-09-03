# Data, privacy and security

## Where your data lives

| Build | Location |
|-------|----------|
| Installer | `%LOCALAPPDATA%\Monosodium Desktop` |
| Portable exe | a `data` folder next to the exe, or `%LOCALAPPDATA%\Monosodium Desktop` if that folder is not writable |

The exact path in use is shown in **Settings -> Reset**.

What is kept there: settings, blacklist, saved searches, search history, collections, usage stats, the media cache, both sites' logins and the SauceNAO key, and the encryption vault marker. Downloaded images and videos are **not** here - they go wherever you chose in [Downloads](Downloads).

## How the app talks to e621 / e6AI

- **The frontend never calls e621 directly.** Every JSON API request goes through the Rust backend, which:
  - sets a descriptive `User-Agent` (`MonosodiumDesktop/<version> (by <username> on <host>)`, or `anonymous` when signed out) - never a fake browser one, as e621's API rules require
  - passes each call through a per-site **rate limiter** (a 2-request burst, refilling at 1 per second) so the app stays under e621's hard limit
  - attaches your API key as Basic Auth only when a call needs it
- **Media loads straight from the CDN** as plain image/video URLs, with no backend round-trip and no auth header - so your API key is never sent to a CDN host.
- Nothing is sent anywhere you did not ask for: no telemetry, no analytics, no "phone home". The only outbound connections are to e621/e6AI, to GitHub (only when you press "check for updates"), and to SauceNAO (only when you drop an image on the window).

## Credential storage

Your logins and the SauceNAO key are kept in an encrypted file (`credentials.dat`) in the data folder. By default it is encrypted with a **machine-bound key**. Turn on the password lock (below) to encrypt with a passphrase instead.

## The password lock

**Settings -> Encryption** encrypts your settings, saved searches and credentials with a password you choose. When it is on, the app asks for that password on launch before anything else loads.

- Enabling or disabling it restarts the app to migrate the files.
- **There is no recovery.** If you forget the password, the only way back in is a factory reset, which erases the encrypted data.

## Backup & restore

**Settings -> Backup & Restore** exports a single JSON file with your settings and **both sites' API keys**. You are strongly encouraged to password-protect it on export; an unencrypted backup holds the keys in plain text. Restore it on the same or another machine. See [Settings reference](Settings-Reference#backup--restore).

## Factory reset

**Settings -> Reset -> Erase all data** wipes everything the app has saved, in **both** possible storage locations (the portable `data` folder and the `%LOCALAPPDATA%` fallback), regardless of which one is active:

- settings, blacklist, saved searches, search history, collections
- usage stats and the favorites-analysis cache
- the media cache
- every stored login and the SauceNAO key
- the encryption password / vault

It does **not** touch downloaded image and video files. The wipe is deferred to the next launch (the media cache is locked while the app runs) and the app restarts into a clean first-run state, EULA and all.
