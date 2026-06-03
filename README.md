# DintenJawa Web

This repository is a static landing page for the Dinten Jawa macOS menu bar app.

## How It Works

- `index.html` contains the page markup, metadata, and interactive behavior.
- `style.css` contains shared styling.
- `icon.png` and `dintenjawa.png` are page assets.
- The page advertises a macOS app that displays Javanese calendar information in the menu bar.

## Run

Open `index.html` in a browser, or serve the folder with any static web server.

```sh
python3 -m http.server
```

## Test

No automated test command was found.

## Notes

- The page references a hosted DMG download URL.
- `.DS_Store` is a local macOS artifact and should not be committed.
