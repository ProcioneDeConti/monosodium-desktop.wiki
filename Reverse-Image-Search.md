# Reverse image search

**Drag an image file onto the app window** to look it up on [SauceNAO](https://saucenao.com). Supported file types: JPG, PNG, GIF, WebP, BMP.

A panel opens with SauceNAO's matches - source site, similarity score, and links.

## You need a SauceNAO API key

SauceNAO rejects anonymous API requests outright (it is not just a lower rate limit), so this feature does nothing until you add a key.

1. **Menu -> Settings -> Reverse Image Search**.
2. Click **Get an API key on saucenao.com** - a free account gives you one.
3. Paste the key and **Save**.

The key is stored the same way as your e621 login - in the encrypted local vault, never sent anywhere except SauceNAO. **Remove key** clears it. A [factory reset](Data-Privacy-and-Security#factory-reset) also removes it.

## How the file is handled

The app passes SauceNAO the local file path and the Rust backend reads and uploads the bytes itself - the image is not read in the webview, and nothing is uploaded until you drop a file.
