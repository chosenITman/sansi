# Image to ANSI

Single-file browser app that converts images to 16-color ANSI art (.ans) for BBS use (built for Synchronet).

Open `index.html` in a browser. Nothing is uploaded; everything runs locally.

## Features
- Side-by-side original and ANSI preview, explicit Convert button
- Half-block rendering (▀ ▄ █) in the 16 standard ANSI colors, real CP437 output
- Each column is scored as one legal cell (solid, ▀, or ▄) in OKLab. Non-iCE backgrounds stay 0–7
- Atkinson dither for photos (only the error that cell could not show), ordered dither, or none for flat logos; brightness, contrast, color boost
- Stepped shrink for photos, or nearest-neighbor when Hard edges is on
- Fit or fill framing with zoom and pan (yellow frame shows the crop)
- Text overlay (ASCII, position, alignment, color, backing)
- Optional iCE colors, clear screen (`ESC[2J ESC[H`), and SAUCE metadata
- 80-column wrap-safe output (no stray blank lines on auto-wrapping terminals) and 24-row BBS prompt-safe default
- Batch conversion to a .zip of .ans files

## Install in Synchronet
Copy the .ans files into `text/menu/` (e.g. `logon.ans`, `main.ans`).

## Verified
- 80-column lines omit `\r\n` so auto-wrapping terminals (SyncTERM, Synchronet) show no stray blank lines; narrower widths emit `\r\n` between rows
- `.zip` archive verified against Info-ZIP (`unzip -t`)
- Remaining manual check: visual pass in SyncTERM on a live caller connection
