# Nipin & Ludiya

A one-page wedding invitation website. Guests scroll down one road from sunrise to night while a decorated car drives along it.

Live site: https://joker-v2.github.io/wedding/

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page: text, styles, countdown and the moving car |
| `road-phone.svg` | The drawing for phones |
| `road-wide.svg` | The same drawing with wider scenery, for tablets and computers |
| `garland.svg` | The flower garland on the invitation board |
| `photos/` | The photos on the page: `main.jpg` on the hoarding, `1.jpg` to `4.jpg` on the string of lights |
| `photos/full/` | The whole photos, shown when a guest taps one |
| `preview.jpg` | The picture shown when the link is shared |
| `favicon.svg` | The browser tab icon |

## Making changes

There is nothing to build. Edit `index.html`, commit to `main`, and GitHub Pages updates the site in a minute or two.

- **Text:** search for the words in `index.html` and change them there.
- **Countdown:** the `start` line in the script holds the wedding time in UTC. 9:30 am in India is 4:00 am UTC.
- **Locations:** each "Open location" button is a normal Google Maps link.
- **Photos:** to swap one, replace the file in `photos/` and the file with the same name in `photos/full/`. The hoarding photo is 1200 × 800 and the prints are 720 × 900. Then update its `alt` description in `index.html`. To add another print, copy one of the `<li>` lines and change the file names.
- **Drawings:** if you change a `road-*.svg` file, raise the `?v=` number next to its name in `index.html` so guests don't see an old saved copy.

To see it on your own computer, run `python3 -m http.server` in this folder and open http://localhost:8000.
