# Searching and browsing

## The search box

Type tags into the box at the top. Pressing `Space` or `Enter` turns the current word into a **chip**; click a chip's ✕ to remove it. Press `/` from anywhere in the app to jump focus to the search box.

As you type, a dropdown offers:

- **Tag completions** - matching tags with their post counts, colored by category (artist, character, species, copyright, and so on - the same colors the [tag chips](The-Post-Viewer#tags) use).
- **Recent searches** - shown when the box is empty. Your search history is stored locally.
- **Metatag values** - once you type a known operator like `rating:` or `order:`, the dropdown completes the value.

Everything is `AND` by default: `wolf forest` finds posts tagged both. Prefix a tag with `-` to exclude it: `wolf -forest`.

## Metatags

Metatags are search operators. The app autocompletes the ones below; e621's own [cheatsheet](https://e621.net/help/cheatsheet) is the complete reference.

| Metatag | Values / syntax |
|---------|-----------------|
| `rating:` | `safe`, `questionable`, `explicit` |
| `order:` / `sort:` | `score`, `score_asc`, `favcount`, `favcount_asc`, `id`, `id_desc`, `tagcount`, `comment_count`, `comment_bumped`, `mpixels`, `mpixels_asc`, `filesize`, `filesize_asc`, `landscape`, `portrait`, `duration`, `duration_asc`, `change`, `rank`, `random` |
| `type:` / `filetype:` | `jpg`, `png`, `gif`, `webm`, `mp4`, `swf` |
| `status:` | `pending`, `active`, `deleted`, `flagged`, `modqueue`, `unmoderated`, `any` |
| `locked:` | `rating`, `note`, `status` |
| `parent:` | a post id, or `none` |
| `user:` `fav:` `favoritedby:` `approver:` `commenter:` `noter:` `voter:` | a username (autocompleted); `fav:me` works when signed in |
| `pool:` | a pool id or name (autocompleted) |
| `set:` | a set's shortname |
| `date:` | `YYYY-MM-DD`, or `today` / `yesterday` / `week` / `month` |
| `score:` `favcount:` `width:` `height:` `mpixels:` `tagcount:` `comment_count:` | a range: `>100`, `<50`, `20..40` |
| `filesize:` | `>5mb`, `<500kb` |
| `duration:` | seconds: `>30`, `5..10` |
| `id:` | one id, a list `1,2,3`, or a range |

Metatags can be negated too - `-rating:explicit`, `-pool:1234`.

## The advanced search builder

The **sliders icon** next to the search box opens a form for the common filters: ratings, sort order, a minimum score and favorite count, a date range, and file type. It writes the metatags for you and, if you already have a query typed, reads it back into the form so you can adjust it. Apply runs it as a normal search.

## Content ratings

By default the app only shows **safe**-rated posts, and it appends the matching `rating:` filter to every search automatically. To see questionable or explicit posts, open **Settings -> Content ratings**, turn on **Adult mode**, and tick the ratings you want. See [Settings reference](Settings-Reference#content-ratings).

This is separate from the [blacklist](The-Blacklist), which hides individual posts by tag.

## Refresh vs Random vs Shuffle

- **Refresh** (top bar) re-fetches the current search from the first page. Use it to pick up new posts or recover from an error - it does not re-randomize an `order:random` search.
- **Menu -> Random posts** (and re-running a query that already contains `order:random`) re-rolls the random results - e621 randomizes per request.
- Re-submitting the exact query that is already showing, with nothing else open, refreshes it rather than opening a new screen.

## Open post IDs

**Menu -> Open post IDs** takes a pasted blob of post IDs or URLs in almost any format - comma-separated, newline-separated, full `https://e621.net/posts/12345` links - and opens all of them as a single grid.

## Jump-in shortcuts

Several parts of the app run a normal search for you:

- **Your favorites** (Account menu) -> `fav:<you>`
- A profile's **Posts** / **Favorites** -> `user:<name>` / `fav:<name>`
- A **saved search**, a **pool**, an **artist's** posts, and tag actions in the viewer.

## Browsing the results

Results load into a [masonry grid](The-Results-Grid-and-Bulk-Actions) and page in as you scroll. Click a thumbnail to open the [post viewer](The-Post-Viewer). Keep several searches open at once with [tabs](Saved-Searches-Collections-and-Sets#search-tabs).
