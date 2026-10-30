# Look and Themes

The app uses the **"Soft"** look: a warm background, rounded cards with soft shadows, pill-shaped menus and a calorie ring on the main page. Every colour comes from the user's **colour theme**.

## Themes

Picked in the [[Profile]] (**Colour theme**: five swatches). Picking one shows it right away; **Save** keeps it, on every device (`user.theme`, default *Garden*).

| Theme | Based on | Main colour | "Ate more" | Snacks / alcohol |
|---|---|---|---|---|
| **Garden** | the app's original green | `#2f855a` | soft amber `#e9a85a` | lavender / dusty rose |
| **Olive** | *Olive Garden Feast* (606C38 283618 FEFAE0 DDA15E BC6C25) | olive | gold | copper / brick |
| **Beach** | *Sunny Beach Day* (264653 2A9D8F E9C46A F4A261 E76F51) | teal | orange | sand / coral |
| **Plum** | *Earthy Tones* (584B53 9D5C63 D6E3F8 FEF5EF E4BB97) | plum-rose | tan | blue / plum-grey |
| **Blossom** | pastel pink and peach (FFCED8 FFDDDD FFF4DE FFE8C4) | deeper pink | peach | lavender / berry |

Rules every theme follows:
- "Ate less" and "ate more" in the chart differ clearly in **lightness**, so they're told apart without colour vision too.
- Buttons with white text use a shade dark enough to read: Beach and Blossom use a slightly deeper teal / pink for buttons than the palette's own, which the chart and ring still use.
- Very pale palette colours (Plum's light blue, Blossom's pastels) are backgrounds and highlights; deeper versions are used where something has to stand out.

Visitors (landing page, login) always see *Garden*. The demo account can preview themes in its profile but not save them.

## Layout

- **Top bar:** the brand, the menu as pills (*Today · Weight · Recipes · Profile*, the current page highlighted), and on the right the email, *Log out* and a round avatar (first letter, opens the profile).
- **Phones:** the top menu is replaced by a **tab bar at the bottom** (Today, Weight, ＋, Recipes, Profile). On the main page the ＋ opens the add menu (Meal / Exercise / Weight); elsewhere it opens *Log a meal*. *Log out* is at the bottom of the profile. The cat's 🐾 sits above the tab bar.
- During "Tell us about yourself" there's no menu, only the account and *Log out*.
- **Main page overview:** a ring that fills with what's been eaten of the target (it turns to the "ate more" colour once the target is passed) with what's **left** in the middle; *Eaten* and *Burned* beside it; protein, carbs and fat each with a bar showing their share of the day's calories; the goal in a highlighted box. See [[Main Page]].
- The day's log shows each meal as a soft tile; on phones the meal's text has its own line, with the calories and actions below.

## Code

- `assets/styles/themes.css`: one block of colour variables per theme (`<html data-theme="…">`), all defining the same variables (tested). `assets/styles/app.css` uses only those variables.
- `App\Profile\Theme`: the themes, their labels, the picker's swatches and the phone toolbar colour (`<meta name="theme-color">`).
- `templates/base.html.twig`: `data-theme`, the top bar and the tab bar. `assets/controllers/theme_preview_controller.js`: the live preview while picking.
- Tests: `tests/Functional/ProfileTest.php` (default theme, picking one, every page and the toolbar colour follow, unknown themes rejected, every theme defines every colour), `tests/Functional/LayoutTest.php` (current page marked in both menus, the ＋ in the tab bar, the avatar, no menu during onboarding).
