# EDO Tracker — Setup Guide

## What you have
Three files that make up your Progressive Web App (PWA):
- `index.html` — the full app
- `manifest.json` — tells browsers/phones it's an installable app
- `sw.js` — enables offline use

---

## Option A: Host for free on GitHub Pages (recommended — works on Mac + iPhone)

1. Go to https://github.com and create a free account if you don't have one
2. Create a new repository — name it `edo-tracker`, set it to **Public**
3. Upload all three files (index.html, manifest.json, sw.js)
4. Go to Settings → Pages → Source: "Deploy from branch" → branch: main → folder: / (root)
5. Your app will be live at: `https://YOUR-USERNAME.github.io/edo-tracker`

**Add to Mac desktop (Chrome):**
- Open your GitHub Pages URL in Chrome
- Click the install icon (⊕) in the address bar, or go to Chrome menu → "Install EDO Tracker..."
- It opens as a standalone window and appears in your dock/Applications

**Add to iPhone home screen (Safari):**
- Open your GitHub Pages URL in Safari on iPhone
- Tap the Share button (box with arrow)
- Scroll down and tap "Add to Home Screen"
- Tap "Add" — the app icon appears on your home screen
- Opens full-screen, no browser chrome

---

## Option B: Run locally on your Mac (no internet needed)

If you have Python installed (it comes pre-installed on Macs):

1. Open Terminal
2. Navigate to the folder: `cd ~/Downloads/edo-tracker`
3. Run: `python3 -m http.server 8080`
4. Open Chrome and go to: `http://localhost:8080`

Note: localhost PWA install works in Chrome but not Safari.

---

## Syncing between Mac and iPhone

The app includes a built-in sync system (the Sync tab):

1. Log your data on one device
2. Go to Sync → "Generate sync code"
3. Copy the code
4. On your other device, go to Sync → paste the code → "Import and merge"

Data is merged intelligently — no entries are ever lost.

**For automatic sync**, host on GitHub Pages (Option A) and use the sync tab
to transfer data between devices when needed. A future version can use
a small cloud database (e.g. Cloudflare KV or Supabase) for real-time sync —
just ask Claude to add that when you're ready.

---

## App icon

For the best experience, add custom icons:
- Create a 512×512 PNG image and name it `icon-512.png`
- Create a 192×192 PNG version and name it `icon-192.png`
- Upload them alongside your other files

You can use any image editor, or ask Claude to generate an icon concept.

---

## Exporting your data

In the Sync tab → "Export as CSV" — downloads all your data as a spreadsheet
you can open in Excel or Numbers.
