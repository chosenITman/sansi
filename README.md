# sansi

Single-file browser app that converts images to 16-color ANSI art (`.ans`) for [Synchronet](https://www.synchro.net/) and other BBSes. Nothing is uploaded. Open `index.html` and the converter runs in the page.

![sansi converting a logo to ANSI](preview.png)

## Use

1. Open `index.html` in a browser.
2. Drop, paste, or choose one or more images.
3. Press **Convert**.
4. Download the `.ans` file. With several images loaded, **Convert all and download .zip** writes one archive of `.ans` files, all using the current settings.

The on-page preview draws the block characters as they will appear. Overlay text uses a stand-in font. Open the `.ans` in PabloDraw, Moebius, or SyncTERM to see the IBM VGA glyphs.

## Output

Each column is one CP437 cell: a space, `▀`, `▄`, or `█`, in the 16 CGA colors. The two halves of the cell are chosen together, in OKLab, so the character is the closest one the terminal can actually draw. Without iCE, backgrounds stay in the dark eight colors. With **iCE colors** on, all 16 backgrounds are used and the SAUCE record sets the non-blink flag. A terminal without iCE will blink those backgrounds.

An 80-column line has no trailing carriage return, so SyncTERM and Synchronet do not insert a blank line. Narrower lines end with `CR LF`. The default height is 24 rows, which leaves the prompt line on an 80×25 screen. The file can also start with a clear screen (`ESC[2J ESC[H`) and carry a SAUCE record (font `IBM VGA`, width, height, and the iCE flag).

## Controls

| Control | Use |
| --- | --- |
| Atkinson (photos) | Spread only the error the chosen cell could not show. |
| Ordered | Bayer crosshatch, with no error spread. |
| None (flat logos) | No dither. |
| Hard edges | Nearest-neighbor resize. Use it for pixel art and hard-edged type. Leave it off for photos and for soft or glowing art. |
| Fit / Fill | Fit the whole image, or crop to the frame. The yellow rectangle is the crop. Zoom and pan move it. |
| Text overlay | Plain ASCII, with position, alignment, color, and an optional solid black backing. |
| Brightness, contrast, color boost | Applied before the palette match. |

## Synchronet

Copy the `.ans` files into `text/menu/`, for example `logon.ans` or `main.ans`.

## License

[MIT](LICENSE)
