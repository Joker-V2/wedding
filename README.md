# Nipin & Ludiya

A one-page wedding invitation website. A tap opens the church doors on the cover, then guests scroll down one road from sunrise to night while a decorated car drives along it. On the way the couple step out of the church, fireworks light up the reception, and guests can light candles on a lake.

Live site: https://joker-v2.github.io/wedding/

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page: cover, text, styles, countdown and the moving car |
| `art/door-*.svg`, `wall.svg`, `window.svg` | The church doors, stone wall and side windows on the cover page |
| `art/dove-wing.svg`, `dove-body.svg` | The doves that fly out of the doors and around the church |
| `art/belfry.svg`, `bell.svg`, `ding.svg`, `church-door.svg`, `couple.svg` | The church scene: the ringing bell, the open door and the couple |
| `art/fire-*.svg`, `spark-*.svg` | The fireworks over the reception |
| `sound/canon.mp3` | Church bells, then Pachelbel's Canon in D. The tune is in the public domain, and the recording was made for this site |
| `art/road-*.svg` | The road, one drawing for phones and one for wider screens |
| `art/arch-top.svg`, `gold-border.svg`, `steps.svg` | The church-window frame around the invitation |
| `art/garland*.svg`, `vine-*.svg`, `bells.svg`, `dove.svg` | The flowers, bells and doves around the names |
| `art/candle.svg`, `flame.svg`, `boat.svg`, `lilies.svg` | The candles, the couple's boat and the water lilies on the lake |
| `photos/opening*.jpg`, `closing*.jpg` | The full-screen photos at the top and the end, one of each for phones and one for wider screens |
| `photos/` | The photos on the string of lights, cropped to fit the prints |
| `photos/full/` | The whole photos, shown when a guest taps one |
| `preview.jpg` | The picture shown when the link is shared |
| `favicon.svg` | The browser tab icon |

## Making changes

There is nothing to build. Edit `index.html`, commit to `main`, and GitHub Pages updates the site in a minute or two.

- **Text:** search for the words in `index.html` and change them there.
- **Cover page:** it sits between the two `Cover page` comments near the top of `index.html`. Delete everything between them to go straight to the website.
- **Music:** it sits between the two `Music` comments. To use another tune, put the MP3 in `sound/` under a new name and use that name in the `<audio>` line. When it repeats, it starts again at 4.1 seconds to skip the bells, so change `4.1` to `0` for a tune without them. To go without music, delete everything between the comments.
- **Countdown:** the `start` line in the script holds the wedding time in UTC. 9:30 am in India is 4:00 am UTC.
- **Locations:** each "Open location" button is a normal Google Maps link.
- **Photos:** to swap one, replace the file in `photos/` and the file with the same name in `photos/full/`. The prints are 720 × 900. Then update its `alt` description in `index.html`. To add another print, copy one of the `<li>` lines and change the file names. The order of those lines is the order on the string.
- **Drawings:** if you change a file in `art/`, give it a new name and use that name in `index.html`, so guests don't see an old saved copy.
- **Closing words:** the text over the last photo changes by itself on the wedding day and after it. Look for `bye` in the script at the end of `index.html`.

To see it on your own computer, run `python3 -m http.server` in this folder and open http://localhost:8000.
