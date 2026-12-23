# Egg carton reader

**Live:** https://swissbagel.github.io/egg-carton-reader/

Point your phone's camera at the code stamped on an egg carton (like `P1970 174`). The 3-digit number is the Julian pack date, the day of the year the eggs were packed. The page shows the pack date, a best-quality date (+3 weeks) and a throw-away date (+5 weeks, from FDA/USDA guidance), plus the plant number and any printed sell-by date it can read.

On iPhone: open the link in Safari, then **Share › Add to Home Screen** to get an app icon.

## How it reads the code

- Text is read on the phone with [Tesseract.js](https://github.com/naptha/tesseract.js) 6.0.1 from jsDelivr. Photos never leave the phone. The first scan downloads the reader (a few MB); after that it's cached.
- Carton codes are ink-jet dots, which plain OCR can't read. Each frame is blurred at four sizes to merge the dots into strokes, turned black and white (Otsu threshold), and read. The passes vote:
  - **Live camera:** a pack day is accepted when two passes agree, or the same day shows up in two frames in a row. The camera then turns off.
  - **Photo:** one clear reading with no competing number is enough. If nothing is found, tap the printed line in the photo to read just that band.
- You can always type the number instead.
- The last six cartons are remembered on the phone (localStorage).

There's also a Claude artifact version, in the private `web-tools` repo under `life/egg-carton-reader`, that uses Claude to read the photo.

## Publishing

GitHub Pages serves `main` from the repo root (`Settings › Pages`). A push to `main` updates the live page within a minute or two.
