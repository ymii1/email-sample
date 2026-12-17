# PrintPro Holiday Promo — Responsive HTML Marketing Email

A single-file B2B HTML marketing email concept created as a portfolio sample for an HTML Email Developer application.

**Campaign:** Holiday promotion for **PrintPro**, a B2B commercial print shop offering business cards, flyers, tarpaulins, and custom calendars. This is a concept piece with no invented testimonials, client names, or statistics.

**Author:** Concept sample by Alcaeus Lucero

---

## Files

- `index.html` — Complete, self-contained HTML email (~29.3 KB, well under Gmail's 102 KB clipping limit).
- `README.md` — Project overview, architecture notes, and manual testing checklist.

---

## Modular Structure

Each section in `index.html` is commented as a reusable module (`<!-- MODULE N: ... -->`):

1. **Hidden Preheader** — Inbox preview copy padded with zero-width non-joiner characters to prevent body text bleed.
2. **Header** — Text-based `PrintPro` wordmark paired with a vermilion ink swatch, commercial print shop descriptor, and heavy press rule.
3. **Hero** — Full-bleed jet-black (`#111111`) poster block with personalized greeting (`{{first_name}}` with ESP fallback notes for Mailchimp, Klaviyo, and HubSpot), bold display headline, concise B2B copy, and a bulletproof Holiday Vermilion CTA button (`Get a quote` → `http://printproshop.onlinewebshop.net`).
4. **Featured Products (Pure-HTML Print Specimens)** — Three columns on desktop (600px) stacked cleanly on mobile (375px), each pairing a table-built print specimen (a miniature Dec 2026 desk calendar, a 3.5 × 2.0 in matte black business card, and a vinyl/A5 holiday flyer) with grounded product copy—100% readable with images blocked.
5. **Promo Code Band** — Full-bleed Holiday Vermilion (`#C8281E`) press ticket pairing bold `15% off` display type, `[Expiry date]`, and a high-contrast `HOLIDAY15` monospace stamp.
6. **Footer** — Placeholder business address, links (including an unsubscribe placeholder ready for ESP merge tags), and portfolio credit line.

---

## Technical Highlights

- **Table-based layout:** 600px max-width centered container with `role="presentation"` on all 19 layout tables.
- **Inline critical CSS:** All layout, typography, spacing, and color rules are inlined; `<style>` is reserved strictly for responsive `@media (max-width: 599px)` stacking and `@media (prefers-color-scheme: dark)` dark mode overrides.
- **Zero dependencies:** No JavaScript, flexbox, CSS Grid, external stylesheets, or frameworks.
- **Outlook MSO support:** Includes VML/Office XML namespaces, 96 DPI scaling settings, a fixed 600px MSO wrapper table, and a VML `v:roundrect` bulletproof CTA button.
- **Images-off resilience:** Pure HTML/CSS typographic and table-built print specimen layout using web-safe font stacks (`Arial`, `Courier New`) and zero external image dependencies, ensuring full readability when images are blocked.
- **Accessibility & Craft:** `lang="en"`, semantic heading hierarchy (`<h1>`, `<h2>`, `<h3>`), sentence-case untracked labels (no all-caps eyebrows or decorative middle-dot separators), and high-contrast color pairings (jet-black `#111111`, warm paper neutrals, and single Holiday Vermilion `#C8281E` accent).

---

## Local Verification Completed

- Rendered and visually inspected in headless Chromium (Microsoft Edge) at **600px** (desktop) and **375px** (mobile) in both light and dark color schemes.
- Confirmed zero horizontal overflow (`scrollWidth === innerWidth`) at both 600px and 375px, equal-height specimen frames on desktop, and clean single-column stacking on mobile.
- Audited file size (29.28 KB), markup constraints, and required content.

---

## Manual Testing Still Required

Browser rendering confirms HTML/CSS structure and responsiveness, but **this template has not yet been tested in live email clients**. Before production use, test via Litmus, Email on Acid, or real device inboxes across:

- **Outlook Desktop (Windows, Word rendering engine — Outlook 2016/2019/2021/365):** Verify VML `v:roundrect` button alignment, dashed border rendering on the promo box, 3-column table widths, and 120 DPI scaling.
- **Outlook Web (OWA) & New Outlook / Outlook.com:** Verify dark mode color inversion and spacing.
- **Gmail (Web, iOS, Android — Gmail & GANGA/IMAP accounts):** Verify `<style>` support, dark mode contrast adjustments, and that no message clipping occurs.
- **Apple Mail (macOS & iOS):** Verify `prefers-color-scheme: dark` overrides, link styling, and auto-linking prevention (`format-detection` / `x-apple-disable-message-reformatting`).
- **Yahoo Mail & AOL:** Verify media query stacking and table border rendering.
- **ESP Merge Tag & Link Substitution:** Replace `{{first_name}}` with the target ESP's fallback-safe syntax and replace `#unsubscribe` with the ESP's unsubscribe tag, then run a live test send.
