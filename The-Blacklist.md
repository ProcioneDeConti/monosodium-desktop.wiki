# The blacklist

The blacklist hides individual posts by tag. It runs **entirely on your device** - the app filters posts locally after fetching them, so nothing about your blacklist is sent to e621 unless you explicitly push it to your account. The matching logic is a port of the Android app's.

Edit it in **Menu -> Settings -> Blacklist**.

## Syntax

**One rule per line.**

- **Spaces within a line mean AND** - the line matches a post only if the post has *every* tag on it. `dog young` hides posts tagged both `dog` and `young`.
- **Separate lines mean OR** - a post is hidden if *any* line matches.
- **`-tag` in a line negates** - `dog -young` hides `dog` posts that are *not* also `young`.
- **`rating:safe` / `rating:questionable` / `rating:explicit`** work as pseudo-tags inside a line.

Example:

```
gore
scat
young -rating:safe
fart_fetish inflation
```

That hides anything tagged `gore`; anything tagged `scat`; `young` posts that are not safe-rated; and posts tagged both `fart_fetish` and `inflation`.

## Import, push and sort

The Blacklist section has three helpers:

- **Import from account** - pull the blacklist saved on your e621 account into the editor (replaces what is there).
- **Push to account** - save the editor's contents back to your e621 account's blacklist.
- **Sort A-Z** - tidy the list alphabetically.

Import/push need you to be [signed in](Accounts-and-Sign-In).

## The blacklist tester

At the bottom of the Blacklist section, paste a **post ID or URL**. The tester fetches that post and shows, line by line, whether your *current (unsaved)* blacklist would hide it and which rule did it. Useful for working out why something is or isn't showing.

## Showing hidden posts

**View options (eye icon) -> Show blacklisted posts** reveals hidden posts again without changing the blacklist itself. While it is on, a post that would normally be hidden appears with a **yellow caution stripe** along its edge so you can still tell it apart. This toggle only appears when you actually have a blacklist.

## Adding a tag quickly

In the [post viewer](The-Post-Viewer#tags), click any tag chip and choose **Add to blacklist**. The tag is appended to your blacklist as a new line.
