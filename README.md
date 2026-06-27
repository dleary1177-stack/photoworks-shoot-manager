# Photoworks Shoot Manager — Desktop Build

This package wraps the current single-file HTML prototype as an Electron desktop app.

## What is included

- `Photoworks_Shoot_Manager.html` — your current app, adjusted to load QRCodeJS locally.
- `qrcode.min.js` — local QRCodeJS dependency so the app can run without the CDN.
- `main.js` — Electron desktop wrapper.
- `package.json` — build/run scripts.

## Run locally

```bash
npm install
npm start
```

## Build packages

Linux:

```bash
npm run dist:linux
```

Windows portable package:

```bash
npm run dist:win
```

macOS DMG:

```bash
npm run dist:mac
```

macOS DMG builds should be produced on a Mac. Wider macOS distribution will eventually need Apple code signing and notarization.

## Current prototype limitations

This is a desktop wrapper for the current HTML prototype. It does not yet include the planned live tethered folder watcher, SQLite session database, real-time file move/rename processor, or Lightroom/Capture One folder reconciliation.
