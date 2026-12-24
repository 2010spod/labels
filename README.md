# Label printer

A single web page that prints labels over Bluetooth, straight from the browser, on three printers:

- **Niimbot B2 Pro:** 50 x 30 mm labels
- **Rongta RP425:** 4 x 6 in labels
- **Nelko P21:** 14 x 40 mm labels and other P21 rolls

- **iPhone or iPad:** open the page in the free Bluefy browser (Safari has no Bluetooth). In Safari, the page offers an "Open in Bluefy" button.
- **Computer:** open it in Chrome or Edge.

The page loads only its own files and contacts no other server. Label contents stay in the part of the link after `#`, which browsers do not send to the website.

## Label links

`index.html#t=Line one|Line two&b=1`

| Part | Meaning |
|---|---|
| `p=rp425` | Print on the RP425, 4 x 6 in. Leave it out for the B2 Pro. |
| `p=p21` | Print on the Nelko P21. The size defaults to 14 x 40 mm; set another roll with `s=14x50` (width x length in mm). |
| `o=w` | Wide layout, 6 x 4 in (RP425 only) |
| `t` | Text. Separate lines with a pipe or `%0A`. Start a line with `!`, `!!` or `!!!` for bigger text. A line of `---` draws a divider. Text sizes itself to fit. |
| `b=1` | Border |
| `a=l` | Align left (default is centered) |
| `q` | QR code contents |
| `k` | Code 128 barcode contents |
| `n` | Copies, 1 to 20 |
| `d` | Darkness, 1 to 5 (default 3) |

PDFs and pictures (a shipping label, for example) are chosen on the page itself. It crops the blank space and fits them to the label.

Percent-encode the values: space `%20`, line break `%0A`, `&` `%26`, `#` `%23`, `+` `%2B`, `%` `%25`, parentheses `%28` `%29`.

## Credits

- [niimbot-web-bluetooth](https://github.com/iscarelli/niimbot-web-bluetooth) 2.7.0 by iscarelli, MIT license
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 by Kazuhiko Arase, MIT license
- [PDF.js](https://github.com/mozilla/pdf.js) 4.10.38 by Mozilla, Apache 2.0 license (LICENSE-pdfjs.txt)
- P21 command set documented by [nelko-p21-print](https://github.com/merlinschumacher/nelko-p21-print); the code here is independent
