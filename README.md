# Egg carton reader

**Live:** https://swissbagel.github.io/egg-carton-reader/

Point your phone's camera at the code stamped on an egg carton (like `P1970 174`). The 3-digit number is the Julian pack date, the day of the year the eggs were packed. The page shows the pack date, a best-quality date (+3 weeks) and a throw-away date (+5 weeks, from FDA/USDA guidance), plus the plant number and any printed sell-by date it can read.

On iPhone: open the link in Safari, then **Share › Add to Home Screen** to get an app icon.

## How it reads the code

- Text is read on the phone with [Tesseract.js](https://github.com/naptha/tesseract.js) 6.0.1 from jsDelivr. Photos never leave the phone. The first scan downloads the reader (a few MB); after that it's cached.
- Each read first finds the text and zooms in so a line of text is about 40 px tall. Only letter-sized ink shapes that sit in a row with others count as text, so arrows, logos, shadows and carton edges don't throw the zoom off. Shapes touching the edge of the crop, or far taller than a text line, are blanked out before reading. It's then turned black and white with a local cutoff (each pixel is compared with its surroundings, so shadows don't become black blobs) and read at a couple of light blur sizes.
- Numbers inside printed dates (`SELL BY JAN 09`, `BEST BY JAN 12 2027`, `SELL BY 01/28`, `EXP 12/28/26`) are ignored, and so are `#` line numbers. A 3-digit number right next to the plant code, before it (`345 P3250`) or after it (`P1970 174`), or right before a packing time (`028 15:05`), scores 3 points; a stray 3-digit number scores 1. A day glued to the front of the plant code (`359P-1535`) counts too. Letters that look like digits are read as digits (`3AS` → 345, `Z45` → 245), but such repaired reads score less (2 points next to the plant code, 1 elsewhere) and never count as clean reads, and an impossible day above 366 is tried with an 8 read as a 5, the usual mix-up in bold ink-jet print (`389` → 359, 2 points).
  - **Live camera:** each frame is read in two passes, rotating through light blur sizes and a 1.6× sideways stretch for squeezed (condensed) print. Points from the last five frames are added up. A day is only shown when it has at least 9 points from 3+ passes over 2+ frames, including 2+ clean reads (digits read as digits, next to the plant code or a time), and at least twice the points of any rival. Numbers one digit away (245 vs 345) count together as one rival. A day with no plant code or time beside it needs 6+ reads over 3+ frames and three times any rival. Then the camera turns off.
  - **Photo:** the whole photo is read first; if that's not conclusive, it's read again in overlapping strips. If it still can't decide, tap the printed line to read just that band.
- The plant code is voted digit by digit; a digit the reads disagree about is shown as `?` (`P10?5`) rather than guessed.
- You can always type the number instead.
- **Send to Claude** (appears after a scan) shares a diagnostic report: the camera crop and each black-and-white pass for the last few frames, the raw text each pass read, the scores and the result. On iPhone it opens the share sheet (pick Claude) and also copies the text. The page footer shows the version, so you can tell when an update is live.
- The last six cartons are remembered on the phone (localStorage).

There's also a Claude artifact version, in the private `web-tools` repo under `life/egg-carton-reader`, that uses Claude to read the photo.

## Publishing

GitHub Pages serves `main` from the repo root (`Settings › Pages`). A push to `main` updates the live page within a minute or two.
