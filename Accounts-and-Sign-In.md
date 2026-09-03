# Accounts and sign-in

## Do I need an account?

No, not for most things. Browsing, searching, pools, the tag wiki, the forum (reading), and the post viewer all work signed out.

You need to sign in for:

- **Voting** and **favoriting**
- **Comments** and forum **replies**
- **Dmail** (private messages)
- **Post sets** (server-side)
- **Blacklist sync** (import from / push to your account)
- Searches like `fav:me` and your own profile

e621 and e6AI are separate sites with separate accounts. You can sign into one, both, or neither.

## Signing in

The app authenticates with your **username** and an **API key** - not your password.

1. Open **Menu -> Settings -> Accounts**.
2. For the site you want, click **Manage API access on e621 / e6AI**. This opens your account page on the site in your browser.
3. On that page, find the **API Access** / **Manage API Access** section and generate a key. Copy it.
4. Back in the app, enter your username and paste the key, then **Save**.

The key is stored in an encrypted local vault on your machine (see [Data, privacy and security](Data-Privacy-and-Security)). Use the eye icon to reveal what you have entered. **Sign out** clears it.

## Switching sites

Use the **Account** menu (top right) to switch between e621 and e6AI, or click the **site button** in the top bar. The window title and that button always show which site you are on, and the connection dot next to it is green when the site is reachable, amber while checking, and red when it is not.

Each site keeps its own login, blacklist is shared in Settings but applies per whatever site you are viewing, and searches/tabs reset when you switch.

## Profiles

Open your own profile from **Account -> Profile**, or any uploader's from the **uploader row** in a post's info panel. A profile shows the avatar, level badge, join date, stats, feedback, and about / artist-info text, with shortcuts to that user's **Posts** (`user:<name>`) and **Favorites** (`fav:<name>`).

## The Messages badge

When signed in, the Account menu shows a dot when you have unread [dmail](Forum-and-Messages#messages-dmail). The app polls your profile about once a minute to keep it current, and will raise a desktop notification for new mail or forum activity while the window is hidden - see [Tray, hotkey and notifications](Tray-Hotkey-and-Notifications).
