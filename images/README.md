# Screenshot checklist

Put every screenshot in this folder with the exact file name below. The presentation references these names from `../index.html`. When a file is missing, the slide shows a labelled placeholder with the file name and capture hint.

General rules for all screenshots:

- Capture only the page area (no browser tabs, bookmarks or OS chrome).
- Use the **dark theme** unless the table says light (only `theme-light.png`).
- Use **English** unless the table says Arabic.
- Use a demo account. Do not show real emails, passwords, recovery codes or personal data.
- Desktop size: **1440 × 900** viewport. Mobile size: **390 × 844** viewport.
- PNG format, clear text, no compression artifacts.
- The presentation itself stays dark on every slide, including the light-theme screenshot slide.

| # | File name | Slide | What to capture | Theme | Language | Screen size |
|---|---|---|---|---|---|---|
| 1 | `home.png` | 2 — Context and my role | Home page near the top: hero with the stadium photo / 3D globe and the main call-to-action buttons. This shows the journey entry point. | Dark | English | 1440 × 900 |
| 2 | `login.png` | 3 — Authentication | Login page with the email field, password field and "Sign in" button visible. Two-column auth layout with the stadium aside if possible. | Dark | English | 1440 × 900 |
| 3 | `login-google.png` | 3 — Authentication | Same login page with the Google "Sign in with Google" button fully loaded below the email form. Requires `GOOGLE_CLIENT_ID` to be set so the button renders. | Dark | English | 1440 × 900 |
| 4 | `login-2fa.png` | 3 — Authentication | Two-factor verify page shown after logging in with an account that has 2FA enabled: heading "Verify your identity", code field and "Verify" button. | Dark | English | 1440 × 900 |
| 5 | `splash.png` | 4 — Startup auth states | Splash screen while the current user loads. To capture: log in, reload the page and take the screenshot during `initializing` (throttle the network in DevTools if needed). It shows the centred ring and "Loading current user session". | Dark | English | 1440 × 900 |
| 6 | `session-check.png` | 4 — Startup auth states | Session check page in the `unverified` state, with the "We couldn't verify your session" card, Retry button and explanatory text. To capture: stay logged in, reload with the request to `/api/v1/users/me` blocked or offline (DevTools request blocking / offline mode). Do not let the request return 401; 401 logs the user out. | Dark | English | 1440 × 900 |
| 7 | `rtl-arabic.png` | 8 — Internationalization and RTL | Home page or cities page in Arabic with the RTL layout mirrored and the Cairo font visible. The navbar, cards and headings must show right-to-left order. | Dark | Arabic (`ar`) | 1440 × 900 |
| 8 | `theme-dark.png` | 9 — Visual identity | One content page (for example Cities list or Home) in the dark theme. Use the same page and scroll position as `theme-light.png` so the comparison is clear. | Dark | English | 1440 × 900 |
| 9 | `theme-light.png` | 9 — Visual identity | The exact same page and scroll position in the light theme. Use the navbar theme toggle. This is the only light-theme screenshot; it is shown inside the dark presentation slide. | Light | English | 1440 × 900 |
| 10 | `responsive-desktop.png` | 10 — Responsive, themes and shared components | A representative page (for example Home or Cities) at desktop width, showing the full desktop navbar, cards in a multi-column grid and page content. | Dark | English | 1440 × 900 |
| 11 | `responsive-mobile.png` | 10 — Responsive, themes and shared components | The same page at mobile width, showing the collapsed mobile navigation, stacked cards and readable touch targets. Capture the viewport (not a full-page tall scroll) for a clean phone-shaped image. | Dark | English | 390 × 844 |
| 12 | `components.png` | 10 — Responsive, themes and shared components | Shared components in use. Best option: a prepared showcase page or section showing buttons, text fields, select, dropdown, modal, toast, badge, avatar, progress bar, empty and error messages. Alternative: a real page that shows several of them (for example account security with fields, buttons and a modal). | Dark | English | 1440 × 900 |
| 13 | `cities.png` | 11 — Cities, matches and the catalog | Cities list page with city cards, photos and pagination visible. | Dark | English | 1440 × 900 |
| 14 | `city-detail.png` | 11 — Cities, matches and the catalog | A city detail page: city header/stadium summary, match section or city sections. A full-page capture is preferred if it stays readable; otherwise capture the top two sections. | Dark | English | 1440 × 900 |
| 15 | `matches.png` | 11 — Cities, matches and the catalog | Matches list page with match cards, city/date filters and pagination visible. | Dark | English | 1440 × 900 |
| 16 | `match-detail.png` | 11 — Cities, matches and the catalog | A match detail page with the teams, kickoff, venue and "More matches in this city" section visible. | Dark | English | 1440 × 900 |
| 17 | `catalog.png` | 11 — Cities, matches and the catalog | Catalog page in the Restaurants tab (or Hotels tab) with the category tabs, city/type filters, sort control and result cards visible. Restaurants is preferred because it also shows the name search. | Dark | English | 1440 × 900 |
| 18 | `account.png` | 12 — Account page and dialogs | Account page, for example the Profile details section, with the sidebar and profile summary visible. | Dark | English | 1440 × 900 |
| 19 | `account-dialog.png` | 12 — Account page and dialogs | Account page with the Change email dialog open over it (dimmed and blurred backdrop). Open Account → Account security → Change email. Do not submit. | Dark | English | 1440 × 900 |

## Adding or replacing a screenshot

1. Save the file in this folder with the exact file name from the table.
2. Reload `../index.html`; the placeholder is hidden when the image loads.
3. To re-capture, keep the same name and size so the layout stays consistent.

## Screenshot tips

- For `splash.png`, a fast local load may hide the splash too quickly. Use DevTools → Network → Slow 3G or a network throttle, then reload while logged in.
- For `session-check.png`, use DevTools → Network → request blocking for `/api/v1/users/me` (or Offline), then reload while logged in. The page must show `unverified` ("We couldn't verify your session"), not the login page.
- For `login-2fa.png`, enable 2FA in Account → Account security first, then sign out and sign in again to reach the verify page.
- For `theme-light.png`, use the theme toggle in the navbar or Account → Preferences. Switch back to dark afterwards.
- For `components.png`, the current app has no dedicated showcase route. A temporary page that renders the shared components is acceptable for this one screenshot; the project audit also recommends preparing a design-system page for the evaluation.
