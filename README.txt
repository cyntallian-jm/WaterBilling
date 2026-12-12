ARARO WATER BILLING — SETUP
===========================

This folder is a complete desktop app. It runs in Google Chrome or Microsoft Edge,
needs no Claude account, and keeps all records on your own computer.

Files in this folder (keep them together):
  index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png


STEP 1 — Put the app online once (free, about 5 minutes)
--------------------------------------------------------
An app must be opened from a web address (https) one time before Chrome/Edge will
install it. Your billing records are NOT uploaded — only these app files are.

Easiest: Netlify (free)
  1. Go to https://app.netlify.com/signup and create a free account.
  2. Go to https://app.netlify.com/drop
  3. Unzip this package, then drag the whole "Araro Water Billing" folder onto the page.
  4. Netlify gives you an address like https://something-12345.netlify.app
     (You can rename it under Site configuration > Change site name,
      e.g. https://araro-water-billing.netlify.app)

Alternative: GitHub Pages (free) — create a repository, upload these files,
then turn on Settings > Pages.


STEP 2 — Install it on each computer
------------------------------------
  1. Open your Netlify address in Chrome or Edge.
  2. Click the install icon at the right end of the address bar
     (a small monitor with a down arrow), or open the browser menu (⋮ or …) >
     "Install Araro Water Billing" (Chrome: Cast, save and share > Install page as app;
     Edge: Apps > Install this site as an app).
  3. It now has its own window, icon, and Start menu / Desktop shortcut,
     and works without internet.


STEP 3 — First use
------------------
  1. Click "Import Excel workbook" and pick your billing workbook (.xlsx).
     The first import needs internet once (to load the Excel reader); after that
     the app works fully offline.
  2. Settings > "Create data file": choose where to keep your records file,
     e.g. Documents\Araro Water Billing\araro-water-billing-data.json
     Every change then saves to that file automatically.
  3. Each time you reopen the app, if the header says "Reconnect ...", click it once
     to let the app keep saving to your data file. (Your records are also saved
     inside the app itself, so nothing is lost if you forget.)


BACKUPS
-------
  - Copy your data file to a flash drive or Google Drive regularly, or use
    Settings > "Download backup".
  - To restore: Settings > "Restore from backup" (or "Open existing data file").
  - To use the records on another computer: install the app there, then
    Settings > "Open existing data file" and pick the copied data file.
    (Records do not sync automatically between computers.)


PRINTING SOAs
-------------
  Open a unit's SOA > "Print or save as PDF". Choose Letter paper, Margins: None.


UPDATING THE APP LATER
----------------------
  Replace the files on Netlify (drag the new folder onto the site's Deploys page).
  Installed apps pick up the new version the next time they open while online.
  Your records are not affected.
