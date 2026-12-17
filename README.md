# Linda's Nails: demo website

Concept site for **Linda's Nails**, 600 N Austin Ave Ste F, Georgetown, TX 78626, (512) 240-5924.
Live: https://corbancarroll-1.github.io/lindas-nails-demo/

## The pitch
366 Google reviews and no website: no price list or service menu online, so new-to-Georgetown clients pick salons that show prices. This site adds a service menu, the jelly pedicure regulars rave about, live hours and an appointment request form.

## What's real vs. guessed
| Item | Source |
|---|---|
| Name, address, phone, 4.5★/366 | Google Maps / Birdeye |
| Hours Mon–Fri 9:30–7, Sat 9:30–6, Sun closed | Birdeye listing; confirm on Google |
| Jelly pedicure, SNS, technician Chloey | Google reviews |
| Pedicure + manicure prices | Real, from the salon's printed menu (Google photo, Oct 2023); confirm they're current. Dip/acrylic/art prices are **samples** |
| 15+ years | **Guess** from lead research |
| Photos | 4 client photos from the Google listing (Jul 2022 to Dec 2023); salon Instagram @lindanailsatx has more |

Look: Italiana + Jost, plum / lacquer red / blush.

## Stack & standards
- Plain HTML/CSS/JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
- Fonts self-hosted from Fontsource (SIL Open Font License 1.1, see `assets/fonts/OFL-LICENSE.txt`).
- Security: strict CSP (no inline JS/CSS, no third-party hosts), HSTS, nosniff, frame-deny, referrer and permissions policy in `_headers` and `vercel.json`. Hours JSON is validated before use and rendered with `textContent` only. Forms have a honeypot and client-side checks; they send nothing yet.
- Accessibility: semantic landmarks, skip link, visible focus, keyboard tabs and menu (Escape closes), labelled form fields with inline errors, count-ups announce only the final number, every animation off under `prefers-reduced-motion`. axe-core (WCAG 2 A/AA): 0 violations.
- Live "Open now / Closed" pill in Central Time from `data/hours.json`: the owner edits one file.

## Before going live
- Confirm everything marked with a dotted underline on the page (listed above).
- Wire the form to a real inbox or SMS service and validate on the server too; add that host to `connect-src` / `form-action`.
