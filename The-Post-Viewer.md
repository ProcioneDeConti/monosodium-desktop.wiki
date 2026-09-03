# The post viewer

Click any thumbnail to open the full-screen viewer. It shows the same filtered list as the grid, so `←` / `→` step through exactly the posts you can see.

## Navigation

| Key / action | Result |
|--------------|--------|
| `←` / `→` | previous / next post (loads more results at the end) |
| `Esc` | close |
| `Space` | pause / resume the [slideshow](Slideshow) |
| double-click | zoom an image in / out |
| mouse wheel | zoom at the cursor |
| drag | pan a zoomed image |

## Media

Images, GIFs, APNGs and video all render natively in the webview - no bundled video engine.

- **Images:** wheel or double-click to zoom, drag to pan. The **original / sample** toggle in the toolbar switches between the full-resolution file and the smaller sample.
- **Video:** custom controls for **loop**, **playback speed**, and **mute**. Defaults come from Settings -> Video (see [Settings reference](Settings-Reference#video)).
- **Notes:** translation and annotation notes appear as boxes over the image - click one to read it.

## Toolbar

- **Close**, **Open in new window** (pops the post out into its own resizable window), **Fullscreen** (`F11`)
- **Slideshow** start / stop
- **Original / sample** resolution toggle
- **Upvote** / **Downvote**, **Favorite** (all need [sign-in](Accounts-and-Sign-In))
- **Download** the original file (goes to the [Downloads](Downloads) queue)
- **Add to set** - one of your e621 post sets
- **Add to collection** - a local [collection](Saved-Searches-Collections-and-Sets#collections)
- **Report** the post (needs sign-in)

## Info panel

Click any value to copy it: score, dimensions, file size, MD5, upload date, sources, and more. The **uploader** row opens their [profile](Accounts-and-Sign-In#profiles). Any **parent / child** posts and **pools** the post belongs to are linked here.

## Sidebar tabs

### Tags

Tag chips grouped by category and colored to match. Click a chip for a menu:

- **Search** - run a new search for just that tag
- **Add to search** / **Exclude from search** - add `tag` or `-tag` to the current query
- **Related tags** - tags that frequently appear with this one
- **Artist page** (artist tags only) - opens the [artist panel](Artists-and-the-Wiki#artist-panels)
- **Wiki page** - opens the [tag wiki](Artists-and-the-Wiki#the-wiki-browser)
- **Add to blacklist**

### Comments

Read the thread, and (signed in) post a comment with `Ctrl+Enter`, edit or delete your own, or **reply** - which quotes the comment as DText, since e621 comments aren't threaded on the server.

### History

Every tag, rating and other edit the post has had, newest first, with the editor linked.
