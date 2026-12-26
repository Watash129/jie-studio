# J.iE Studio website

Portfolio site for J.iE Studio, a photography studio (Cebu City).
Facebook page: https://www.facebook.com/profile.php?id=100063820012632

## Files
- `index.html`: the whole site (HTML, CSS, JS; logo embedded as base64). No build step.
- `photos/`: images the page loads by name. A missing file shows a colored placeholder.

Preview: `python3 -m http.server 8000`, then open http://localhost:8000

Live site: https://watash129.github.io/jie-studio/ (GitHub Pages, from the `main` branch of the public repo https://github.com/Watash129/jie-studio).
Anything pushed to `main` goes live, so push only when the owner asks. `.gitignore` keeps `dashboard/` out of the public repo; leave it that way.
The live booking form uses email, because open times come from the dashboard.

- `dashboard/`: the private staff dashboard ("Day board"). The studio runs it on a Windows PC (setup in `dashboard/WINDOWS.md`); this Mac is for changes and practice, so keep it working on both.
  Never upload this folder with the website. Client records live in `%LOCALAPPDATA%\JiE Studio` (Windows) or `~/Library/Application Support/JiE Studio/` (Mac), never here.
  It also serves the website on port 8000, so the booking form in `index.html` can show open times. Without it, the form falls back to email.
  Clients may only reach `booking.py`'s port. The dashboard's port goes online only behind the staff sign-in (`signin.py`); steps in `dashboard/GO-ONLINE.md`.
  After changing it, run `python3 dashboard/test.py`. Try things with `--demo`, not on real records.

## Page order
Hero (spinning photo carousel, bottom category carousel, side "Book a shoot" tab, Menu dropdown),
statement, gallery (Pre-Birthday, Portraits, then the Portfolio wall), client reviews, services (`#work`), about, booking form.
The old Pricing section was removed (owner's request, December 2026): prices belong in Top Packages.
The booking form will move to its own page in the dashboard's style. Three designs are on a canvas for the owner to choose from:
https://claude.ai/artifact/E3puJKMe1YGcEraNZKeRMs. Until then the form stays on the main page.
The owner has set these designs aside for now (December 26, 2026).

Portfolio: 40 photos with type buttons, "Show all" and a large view. Everything comes from the `PORTFOLIO` list in the script
(file name, type, width divided by height). Picked for plain black, gray and white backdrops to match the site.

Services, in order: Top Packages (rounded grey containers drifting right to left; rests on hover, opens on click), search bar,
six types of shoot (Portraits, Graduation, Pre-birthday, Christmas, Family, Maternity). Searching lists matching packages below the types. Each opens a preview
pop-up with price, inclusions and a button that starts the booking. Modelled on Canva's template pages, in the site's own black and white.
Everything comes from the `SHOOTS` and `PACKAGES` lists in the script. Type names must match the types in the dashboard's Settings.
Carousel speed is `SPEED` in the script. It loops endlessly and can be thrown, swiped or rolled like the hero.
Entry and exit fade: the section arrives as a blank page, a line of text fades in, then the page fades into the section. Scrolling back up plays it in reverse
(the owner asked for this; it replaced the one-time photo prints intro). Links go to `#services`, past the fade. Reduced motion skips it.
The owner chose this version ("Slow sweep"). Its wording is `FADE_TEXT` in the script.

Later CSS rules near the end of `<style>` override earlier ones, so check for duplicates before editing.

## Design decisions so far
- Light theme only, black and white, Inter Tight. No dark mode, no heavy glows, soft shadows.
- Keep the current look and animations unless the owner asks for a change.

## Photo slots
- Hero: `1.jpg` to `12.jpg`. Weddings 1,5,9; Portraits 2,6,10; Fashion 3,7,11; Products 4,8,12.
  Only the portraits are filled. Weddings are left blank on purpose for now.
- `pre-birthday-1..5.jpg` (1 left, 2 large center, 3 and 4 small, 5 right)
- `portraits-1..3.jpg` (1 left, 2 tall center, 3 right)
- Portfolio: `portfolio-01..40.jpg` (large, 1600 px) and `portfolio-01..40-s.jpg` (for the wall, 760 px high).
- Services: `graduation-1..2.jpg`, `christmas-1..2.jpg`, `family-1..2.jpg`, `maternity-1..2.jpg` (1 is the main photo).
  Portraits and Pre-birthday reuse the photos above. Don't reuse `pre-birthday-2.jpg`: it shows a child's name.

## Still to do (need real information from the owner; don't invent it)
- Confirm the booking email. It is set to the address on the Facebook page (`const EMAIL` in the script).
- Booking form: GCash and BPI codes (`photos/qr-gcash.png`, `photos/qr-bpi.png`), and the terms and conditions.
- Package names, prices, inclusions and which ones sell best, for the `PACKAGES` list. The Facebook page says to message for prices.
  Only the Christmas Mini Session inclusions are real (posted September 2026).
- Six client reviews with names (placeholders now). Use real ones only.
- Approve the About text (drafted only from facts on the Facebook page).
- Instagram link (still points to instagram.com).
- Fashion, Products and Wedding photos, or rename those categories to match real offerings.

## Before going live
`private/portfolio-photo-list.csv` says which client each portfolio and service photo came from, with a consent column. It holds client
names, so `.gitignore` keeps `private/` out of the public repo; leave it that way. The originals are on the owner's One Touch drive.
The owner confirmed consent for these photos and asked for the upload on December 26, 2026. Check consent again for any photo added later.
The photos show real clients, including children. Get consent (parents' for minors);
one dinosaur-theme photo shows a child's name on a sign.
