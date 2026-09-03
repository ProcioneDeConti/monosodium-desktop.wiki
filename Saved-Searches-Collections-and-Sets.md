# Saved searches, collections and sets

Three different ways to keep track of posts and searches. In short:

| | Where it lives | Needs an account | Holds |
|--|----------------|------------------|-------|
| **Saved searches** | this device | no | named queries |
| **Collections** | this device | no | posts |
| **Post sets** | your e621 account | yes | posts |

## Saved searches

**Menu -> Saved searches** is a list of named `{label, query}` shortcuts. When you have a non-blank search running, a "save current search" row appears at the top; give it a label and it joins the list. Click any entry to run it as a normal search. Create and delete only - no renaming or reordering (matching the reference app).

They are stored locally in their own file. e621 has no server-side saved-search feature, so there is nothing to sync.

## Collections

**Menu -> Collections** holds your own private, on-device post lists. No e621 account is needed and nothing is sent to the site.

- Each collection has a **title** and an optional **category** that groups it in the list.
- Add posts from the viewer's **collection** toolbar button, or the [multi-select bar](The-Results-Grid-and-Bulk-Actions#bulk-actions).
- Give a collection an **auto-download folder** and every post you add to it from then on is queued for [download](Downloads) there automatically.

## Post sets

**Account -> Your sets** (signed in only) are your e621 **server-side** post sets - the same ones you see on the website, usable as `set:<shortname>` in a search.

- Add the current post from the viewer's **Add to set** button, or a whole [multi-selection](The-Results-Grid-and-Bulk-Actions#bulk-actions) via **Add to set**.
- Because these live on e621, they sync with the website and count against e621's set rules.

## Search tabs

Keep several searches open at once and switch between them without losing loaded results. The tab strip appears once you have two or more tabs.

| Shortcut | Action |
|----------|--------|
| `Ctrl+T` | new tab (also **View options -> New tab**) |
| `Ctrl+W` | close the current tab |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | next / previous tab |
| `Ctrl+1` … `Ctrl+9` | jump to the nth tab |

Tabs are session-only - they are not saved when you close the app, and closing one is not undone by Back.
