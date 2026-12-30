# Nipin & Ludiya

A one-page wedding invitation website. Guests scroll down one road from sunrise to night while a decorated car drives along it.

Live site: https://joker-v2.github.io/wedding/

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page: text, styles, countdown and the moving car |
| `art/road-*.svg` | The road, one drawing for phones and one for wider screens |
| `art/arch.svg`, `gold-border.svg`, `steps.svg` | The church-window frame around the invitation |
| `art/arch-flowers.svg`, `flowers-wide.svg`, `vine-*.svg`, `bells.svg`, `dove.svg` | The flowers, bells and doves around the names |
| `art/candle.svg`, `flame.svg`, `boat.svg`, `lilies.svg` | The candles, the couple's boat and the water lilies on the lake |
| `photos/closing*.jpg` | The full-screen photo at the end, one for phones and one for wider screens |
| `photos/` | The photos on the string of lights, cropped to fit the prints |
| `photos/full/` | The whole photos, shown when a guest taps one |
| `preview.jpg` | The picture shown when the link is shared |
| `favicon.svg` | The browser tab icon |

## Making changes

There is nothing to build. Edit `index.html`, commit to `main`, and GitHub Pages updates the site in a minute or two.

- **Text:** search for the words in `index.html` and change them there.
- **Countdown:** the `start` line in the script holds the wedding time in UTC. 9:30 am in India is 4:00 am UTC.
- **Locations:** each "Open location" button is a normal Google Maps link.
- **Photos:** to swap one, replace the file in `photos/` and the file with the same name in `photos/full/`. The prints are 720 × 900. Then update its `alt` description in `index.html`. To add another print, copy one of the `<li>` lines and change the file names. The order of those lines is the order on the string.
- **Drawings:** if you change a file in `art/`, give it a new name and use that name in `index.html`, so guests don't see an old saved copy.
- **Closing words:** the text over the last photo changes by itself on the wedding day and after it. Look for `bye` in the script at the end of `index.html`. The verse is in the `blockquote` beside that photo.

To see it on your own computer, run `python3 -m http.server` in this folder and open http://localhost:8000.
