# PrintPro Holiday Promo — Responsive HTML Marketing Email

A single-file B2B HTML marketing email concept created as a portfolio sample for an HTML Email Developer application.

**Campaign:** Holiday promotion for **PrintPro**, a B2B commercial print shop offering business cards, flyers, tarpaulins, and custom calendars. This is a concept piece with no invented testimonials, client names, or statistics.

**Author:** Concept sample by Alcaeus Lucero

---

## Files

- `index.html` — Complete, self-contained HTML email (~22.2 KB, well under Gmail's 102 KB clipping limit).
- `README.md` — Project overview, architecture notes, and manual testing checklist.

---

## Modular Structure

Each section in `index.html` is commented as a reusable module (`<!-- MODULE N: ... -->`):

1. **Hidden Preheader** — Inbox preview copy padded with zero-width non-joiner characters to prevent body text bleed.
2. **Header** — Text-based `PrintPro` wordmark, commercial print shop descriptor, and seasonal edition label.
3. **Hero** — Personalized greeting (`{{first_name}}` with ESP fallback notes for Mailchimp, Klaviyo, and HubSpot), headline, short B2B copy, and a bulletproof CTA button (`Get a quote` → `http://printproshop.onlinewebshop.net`).
4. **Featured Products (Asymmetric 1+2 Press Sheet)** — Custom Calendars as a full-width lead row above two hairline-divided columns (Business Cards and Flyers & Tarpaulins) on desktop (600px), stacking cleanly into a single column on mobile (375px) with zero nested card boxes.
5. **Promo Code Band** — Full-bleed Deep Pine (`#18473A`) press band featuring an unboxed monospace `HOLIDAY15` code and expiry date (`[Expiry date]`).
6. **Footer** — Placeholder business address, links (including an unsubscribe placeholder ready for ESP merge tags), and portfolio credit line.

---

## Technical Highlights

- **Table-based layout:** 600px max-width centered container with `role="presentation"` on all 12 layout tables.
- **Inline critical CSS:** All layout, typography, spacing, and color rules are inlined; `<style>` is reserved strictly for responsive `@media (max-width: 599px)` stacking and `@media (prefers-color-scheme: dark)` dark mode overrides.
- **Zero dependencies:** No JavaScript, flexbox, CSS Grid, external stylesheets, or frameworks.
- **Outlook MSO support:** Includes VML/Office XML namespaces, 96 DPI scaling settings, a fixed 600px MSO wrapper table, and a VML `v:roundrect` bulletproof CTA button.
- **Images-off resilience:** Pure HTML/CSS typographic layout with web-safe font stacks (`Georgia`, `Arial`, `Courier New`) and zero external image dependencies, ensuring full readability when images are blocked.
- **Accessibility & Editorial Craft:** `lang="en"`, semantic heading hierarchy (`<h1>`, `<h2>`, `<h3>`), sentence-case untracked typography (no all-caps eyebrows or decorative middle-dot separators), and high-contrast color pairings (single Deep Pine `#18473A` accent with warm paper neutrals).

---

## Local Verification Completed

- Rendered and visually inspected in headless Chromium (Microsoft Edge) at **600px** (desktop) and **375px** (mobile) in both light and dark color schemes.
- Confirmed zero horizontal overflow (`scrollWidth === innerWidth`) at both 600px and 375px, clean hairline alignment on desktop, and consistent single-column stacking on mobile.
- Audited file size (22.23 KB), markup constraints, and required content.

---

## Manual Testing Still Required

Browser rendering confirms HTML/CSS structure and responsiveness, but **this template has not yet been tested in live email clients**. Before production use, test via Litmus, Email on Acid, or real device inboxes across:

- **Outlook Desktop (Windows, Word rendering engine — Outlook 2016/2019/2021/365):** Verify VML `v:roundrect` button alignment, dashed border rendering on the promo box, 3-column table widths, and 120 DPI scaling.
- **Outlook Web (OWA) & New Outlook / Outlook.com:** Verify dark mode color inversion and spacing.
- **Gmail (Web, iOS, Android — Gmail & GANGA/IMAP accounts):** Verify `<style>` support, dark mode contrast adjustments, and that no message clipping occurs.
- **Apple Mail (macOS & iOS):** Verify `prefers-color-scheme: dark` overrides, link styling, and auto-linking prevention (`format-detection` / `x-apple-disable-message-reformatting`).
- **Yahoo Mail & AOL:** Verify media query stacking and table border rendering.
- **ESP Merge Tag & Link Substitution:** Replace `{{first_name}}` with the target ESP's fallback-safe syntax and replace `#unsubscribe` with the ESP's unsubscribe tag, then run a live test send.
