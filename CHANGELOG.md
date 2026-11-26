# Changelog

All notable changes to the CBZ Converter, newest first. The version number is also shown in the app header.

## 1.1.1 - 2026-11-26
- Shorter PDF names: the release hash is removed and, when file names contain chapter numbers, a joined PDF is named like "Chainsaw Man_24-46" instead of "Chainsaw Man_Capitolo 24_f1ed51-Capitolo 46_7da180". Names without numbers keep their text (minus the hash).

## 1.1.0 - 2026-11-26
- Joined PDFs are now split automatically into parts of a safe size (choose 100, 200, 400 or 800 MB; default 200 MB), so a folder with hundreds of chapters no longer crashes the app. Parts are named from the folder and the first and last file, e.g. "Series_Chapter 1-Chapter 10".
- New "Choose a folder" button (Chrome or Edge on a computer): finds every CBZ inside the folder and its subfolders, and saves each PDF back into the folder its files came from, with no download step. Existing files are never overwritten (a " (2)" is added instead).
- Archives are now opened only while they are converted, which also lowers memory use when many files are added.
- "One big PDF" is now called "Joined PDFs".

## 1.0.4 - 2026-11-26
- ZIP file is now unticked by default (PDF stays ticked).
- The list of added files is collapsed by default under "Archives · N files" with a Show files / Hide files toggle, so a long list no longer pushes the options and Convert button down.

## 1.0.3 - 2026-10-30
- Once the app is installed, the install button turns into "Uninstall app" and shows how to remove it (browsers do not let a web app remove itself, so it shows the steps).

## 1.0.2 - 2026-10-27
- Small note next to the version showing where the app is hosted (Cloudflare or GitHub Pages), so you can tell the copies apart.

## 1.0.1 - 2026-10-27
- The "Install app" button is now always visible (unless the app is already installed). If the browser cannot show its own install prompt, it shows short steps for your browser instead. Shared install.js file used by all my apps.

## 1.0.0 - 2026-10-27
- First standalone release, moved out of a Claude artifact into its own app on Cloudflare, with its own web address.
- Installable as an app on phone and computer, and updates itself when a new version is published.
- Works offline once installed. The two libraries it needs (JSZip and pdf-lib) are now bundled instead of loaded from the internet. Only the page fonts still come from Google Fonts and fall back to system fonts when offline.
- Files are saved with the browser's normal download, since the app now runs on its own page.
- Same features as before: CBZ or ZIP to ZIP, one big PDF, one PDF per file, or one PDF per folder, in natural reading order. Nothing is uploaded.
