# sansi

Single-file browser app that converts images to standard 16-color CP437 ANSI art (`.ans`). Nothing is uploaded. Open `index.html` and the converter runs in the page.

![sansi converting a logo to ANSI](preview.png)

## Use

1. Open `index.html` in a browser.
2. Drop, paste, or choose one or more images.
3. Press **Convert**.
4. Download the `.ans` file. With several images loaded, **Convert all and download .zip** writes one archive of `.ans` files, all using the current settings.

The on-page preview draws the block characters as they will appear. Overlay text uses a stand-in font. Open the `.ans` in PabloDraw, Moebius, or SyncTERM to see the IBM VGA glyphs.

## Output

Each column is one CP437 cell: a space, `▀`, `▄`, or `█`, in the 16 CGA colors. The two halves of the cell are chosen together, in OKLab, so the character is the closest one the terminal can actually draw. Without iCE, backgrounds stay in the dark eight colors. With **iCE colors** on, all 16 backgrounds are used and the SAUCE record sets the non-blink flag. A terminal without iCE will blink those backgrounds.

An 80-column line has no trailing carriage return, which is the usual ANSI-art wrap: an 80-column terminal advances by itself and does not insert a blank line. Narrower lines end with `CR LF`. The default height is 24 rows, which leaves the prompt line on an 80×25 screen. The file can also start with a clear screen (`ESC[2J ESC[H`) and carry a SAUCE record (font `IBM VGA`, width, height, and the iCE flag).

## Where it displays

Any program that shows CP437 ANSI at the file's width can use these files. That includes Synchronet, Mystic, and other BBS software that prints raw ANSI menus; SyncTERM and web terminals such as fTelnet; and editors such as PabloDraw and Moebius.

Two limits matter. The display has to be CP437 (IBM VGA), so a UTF-8 Linux terminal will not draw the blocks. An 80-column file also has to be shown at 80 columns, unless the viewer reads the SAUCE width and wraps from that. Leave **iCE colors** off and the file stays classic ANSI: bright backgrounds are not used, and terminals that treat blink as blink still show the intended picture.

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

On Synchronet, copy the `.ans` files into `text/menu/`, for example `logon.ans` or `main.ans`. Other BBS software stores ANSI menus in its own text or theme directory. The file itself does not change.

## License

[MIT](LICENSE)
