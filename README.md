# Egg carton reader

**Live:** https://swissbagel.github.io/egg-carton-reader/

Point your phone's camera at the code stamped on an egg carton (like `P1970 174`). The 3-digit number is the Julian pack date, the day of the year the eggs were packed. The page shows the pack date, a best-quality date (+3 weeks) and a throw-away date (+5 weeks, from FDA/USDA guidance), plus the plant number and any printed sell-by date it can read.

On iPhone: open the link in Safari, then **Share › Add to Home Screen** to get an app icon.

## How it reads the code

- Text is read on the phone with [Tesseract.js](https://github.com/naptha/tesseract.js) 6.0.1 from jsDelivr. Photos never leave the phone. The first scan downloads the reader (a few MB); after that it's cached.
- Each read first finds the text and zooms in so a line of text is about 40 px tall. Only letter-sized ink shapes that sit in a row with others count as text, so arrows, logos, shadows and carton edges don't throw the zoom off. Shapes touching the edge of the crop, far taller than a text line, or far smaller than a letter (the grain of textured cartons) are blanked out before reading. It's then turned black and white with a local cutoff (each pixel is compared with its surroundings, so shadows don't become black blobs) and read at a couple of light blur sizes.
- Numbers inside printed dates (`SELL BY JAN 09`, `BEST BY JAN 12 2027`, `SELL BY 01/28`, `EXP 12/28/26`) are ignored, and so are `#` line numbers. A 3-digit number right next to the plant code, before it (`345 P3250`) or after it (`P1970 174`, also with one letter between: `P-1173 K 326`), or right before a packing time (`028 15:05`), scores 3 points; a stray 3-digit number scores 1. A day glued to the front of the plant code (`359P-1535`) counts too. Letters that look like digits are read as digits (`3AS` → 345, `Z45` → 245), but such repaired reads score less (2 points next to the plant code, 1 elsewhere) and never count as clean reads, and an impossible day above 366 is tried with an 8 read as a 5, the usual mix-up in bold ink-jet print (`389` → 359, 2 points).
  - **Live camera:** each frame is read in two passes, side by side on two text readers (loaded as soon as the page opens), rotating through light blur sizes and a 1.6× sideways stretch for squeezed print. Points from the last five frames that read something are added up (older than 3 s expires). A day must have at least 9 points from 3+ passes over 2+ frames, including 2+ clean reads, twice the points of any rival and more than three times the points of numbers one digit away (245 vs 345), and pass that test on **two checks in a row**. A day with no plant code or time beside it needs 6+ reads over 3+ frames instead.
  - **Confirmation:** the reader shows the number and plant code it read and asks whether they match the carton. The dates only appear after you tap **✓ Matches**; **✗ Scan again** starts over (and is noted in the diagnostics).
  - **Photo:** the whole photo is read first; if that's not conclusive, it's read again in overlapping strips. If it still can't decide, tap the printed line to read just that band.
- The plant code is voted digit by digit; a digit the reads disagree about is shown as `?` (`P10?5`) rather than guessed.
- You can always type the number instead.
- **Send to Claude** (appears after a scan) shares a diagnostic report: the camera crop and each black-and-white pass for the last few frames, the raw text each pass read, the scores and the result. On iPhone it opens the share sheet (pick Claude) and also copies the text. The page footer shows the version, so you can tell when an update is live.
- The last six cartons are remembered on the phone (localStorage).

There's also a Claude artifact version, in the private `web-tools` repo under `life/egg-carton-reader`, that uses Claude to read the photo.

## Test version (beta)

https://swissbagel.github.io/egg-carton-reader/beta/ is a test copy that reads with PaddleOCR instead of
Tesseract. It keeps the same text finding, voting and safety rules, confirmation tap, diagnostics and
update banner; the regular page stays on Tesseract until the beta proves better.

- `beta/models/det.onnx` finds the lines of text (PaddleOCR PP-OCRv4 detection, 4.7 MB) and
  `beta/models/rec.onnx` reads each line (PaddleOCR English PP-OCRv4 recognition, 7.7 MB). They run on the
  phone with ONNX Runtime Web (loaded from jsDelivr), so nothing is uploaded. PaddleOCR is Apache-2.0
  licensed; see `beta/models/LICENSE-PaddleOCR.txt`.
- This reader often leaves out spaces, so text is split before parsing: `31022122P1255` becomes
  `310 22:22 P1255`, `18359P-1535` becomes `18 359P-1535`, `P1970174EXP` becomes `P1970174 EXP`. A day found
  by such a guessed split counts like a repaired read, not a clean one.
- One read per camera frame; a day with no plant code beside it needs all 5 frames in the window to agree.
- **Printed date check (beta only for now):** when 2+ reads agree on the printed date (`SELL BY JAN 09`,
  `SELL BY: JAN/03/27`, `JAN 10 2027`), days that can't fit before it are dropped from the vote: at most 30
  days before a sell-by date, 45 before other dates (USDA). If no day fits, the date is ignored. A 3-digit
  number right beside `SELL BY` (`14 339 SELL BY`) counts like one beside the plant code, so cartons with no
  plant code can still be read.
- `beta/version.json` and `VERSION` in `beta/index.html` carry the beta's own version (`beta-…`).

## Publishing

GitHub Pages serves `main` from the repo root (`Settings › Pages`). A push to `main` updates the live page within a minute or two.
