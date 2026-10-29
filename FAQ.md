# FAQ

**Is this made by e621?**
No. It is an unofficial, personal project with no affiliation to or endorsement from e621 or e6AI. It uses only their public API.

**Does it work on Windows 10?**
Yes - Windows 10 version 1809 (build 17763) or newer, 64-bit. Also Windows 11. The "Windows 11 only" claim in older docs was wrong.

**Mac or Linux?**
No. It is Windows-only and built on WebView2.

**Do I need an account?**
Only for voting, favoriting, comments, dmail, post sets, and blacklist sync. Browsing, searching, pools, the wiki and the forum all work signed out. See [Accounts and sign-in](Accounts-and-Sign-In).

**Why does it want an API key instead of my password?**
That is how e621's API authenticates. The key is stored encrypted on your machine and only sent to e621 itself. You can revoke it on the site at any time.

**Why do only safe posts show up?**
That is the default. Turn on **Adult mode** in **Settings -> Content ratings** and pick the ratings you want.

**Which installer should I download?**
The **online** one (~5 MB) unless you specifically need an offline install - see [Installation and updates](Installation-and-Updates#which-download-to-pick).

**Where are my downloads / settings kept?**
Downloads go to your Pictures/Videos folder (or a folder you pick). Settings live in `%LOCALAPPDATA%\Monosodium Desktop`, or next to the exe for the portable build. See [Data, privacy and security](Data-Privacy-and-Security).

**Does it send any data anywhere?**
Only to e621/e6AI (for browsing), to GitHub (only when you check for updates), and to SauceNAO (only when you drop an image on the window). No telemetry or analytics.

**Does it auto-update?**
No. Check manually in **Settings -> Updates**, then run the new installer.

**Closing the window doesn't quit it - is that a bug?**
No, it hides to the system tray. Use the tray icon's **Quit**. See [Tray, hotkey and notifications](Tray-Hotkey-and-Notifications).

**Can I move my setup to another PC?**
Yes - **Settings -> Backup & Restore** exports an (optionally encrypted) file you can import elsewhere. Or just copy the portable exe and its `data` folder.

**I forgot my encryption password.**
There is no recovery. You will have to reset (which erases the encrypted data) unless you have a backup.

**Is it AI-generated?**
Parts of it, and some of its dependencies, were written with AI assistance - the author is upfront about this in the README's disclaimer. If that bothers you, do not use it.

**Is Gus (Talk to Gus) an AI chatbot?**
No. He is hand-written rules plus a small local Markov "babbler" - no LLM, no online AI service, and nothing you type to him leaves your machine. See [Games and Gus](Games-and-Gus#is-gus-an-ai).

**How do I report a bug or ask for a feature?**
Open an [issue](https://github.com/ProcioneDeConti/monosodium-desktop/issues). Include your Windows version and the app version from **Menu -> About**.
