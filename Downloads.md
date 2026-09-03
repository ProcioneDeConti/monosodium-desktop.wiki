# Downloads

Every download in the app - a single post from the viewer, a hover-button download on a thumbnail, a [bulk selection](The-Results-Grid-and-Bulk-Actions#bulk-actions), or a post added to a [collection](Saved-Searches-Collections-and-Sets#collections) with an auto-download folder - goes through one **Downloads queue**.

Open it from **Menu -> Downloads**. The Menu shows a dot and an "N active" count while downloads are running.

## What gets downloaded

The post's **original file** (full resolution, original format), fetched straight from the e621 CDN. The API key is never sent to the CDN.

## The queue

Each job shows its progress and final state. From a finished or failed job you can:

- **Retry** a failed download
- **Show in folder** - open the file's location in Explorer

## Where files go

By default:

- images into your **Pictures** folder, videos into your **Videos** folder, both under a `Monosodium Desktop` subfolder
- or a single folder of your choice, set in **Settings -> Downloads**

A collection with its own **auto-download folder** overrides this for posts added to that collection.

Downloaded files are yours - they are never deleted by an app update, a [factory reset](Data-Privacy-and-Security#factory-reset), or an uninstall.
