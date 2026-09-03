# Settings reference

Open with **Menu -> Settings**. Every section, top to bottom.

## Accounts

Per-site username + API key for **e621** and **e6AI**, entered independently. "Manage API access on ..." opens the site's account page where you generate a key. See [Accounts and sign-in](Accounts-and-Sign-In). Keys are stored in the encrypted local vault; **Sign out** clears one.

## Content ratings

- **Adult mode** - master switch. While off, results are locked to **Safe** no matter what the checkboxes say.
- **Safe / Questionable / Explicit** - which ratings to include once adult mode is on. At least one must stay ticked.

The choice is applied to every search automatically. This is separate from the [blacklist](The-Blacklist).

## Blacklist

The blacklist editor, with **Import from account**, **Push to account**, **Sort A-Z**, and the **tester**. Full syntax on [The blacklist](The-Blacklist).

## Appearance

- **Theme** - System, Light or Dark. System follows Windows and updates live.
- **Accent color** - eight presets plus a custom color picker.
- **Default thumbnail size** - the size a new grid starts at (the View options slider changes it per session).

## Video

Defaults for the [post viewer](The-Post-Viewer#media)'s video player:

- **Loop videos by default**
- **Autoplay videos when opened**
- **Default speed** - 0.25x to a few times normal

## Downloads

The default destination folder. Left unset, images go to **Pictures** and videos to **Videos** (both under a `Monosodium Desktop` subfolder). "Choose folder" picks a single folder for everything; "Reset" goes back to the default. See [Downloads](Downloads).

## Encryption

Off by default. When on, your settings, saved searches and saved credentials are encrypted with **a password you choose** instead of the machine-bound key used otherwise - so the files can't be read by copying them to another machine.

- Enabling or disabling **restarts the app** to re-encrypt the files cleanly.
- **There is no password recovery.** Forgetting it means a [factory reset](Data-Privacy-and-Security#factory-reset) and starting over.

See [Data, privacy and security](Data-Privacy-and-Security#the-password-lock).

## Backup & Restore

- **Export backup** - a portable JSON snapshot of your settings **and both sites' credentials**. You are offered encryption with a password; if you decline, a warning tells you the file will contain your API keys in plain text.
- **Import backup** - restore one, prompting for the password if it is encrypted (retries in place on a wrong password).

## Reverse Image Search

Your **SauceNAO API key**, required for [drag-and-drop reverse image search](Reverse-Image-Search).

## Cache

The app's embedded browser caches thumbnails, samples and full media on disk as you view them.

- **Current usage** - how much space it is using (Refresh to recheck).
- **Size limit** - a slider. **Applies on the next launch** - the cache is locked by the browser process while the app runs.
- **Clear cache** - marks it for deletion on the next launch; a "Restart now" button appears.

## Legal

Confirms you have accepted the EULA, and a **Read EULA Again** button.

## Updates

**Check for updates** asks GitHub whether there is a newer release and links to it. Nothing is downloaded or installed automatically. See [Installation and updates](Installation-and-Updates#updating).

## Reset

- Shows **where local data is stored**, and warns if the program directory was not writable and data landed in `%LOCALAPPDATA%` instead.
- **Erase all data** - a full [factory reset](Data-Privacy-and-Security#factory-reset). Type `ERASE` to confirm, then the app restarts clean.
