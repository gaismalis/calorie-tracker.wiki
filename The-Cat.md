# The Cat 🐈

Just for fun. Now and then an orange cartoon cat walks onto the screen, waves, sits down somewhere (on top of whatever is there) and stays until you tap it away.

## How it behaves

- **When:** when you open the app, the cat walks in within 1–5 seconds. It comes **at most once every 30 minutes**: shooing it away sets the next visit 30 minutes later (stored in the browser's `localStorage`). Logging in doesn't matter, only opening a page. If a visit falls due while you're on a page, it comes then.
- **Arrives:** it walks in from the nearer side of the screen to a random spot, waves, then sits and blinks now and then.
- **Taps needed:** a random number from 1 to 5, picked when the cat arrives. Every tap except the last one gets a grumpy or smug face, a wiggle and a speech bubble ("meow", "mrrp?", "no.", "hiss", "5 more minutes", …).
- **Last tap:** a happy face, then it walks off the nearer side, three times as fast.
- **Ignored:** after 6–14 seconds of sitting without a tap, it gets bored. It pulls a face (grin, grumpy or smug) and calls out ("MEOW", "hello?", "pet me", "feed me", "I see you", …). Usually it then walks to another random spot and sits down again; sometimes it just stays. This repeats until you tap it away. Tapping it while it walks stops it on the spot.
- **Calling it (🐾):** the paw button on the main page (above the + on phones, bottom-right corner on wide screens) calls the cat, at most every **5 minutes**. The 5 minutes count from when the cat was last shooed away. The cat answers in a bubble next to the button:
  - cooldown over: a reply ("alright", "Lasagna?", "is it dinner?", "you rang?", "did someone say tuna?", …), and the cat walks in.
  - called too soon: an excuse ("I'm busy", "I'm cleaning myself", "what?", "in a meeting", "can't, I'm a loaf", "busy knocking things off the table", …), and it stays away.
  - already on screen: "I'm right here!", "look down", "hello??", …
  - with reduced motion on, it's always busy.
  The paw hides while the + menu is open, which uses the same spot.
- **Turning it off:** the small switch above the 🐾 button turns the cat off. Then it never visits, on any page, and the switch is hidden; only the 🐾 stays. **Pressing the 🐾 turns the cat back on and calls it**: it answers and walks in right away, whatever the 5-minute cooldown. The setting is saved to your account (`user.cat_enabled`, on by default), so it applies on every device.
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
- `templates/base.html.twig`: the `.cat-layer` element for signed-in users. Its values are `data-cat-gap-minutes-value` (30), `data-cat-max-taps-value` (5) and `data-cat-call-cooldown-minutes-value` (5); change them here. It listens for the `cat:call` window event.
- `templates/dashboard/_add.html.twig` has the 🐾 button. `assets/controllers/cat_call_controller.js` sends the `cat:call` event, with the button, so the answer appears next to it. The time the cat last left is stored in `localStorage` under `cat.lastLeft`.
- `App\Controller\CatController` (`POST /settings/cat`, CSRF-protected) sets `User::catEnabled` from the form's `enabled` field and goes back to the page you were on (paths on this site only). With the cat off, `base.html.twig` leaves out the `.cat-layer`, and `_add.html.twig` shows no switch and makes the 🐾 a submit button that turns the cat on. Before submitting, `cat_call_controller.js` (`wake`) sets `cat.wake` in `sessionStorage`; when the page is back, `cat_controller.js` sees it, answers next to the 🐾 and brings the cat in. The route isn't under `/cat/`, because that's `public/cat/` (the sprite), which the web server serves as static files.
- `assets/styles/app.css`: the cat styles. The layer is fixed and ignores taps, and only the cat itself catches them. The zombie's shamble is a CSS animation.
- `tests/Functional/CatTest.php` tests:
  - the cat is on signed-in pages and not on the login page;
  - the at-most-5-taps setting;
  - the 🐾 button, its 5-minute cooldown and its answers;
  - the switch turns the cat off on every page (and hides itself), the 🐾 turns it back on and calls it, needs a valid token, and only goes back to pages on this site;
  - the 30-minute gap, arrival within 5 seconds, and that a bored cat exists;
  - the controller uses `localStorage` and respects reduced motion;
  - the sprite sheet's size matches the controller's frame constants;
  - the file is small and the licence is noted.

  The walking, waving, faces and the zombie were checked in a real browser with Playwright.
