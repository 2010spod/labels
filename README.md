# Label printer

A single web page that prints 50 x 30 mm labels on a Niimbot B2 Pro over Bluetooth, straight from the browser.

- **iPhone or iPad:** open the page in the free Bluefy browser (Safari has no Bluetooth). In Safari, the page offers an "Open in Bluefy" button.
- **Computer:** open it in Chrome or Edge.

The page contacts no server. Label contents stay in the part of the link after `#`, which browsers do not send to the website.

## Label links

`index.html#t=Line one|Line two&b=1`

| Part | Meaning |
|---|---|
| `t` | Text. Separate lines with a pipe or `%0A`. Start a line with `!`, `!!` or `!!!` for bigger text. A line of `---` draws a divider. Text sizes itself to fit. |
| `b=1` | Border |
| `a=l` | Align left (default is centered) |
| `q` | QR code contents |
| `k` | Code 128 barcode contents |
| `n` | Copies, 1 to 20 |
| `d` | Darkness, 1 to 5 (default 3) |

Percent-encode the values: space `%20`, line break `%0A`, `&` `%26`, `#` `%23`, `+` `%2B`, `%` `%25`, parentheses `%28` `%29`.

## Credits

- [niimbot-web-bluetooth](https://github.com/iscarelli/niimbot-web-bluetooth) 2.7.0 by iscarelli, MIT license
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 by Kazuhiko Arase, MIT license
