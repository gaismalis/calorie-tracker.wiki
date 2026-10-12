# The Cat 🐈

Just for fun. Now and then a cat walks onto the screen from the right, sits down somewhere (on top of whatever is there) and stays until you tap it away.

## How it behaves

- **Taps needed:** a random number from 1 to 7, picked when the cat arrives. Every tap except the last one makes it wiggle and say something ("meow", "mrrp?", "no.", "5 more minutes", …). The last tap makes it run off to the left.
- **How often:** the next visit is due 2–6 hours (random) after the cat was last shooed away. Once a visit is due, the cat walks in 3–12 seconds after a page opens.
- **It doesn't give up:** if you leave the page without shooing it, it comes back on the next page.
- **Where:** only on pages for signed-in users, never on login or registration pages.
- **Reduced motion:** if the phone or computer is set to reduce motion, the cat never comes.
- **Hidden tab:** the cat waits while the tab is in the background.
- **Dialogs:** the cat sits above the page but below open dialogs (e.g. "+ Add meal"), so it never blocks a form you're filling in.

## Summon it now

To see it without waiting, run this in the browser console, then reload the page:

```js
localStorage.setItem('cat.nextVisit', '1')
```

## Code

- `assets/controllers/cat_controller.js`: the Stimulus controller. It handles timing, walking (Web Animations API), taps and speech bubbles. The next visit time is stored in `localStorage` under `cat.nextVisit`.
- `templates/base.html.twig`: the `.cat-layer` element for signed-in users. Its values are `data-cat-min-hours-value` (2), `data-cat-max-hours-value` (6) and `data-cat-max-taps-value` (7); change them here.
- `assets/styles/app.css`: the cat styles. The layer is fixed and ignores taps, and only the cat itself catches them.
- `tests/Functional/CatTest.php`: tests that the cat is on signed-in pages and not on the login page, the at-most-7-taps setting, and that the controller uses `localStorage` and respects reduced motion. The walking and tapping were checked in a real browser with Playwright.
