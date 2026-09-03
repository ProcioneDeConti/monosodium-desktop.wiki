# The results grid and bulk actions

## The grid

Posts load into a Pinterest-style masonry grid that keeps each post's real aspect ratio instead of cropping to a square, and pages in more results as you scroll. The columns resize with the window.

Set the tile size with the **Thumbnail size** slider in **View options** (eye icon). The default size is remembered in Settings -> Appearance.

## What's on a thumbnail

**Always visible, top-right:**

- a **rating chip** - `S`, `Q` or `E`
- a **media-kind chip** - a clapperboard for video (with its runtime), an animated-image icon for GIF/APNG, a plain image icon otherwise
- a **gold star** when the post is in your favorites

**On hover, bottom scrim:**

- the **artist name(s)**
- a stats bar: `#id`, score, favorite count, filetype
- quick-action buttons: **favorite**, **upvote**, **download**

A post that is blacklisted but shown anyway (because you turned on "Show blacklisted posts") gets a yellow caution stripe - see [The blacklist](The-Blacklist#showing-hidden-posts).

## Keyboard navigation

Click the grid once to give it focus, then:

| Key | Action |
|-----|--------|
| `↑` `↓` `←` `→` or `h` `j` `k` `l` | move the focus ring |
| `Enter` / `Space` | open the focused post (or select it, in multi-select) |
| `Home` / `End` | jump to the first / last result |

## Multi-select

Turn on the **Select** button in the top bar, or `Ctrl`/`⌘`-click (or `Shift`-click) any thumbnail. Then:

- **click** a post to select or deselect it
- **`Shift`-click** to select a range
- **`Esc`** or the ✕ leaves select mode

## Bulk actions

With posts selected, a bar appears at the bottom:

| Action | Notes |
|--------|-------|
| **Select all** / **Clear** | select or deselect every result currently loaded |
| **Favorite** | favorites every selected post that isn't already (needs sign-in) |
| **Unfavorite** | two clicks to confirm. On your own `fav:` page, the removed posts drop out of the grid immediately so it reads as a cleanup; anywhere else the heart just empties |
| **Add to set** | add the selection to one of your e621 [post sets](Saved-Searches-Collections-and-Sets#post-sets) (needs sign-in) |
| **Add to collection** | add the selection to a local [collection](Saved-Searches-Collections-and-Sets#collections) (no account needed) |
| **Download** | queue every selected post's original file; opens the [Downloads](Downloads) panel |

Bulk favorite/unfavorite show a progress count and skip individual failures rather than aborting the whole batch.
