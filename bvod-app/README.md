# BVOT web app prototype

A dependency-free responsive PWA-style interface inspired by the supplied BVOT reference. It includes local demo authentication, catalogue browsing, search, watchlist, downloads, subscription selection, and playback preferences. State is stored locally in the browser, so it works without a backend for product demos.

## Run

```sh
cd bvod-app
python3 -m http.server 4173
```

Open `http://localhost:4173`. To reset the demo, use **Sign out** on the profile page or clear site storage.
