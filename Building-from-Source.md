# Building from source

## Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (stable, with the MSVC toolchain)
- [Node.js](https://nodejs.org/) (a current LTS)
- The **WebView2 runtime** (present on Windows 11; on Windows 10 install it via Edge or Microsoft's installer)
- Windows 10 1809+ / Windows 11, 64-bit

The first `cargo` build pulls a few hundred crates and takes a minute or two. Builds after that are incremental and quick.

## Clone and run

```
git clone https://github.com/ProcioneDeConti/monosodium-desktop.git
cd monosodium-desktop
npm install
npm run tauri dev
```

`npm run tauri dev` starts Vite and `cargo run` and opens a live window titled "Monosodium Desktop - e621" (the title swaps to "- e6AI" when you toggle sites).

Note: the window's **X** button hides it to the tray. To stop a dev instance, use the tray icon's **Quit**, `Ctrl+C` in the terminal, or kill the `cargo run` / `monosodium-desktop.exe` process.

## Build commands

| Command | Output |
|---------|--------|
| `npm run tauri build` | the **offline** installer (NSIS `.exe` + WiX `.msi`) in `src-tauri/target/release/bundle/` |
| `npm run dist` | the above plus the portable exe in `dist-portable/` |
| `npm run release` | every release artifact - offline + online installers (each as `.exe` and `.msi`) and the portable exe - into `dist-release/` |

`npm run release` builds once, then re-bundles the "online" variant with `tauri bundle --config src-tauri/tauri.conf.online.json` (a one-key override that swaps the embedded WebView2 runtime for the small downloader). Pass `-- --skip-build` to reuse an existing `target/release`.

## Checks

There is no automated test suite. Verification is static:

```
npx tsc --noEmit             # frontend type-check
cd src-tauri && cargo check   # Rust compile-check
```

## Layout

The architecture is documented in `CLAUDE.md` at the repo root; the milestone and feature history is in `PROGRESS.md`. In short: a Tauri 2 Rust backend (`src-tauri/src/`) owns all e621 API calls, rate limiting, credentials, downloads and the WebView2 cache; the React 19 / TypeScript frontend (`src/`) never touches the network except for media `<img>` / `<video>` URLs.
