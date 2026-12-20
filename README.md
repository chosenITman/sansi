# Image to ANSI

Single-file browser app that converts images to 16-color ANSI art (.ans) for BBS use (built for Synchronet).

Open `index.html` in a browser. Nothing is uploaded; everything runs locally.

## Features
- Side-by-side original and ANSI preview, explicit Convert button
- Half-block rendering (▀ ▄ █) in the 16 standard ANSI colors, real CP437 output
- Floyd-Steinberg, ordered or no dithering; brightness, contrast, color boost
- Fit or fill framing with zoom and pan (yellow frame shows the crop)
- Text overlay (ASCII, position, alignment, color, backing)
- Optional iCE colors and SAUCE metadata
- Batch conversion to a .zip of .ans files

## Install in Synchronet
Copy the .ans files into `text/menu/` (e.g. `logon.ans`, `main.ans`).

## Review notes (to do)
- Test output in SyncTERM and other callers' terminals
- Check 80-column lines for a stray blank line after wrap
- Verify the .zip opens in common unzip tools
