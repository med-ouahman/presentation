# Accuracy status

Checked against the project code on 2026-12-22. The deck now shows only behavior that exists in the code. Items that do not work yet are removed from the slides and speaker notes.

## Omitted from the deck

- **Cross-tab login and logout sync.** The frontend has no `BroadcastChannel` or `storage` event listener. Another open tab learns about a logout only through a later 401 response. This is not presented as a feature or as a next step in the deck.
- **Automatic redirect home with a notice for wrong roles.** The code sends the user to `/forbidden`. The page shows a translated message and a “Go back to Home” link. The deck says this, not the home-redirect wording.
- **API client prepending the base path.** `API_CONFIG` holds `BASE_URL` and the endpoint paths. Callers join them. `ApiClient` adds the language header and query parameters. The deck says this.
- **City detail refetching on language change.** `city-detail.ts` requests the city by route id only and does not use the locale signal. The deck only names the pages that do reload on language change: matches, catalog, cities list and home upcoming.
- **“Emerald” primary.** The real tokens are `#11d915` for dark theme and `#366b0b` for light theme. The deck calls the color green and shows the real token values.

## Kept because the code supports it

- **Google sign-in with 2FA.** `login.ts` sends `twoFactorRequired` responses to `/2fa/verify` for both email and Google login. The backend test `AccountSecurityIntegrationTest` also checks that Google login returns `twoFactorRequired`. The `auth.google.twoFactorPending` translation string is not used in the code.
- **Role guard** sending users to `/forbidden` with a translated message and a home link.
- **Auth tests.** `auth.service.spec.ts` covers startup states, session expiry and the “no secret in localStorage” rule. Other specs cover login, 2FA verify, catalog, cities, account and the theme and language services.

## Next steps and change idea (not in the app yet)

- **Enable SSR.** `frontend/angular.json` has a browser build only, and `@angular/ssr` is not in `frontend/package.json`. The deck lists SSR as a next step, not as a current feature.
- **Add accessibility.** The app already has ARIA labels, field error wiring, focus-visible outlines, a CDK focus trap in dialogs and reduced-motion rules. It has no complete keyboard and screen-reader audit or automated checks. The deck lists a full pass as a next step.
- **“What I would change: have a more energetic UI with an eye-catching identity.”** This is a design opinion for the next version, not a current feature.

## Still unverified

- I did not run the Angular app or the test suite. The accuracy check is based on source reading, the README, the docs and git history.
- The presentation was not opened in a browser (no Chrome in this environment). Only the HTML, CSS and JS were written and statically checked.
- Screenshots are not in `presentation/images/` yet, so the deck shows labelled placeholders. File names and capture instructions are in `images/README.md`.
- The deck requests local font names (Space Grotesk, Inter, Cairo, Red Hat Mono) and falls back to system fonts if they are not installed.
