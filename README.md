# Max 9,999 Physics Game

| Name | Enrollment |
|---|---|
| Ibtesam Haider Cheema | 02-136232-020 |

BS Artificial Intelligence, Bahria University Karachi Campus · **[Project report (PDF)](<Max 9,999 Physics Game - Ibtesam Haider Cheema - 02-136232-020.pdf>)**

A physics toy and game for the browser. Two steel pistons slam together inside a
glowing ring, and every ball they catch splits into three, from 1 ball up to
9,999, until the ring overloads and bursts.

**Play it online:** https://ibtesam-haider-game.vercel.app

![Max 9,999 icon](icon-192.png)

## How to play

| Mode | What happens |
|---|---|
| Auto | The pistons run by themselves. Sit back and watch. |
| Tap mode | You slam the pistons. Fill the ring in as few slams as possible. |

In Tap mode, chain combos, catch gold balls, and dodge bombs and ice. At the end
you get a score card to share. The Memes button lets you add your own clips,
pictures or GIFs; they stay in your browser.

## Run it

Open `index.html` in a browser. To test installing it as an app, serve the folder
instead, for example with `python -m http.server`, and open http://localhost:8000.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game: page, styles, drawing, physics and sound, with no libraries |
| `manifest.webmanifest`, `icon-*.png` | Lets phones and computers install it as an app |
| `sw.js` | Service worker, so the installed app opens offline |

## Credit

The Auto mode is modelled on a piston-ball animation reel by visualanimationss on
Instagram. The code, sound and game modes were written for this project.

## Author

[Ibtesam Haider Cheema](https://github.com/ibtesam-haider-06)
