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
statement, gallery (Pre-Birthday, Portraits, Baby sets, Christmas sets, then the Portfolio wall), client reviews, services (`#work`), about, booking form.
The old Pricing section was removed (owner's request, December 2026): prices belong in Top Packages.
The booking form will move to its own page in the dashboard's style. Three designs are on a canvas for the owner to choose from:
https://claude.ai/artifact/E3puJKMe1YGcEraNZKeRMs. Until then the form stays on the main page.
The owner has set these designs aside for now (December 26, 2026).

**Only use photos already posted on the J.iE Studio Facebook page** (owner's rule, December 2026): clients gave permission before those were posted.
Every photo is listed once, in `PHOTOS` in the script, by type of shoot and then by set ("file name, width divided by height").
The walls below, the service previews and the large view all read from it.

Baby sets: 42 first-birthday sets, one card each; a card opens that set's photos. Set names are descriptions, not the studio's official names.
Christmas sets: three, given equal space: Snowy blue (2026, shown first), Giant gifts (2025), Red and white (2024). The front photos are in `XMAS` in the script.
Portfolio: 100 highlights with type buttons and "Show all". The order is the `PORTFOLIO` list of file names. Color is welcome here (the owner asked to go beyond black and white).

Services, in order: Top Packages (rounded grey containers drifting right to left; rests on hover, opens on click), search bar,
the owner's 14 types of shoot plus Christmas Mini Session. Searching lists matching packages below the types. Each opens a preview
pop-up with price, inclusions, that type's photos and a button that starts the booking. A type with no photos shows the studio's mark and a Facebook link. Modelled on Canva's template pages, in the site's own black and white.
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
- Hero: 12 cards. Baby sets, Maternity and Couples use photos from the list; the Portraits cards are the owner's `2.jpg`, `6.jpg`, `10.jpg`.
- Pre-Birthday panel: `pre-birthday-1`, `3`, `5.jpg` plus `baby-24` and `baby-33`. Portraits panel: `portraits-1..3.jpg`.
- Everything else: `<type>-NN.jpg` (large, 1500 px) and `<type>-NN-s.jpg` (small, 640 px high). Types: `baby`, `kids`, `predebut`, `young-adult`,
  `solo`, `maternity`, `gender-reveal`, `couple`, `prenup`, `family`, `family-mini`, `christmas-gifts`, `christmas-red`,
  `christmas-blue`, `exclusive`, `adult-mini`, `newborn`, `graduation`. Every type of shoot has at least 11 photos.
- Never show a readable name: check letter boards in baby sets, jerseys and ultrasound prints, and crop or skip.
- Photos taken off the site are kept in `private/unused-photos/`.

## Still to do (need real information from the owner; don't invent it)
- Confirm the booking email. It is set to the address on the Facebook page (`const EMAIL` in the script).
- Booking form: GCash and BPI codes (`photos/qr-gcash.png`, `photos/qr-bpi.png`), and the terms and conditions.
- Package names, prices, inclusions and which ones sell best, for the `PACKAGES` list. The Facebook page says to message for prices.
  Only the Christmas Mini Session inclusions are real (posted September 2026).
- Six client reviews with names (placeholders now). Use real ones only.
- Approve the About text (drafted only from facts on the Facebook page).
- Instagram link (still points to instagram.com).

## Before going live
`private/portfolio-photo-list.csv` gives each photo's original and the Facebook album it was posted in. Originals are on the owner's One Touch drive;
70 (from `christmas-blue` to `graduation`, and `family-mini-07` on) were saved from the Facebook page into `private/from-facebook/`. It holds client
names, so `.gitignore` keeps `private/` out of the public repo; leave it that way.
The photos show real clients, including children. A photo that is not on the Facebook page needs consent first (parents' for minors).
