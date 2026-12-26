# DigiBook

A personal digital library and PDF reader that runs in the browser and can be installed on a phone.

## Features

- Personalised library: "[Your name]'s Digi Library"
- Add your own PDF books or pasted text
- Real PDF pages with zoom
- Tap a line to highlight it or mark where you are reading
- Three views: Full View, Important Points, Important Paragraphs (you choose what is important)
- Highlights, Bookmarks and Continue Reading
- Light and dark mode

## Tech stack

- HTML, CSS and JavaScript (no build step)
- [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174, loaded from cdnjs
- IndexedDB for books, localStorage for names, highlights and bookmarks
- Web app manifest and service worker for installing and offline use

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `manifest.json` | App name, colours and icons |
| `sw.js` | Offline caching |
| `icon-192.png`, `icon-512.png` | App icons |

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

No build command is needed. Upload the files to the root of any static host, such as Netlify or GitHub Pages.

## Install on a phone

- **Android (Chrome):** menu, then **Add to Home screen** or **Install app**
- **iPhone (Safari):** Share, then **Add to Home Screen**

## Privacy and limitations

- Books and notes stay in the browser on your device. There is no syncing or backup, and clearing browser data removes them.
- The name screen is not a secure login.
- Lines in scanned (image-only) PDFs cannot be highlighted.
- Only add books you have the right to use.

## Author

Sarbar
