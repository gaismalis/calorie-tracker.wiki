# The Cat 🐈

Just for fun. Now and then an orange cartoon cat walks onto the screen, waves, sits down somewhere (on top of whatever is there) and stays until you tap it away.

## How it behaves

- **When:** when you open the app, the cat walks in within 1–5 seconds. It comes **at most once every 30 minutes**: shooing it away sets the next visit 30 minutes later (stored in the browser's `localStorage`). Logging in doesn't matter, only opening a page. If a visit falls due while you're on a page, it comes then.
- **Arrives:** it walks in from the nearer side of the screen to a random spot, waves, then sits and blinks now and then.
- **Taps needed:** a random number from 1 to 5, picked when the cat arrives. Every tap except the last one gets a grumpy or smug face, a wiggle and a speech bubble ("meow", "mrrp?", "no.", "hiss", "5 more minutes", …).
- **Last tap:** a happy face, then it walks off the nearer side, three times as fast.
- **Ignored:** after 6–14 seconds of sitting without a tap, it gets bored. It pulls a face (grin, grumpy or smug) and calls out ("MEOW", "hello?", "pet me", "feed me", "I see you", …). Usually it then walks to another random spot and sits down again; sometimes it just stays. This repeats until you tap it away. Tapping it while it walks stops it on the spot.
- **Zombie:** about 1 visit in 20 is a blue zombie cat. It shambles in and says "braaains".
- **It doesn't give up:** if you leave the page without shooing it, it comes back on the next page.
- **Where:** only on pages for signed-in users, never on login or registration pages.
- **Reduced motion:** if the phone or computer is set to reduce motion, the cat never comes.
- **Hidden tab:** the cat waits while the tab is in the background.
- **Dialogs:** the cat sits above the page but below open dialogs (e.g. "+ Add meal"), so it never blocks a form you're filling in.
- **Download size:** the picture (about 330 KB) is only downloaded when a cat actually comes.

## Summon it now

To see it without waiting, run this in the browser console, then reload the page:

```js
localStorage.setItem('cat.nextVisit', '1')
```

## The pictures

The frames come from [Orange Fat Cat](https://opengameart.org/content/orange-fat-cat) by megupets.com (sprites by shuaa). The licence is **CC0** (public domain), so no credit is required, but it's given in `public/cat/README.txt`.

`bin/build-cat-sprite.php` builds them into one sprite sheet, `public/cat/cat-sprite.png`. That's one row of 36 cells, 111×128 px each, shown at 83×96 px so it stays sharp on phones:

| Cells | Pose |
|---|---|
| 0–18 | walk (looped while moving, flipped when walking left) |
| 19–20 | idle / blink |
| 21–30 | wave (the pack calls these frames "Jump") |
| 31 | grin (when bored) |
| 32 | grumpy |
| 33 | tsk / smug |
| 34 | happy |
| 35 | zombie |

To rebuild the sprite sheet (e.g. a different size): download the pack's zip from the page above and unzip it in `.claude-work/`, then run:

```
php bin/build-cat-sprite.php ".claude-work/dl-fatcat/Orange Fat Cat" public/cat/cat-sprite.png
```

The script prints the cell size and the frame layout. If they change, update the constants at the top of `cat_controller.js`. The test checks that the sheet and the constants match.

## Code

- `assets/controllers/cat_controller.js`: the Stimulus controller. It handles timing, the walk (Web Animations API for movement, frame stepping for the legs), poses, taps, boredom and speech bubbles. `ARRIVAL_SECONDS` and `BORED_SECONDS` set the timings. The next visit time is stored in `localStorage` under `cat.nextVisit`.
- `templates/base.html.twig`: the `.cat-layer` element for signed-in users. Its values are `data-cat-gap-minutes-value` (30) and `data-cat-max-taps-value` (5); change them here.
- `assets/styles/app.css`: the cat styles. The layer is fixed and ignores taps, and only the cat itself catches them. The zombie's shamble is a CSS animation.
- `tests/Functional/CatTest.php` tests:
  - the cat is on signed-in pages and not on the login page;
  - the at-most-5-taps setting;
  - the 30-minute gap, arrival within 5 seconds, and that a bored cat exists;
  - the controller uses `localStorage` and respects reduced motion;
  - the sprite sheet's size matches the controller's frame constants;
  - the file is small and the licence is noted.

  The walking, waving, faces and the zombie were checked in a real browser with Playwright.
