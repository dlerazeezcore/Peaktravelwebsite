# Peak Travel Website

Marketing website for **Peak Travel** (peaktravel.net) — a premium travel house and home of the Tulip Booking super-app.

Static single-page site, hosted on GitHub Pages.

## Structure

- `index.html` — the complete page (all page CSS/JS inline)
- `styles.css` + `tokens/` — Peak Travel design tokens (colors, fonts, typography, spacing)
- `assets/` — favicon and helpers
- `card/` — staff card pages (NFC/QR business cards); see `card/README.md`

## Notes

- Fonts: Outfit + Plus Jakarta Sans via Google Fonts (same as the design system).
- Contact form delivers submissions by email to contactform@peaktravel.net via FormSubmit (formsubmit.co) — no backend needed. The first submission triggers a one-time activation email to that inbox.
- Design source: Claude Design project "Peak Travel Website".
