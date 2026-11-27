# 📍 Saved Places Map

Your saved Instagram and Facebook reels (and Google Maps saved places) on one map, tagged by dish and meal time, searchable by place ("pad thai near Koh Samui").

**Open the app:** https://lostincable.github.io/saved-places-map/

## How it works

- **The site** is a single page, `index.html`, hosted on GitHub Pages. It holds no personal data.
- **Your places** are stored in `places.json` in the **private** repo `lostincable/saved-places-data`. Every change is a commit, so the full history is kept and any version can be restored.
- **Password lock:** each device keeps your GitHub token and Google API key encrypted with a password you choose (AES-GCM, key from PBKDF2-SHA256 with 250,000 iterations). The offline copy of your places on the device is encrypted the same way. Without the password the page shows only a lock screen.
- **Sync:** changes save to GitHub a few seconds after you stop editing. If two devices edit at once, the edits are merged: deletions win, and your own pins and categories win over automatic ones.

## Setting up a device

1. Make a GitHub fine-grained token: https://github.com/settings/personal-access-tokens/new
   - Repository access → **Only select repositories** → `saved-places-data`
   - Permissions → Repository permissions → **Contents: Read and write**
2. Open the app, paste the token, choose a password. Done.

Forgot the password? Use **Reset this device** on the lock screen and set it up again with your token. Nothing in GitHub is touched.

## Optional: Google

Add a Google Maps Platform key under **⚙ Filters → 🔑 Google** for better place finding (Places API (New)) and the Google Maps background (Maps JavaScript API). Restrict the key to the website `https://lostincable.github.io/*` and to those two APIs, and set daily quotas to stay inside the free allowance.

## Getting your saves in

- **Instagram:** the "📍 Collect IG saves" bookmark (instructions in the app), or the official *Download your information* export.
- **Facebook:** the "📍 Collect FB saves" bookmark on facebook.com/saved, one list at a time, or the official export.
- **Google Maps:** Google Takeout → *Saved* (one `.csv` per list) and `Saved Places.json`.
