# Plex Missing Posters

A single-file, zero-install web tool that scans your Plex libraries and finds every movie, show, season, and episode that has **no poster** — then lets you set one for each (or all of them) in a couple of clicks.

No server, no build step, no dependencies. It's one HTML file that talks directly to your Plex Media Server from your browser. Your token and server URL never leave your device.

---

## Features

- **Sign in with Plex** — uses Plex's official PIN login (handles 2FA; your password never touches this app) and auto-discovers your servers.
- **Accurate detection** — flags an item as missing a poster only if its poster actually fails to render, the same way the Plex UI decides to show a placeholder (see [How detection works](#how-detection-works)).
- **Movies, shows, seasons & episodes** — optionally descends into TV seasons and episodes.
- **Browsable results** — a poster-style grid grouped and filterable by library, type, and title, with a link to open each item in Plex.
- **One-click fix** — set the best available artwork (prefers TMDB, then TVDB/IMDb) for a single item or for everything at once.
- **CSV export** — download the full list of items missing posters.
- **Private by design** — credentials are kept in your browser's local storage; requests go only to your Plex server and Plex's login service.

---

## Quick start

### Option A — just open the file
1. Download `index.html`.
2. Open it in your browser.
3. Click **Sign in with Plex** (or paste a server URL + token manually), pick **your** server, and hit **Scan for missing posters**.

> **Note:** Opening straight from `file://` can occasionally break the Plex sign-in step, because Plex may reject requests from a "null" origin. If sign-in fails, use Option B.

### Option B — serve it locally (most reliable)
```bash
# from the folder containing index.html
python3 -m http.server 8000
```
Then open <http://localhost:8000> in your browser.

### Option C — GitHub Pages
Because it's a static file, you can host it on GitHub Pages (Settings → Pages → deploy from your default branch). Open the resulting URL and use it from anywhere.

---

## Usage

1. **Connect.** Click **🔑 Sign in with Plex**, approve in the Plex tab, and choose your server from the dropdown. (The list may include servers *shared with you* — pick one you own if you plan to use the fix feature, since setting posters requires write access.)
   - Prefer a **local** connection when you're on the same network as the server; it's faster and more reliable than relay.
2. **Scan.** Click **Scan for missing posters**. Tick **Also check TV seasons & episodes** for a deeper (slower) scan.
3. **Review.** Browse the grid, filter by library/type, or **Export CSV**.
4. **Fix.** Click **Fix poster** on any card, or **✨ Fix all posters** to do them in bulk. Fixed items show **✓ Poster set** and display their new artwork.

---

## How detection works

This turned out to be the interesting part. Plex assigns almost every item a `thumb` reference and a set of candidate posters, **even when no poster actually displays** — so the obvious checks don't work:

- Checking for a missing `thumb` attribute → nearly everything has one (false negatives).
- Checking the posters endpoint for a `selected="1"` entry → items with working posters can still report none selected (false positives).
- Fetching the raw thumbnail and checking the bytes → blocked by CORS, returns an empty body for *every* item.

The reliable signal is the one your eyes use: **does the poster image actually render?** The tool loads each item's poster through Plex's photo transcoder inside an `<img>` element (which works cross-origin without CORS, exactly like the Plex web UI). If the image loads with real dimensions, the poster exists; if it errors or loads empty, the item is flagged. Items that time out are reported as "couldn't be checked" rather than flagged, to avoid false positives.

For performance, the scan lists items in bulk first (a handful of requests), then probes posters concurrently with a live progress counter.

---

## Privacy & security

- Your **server URL** and **token** are stored only in your browser's `localStorage` (and only if you leave "Remember" checked).
- Network requests go **only** to your Plex Media Server and, during login, to Plex's official auth service (`plex.tv`).
- Nothing is sent to any third party, and there is no backend.
- The **Fix** feature performs writes (`PUT`) against your server and therefore requires a token with write access to a server you own.

---

## Limitations

- **Fixing requires ownership.** You can scan servers shared with you, but setting posters only works on your own server.
- **Large libraries take time.** Detection is one lightweight image request per item; a 40k-item library (with episodes) takes a few minutes.
- **CORS on `file://`.** Sign-in may need Option B/C above if you hit a null-origin error.
- **Best-guess artwork.** "Fix" chooses the top available candidate (TMDB-first). Review results in Plex and change any you don't like.

---

## Tech notes

- Pure HTML/CSS/JS in a single file. No frameworks, no build.
- Talks to the Plex HTTP API (XML) and photo transcoder directly.
- Uses the Plex [PIN-based OAuth flow](https://forums.plex.tv/) for sign-in with a stable client identifier stored locally.

---

## License

[MIT](LICENSE) © 2026 Aaron
