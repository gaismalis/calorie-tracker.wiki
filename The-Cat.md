# The Cat 🐈

Just for fun. Now and then an orange cartoon cat walks onto the screen, waves, sits down somewhere (on top of whatever is there) and stays until you tap it away.

## How it behaves

- **Arrives:** walks in from the nearer side of the screen to a random spot, waves, then sits and blinks now and then.
- **Taps needed:** a random number from 1 to 5, picked when the cat arrives. Every tap except the last one gets a grumpy or smug face, a wiggle and a speech bubble ("meow", "mrrp?", "no.", "hiss", "5 more minutes", …).
- **Last tap:** a happy face, then it walks off the nearer side, three times as fast.
- **Zombie:** about 1 visit in 20 is a blue zombie cat. It shambles in and says "braaains".
- **Right after logging in:** the cat comes within 1–5 seconds on the first page, whatever the schedule. This happens once per login: going back to that page or reloading doesn't bring it again. `CatAfterLoginSubscriber` sets a session flag on a successful app login, and `base.html.twig` reads and removes it as `data-cat-soon-value`.
- **Otherwise:** the next visit is due 2–6 hours (random) after the cat was last shooed away. Once a visit is due, the cat walks in 3–12 seconds after a page opens.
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
| 31 | grin (not used yet) |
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

- `assets/controllers/cat_controller.js`: the Stimulus controller. It handles timing, the walk (Web Animations API for movement, frame stepping for the legs), poses, taps and speech bubbles. The next visit time is stored in `localStorage` under `cat.nextVisit`.
- `templates/base.html.twig`: the `.cat-layer` element for signed-in users. Its values are `data-cat-min-hours-value` (2), `data-cat-max-hours-value` (6) and `data-cat-max-taps-value` (5); change them here.
- `src/EventSubscriber/CatAfterLoginSubscriber.php`: on a successful login to the app (not the admin back office), it marks the session so the next page brings the cat soon.
- `assets/styles/app.css`: the cat styles. The layer is fixed and ignores taps, and only the cat itself catches them. The zombie's shamble is a CSS animation.
- `tests/Functional/CatTest.php` tests:
  - the cat is on signed-in pages and not on the login page;
  - the at-most-5-taps setting;
  - after logging in, the first page asks for the cat soon, and later pages don't;
  - the controller uses `localStorage` and respects reduced motion;
  - the sprite sheet's size matches the controller's frame constants;
  - the file is small and the licence is noted.

  The walking, waving, faces and the zombie were checked in a real browser with Playwright.
