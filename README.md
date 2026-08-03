# Dott Studios Website

A modern, minimal 5-page brochure site for Dott Studios — built as a landing site for clients, using your real photos, logo, and existing booking/gallery tools.

## Structure

```
dottstudios-website/
├── index.html          Home — hero slideshow, services, featured gallery
├── work.html            Portfolio grid + full CloudSpot client gallery
├── pricing.html          Package cards + FAQ
├── about.html            Studio story + testimonials
├── contact.html          CloudSpot lead-form embed
├── css/style.css         All site styling
├── js/main.js             Mobile nav, hero slideshow, gallery lightbox
└── images/
    ├── logo.png            Your logo
    ├── favicon.ico
    ├── h0X-md.jpg          Web-sized images (used on the site)
    ├── h0X-lg.jpg          Larger versions (hero background, lightbox)
    └── full/h0X.jpg        Original full-resolution files (not used on the site — kept as backups)
```

## Previewing locally

The site is static HTML/CSS/JS — no build step. To preview it with working relative links, serve the folder rather than opening the files directly:

```bash
cd dottstudios-website
python3 -m http.server 4173
```

Then open `http://localhost:4173` in a browser. (Opening `index.html` directly by double-clicking also works for a quick look, but some browsers handle local file links slightly differently than a real server.)

## Deploying

Upload the entire contents of this folder to your web host, replacing what's currently at dottstudios.ca. No server-side code, database, or build process is required — it's plain HTML/CSS/JS.

## Third-party embeds

The site relies on two of your existing CloudSpot services, embedded live via `<iframe>`:

- **work.html** — `https://dottstudios.client-gallery.com` (full client gallery)
- **contact.html** — `https://dottstudios.studio.cloudspot.io/lead-forms/...` (lead/contact form)

Both were working at time of writing. If you ever change your CloudSpot URLs, update the `src` attribute on the relevant `<iframe>` in that page.

## Known open item: booking

Pricing page "Book Now" buttons currently link to `contact.html`. Your real bookable packages actually live on `https://dottstudios.dayschedule.com`, with 9 specific sessions (Children Gold/Silver/Bronze, Portrait Gold/Standard/Mini, Family Gold/Silver/Mini), each with its own URL, e.g. `dottstudios.dayschedule.com/family-gold-photography-session`. DaySchedule also supports an embeddable popup/inline widget so clients can book without leaving the site. This hasn't been wired up yet — see the conversation history for the options considered (popup widget vs. link-out vs. full inline calendar) whenever you're ready to pick that up.

## Content notes

- Pricing numbers for Children and Portrait sessions were carried over from your old site (they match your DaySchedule package deliverables). Family session tiers don't have published prices yet.
- Testimonials on the About page (Abigail & Henry, Miguel & Nina) are real quotes pulled from your Pixieset site, replacing the fake placeholder testimonials that were on the old template.
- Google Fonts (Cormorant Garamond, Jost) are loaded from Google's CDN — the site needs an internet connection to render fonts correctly; there's no local fallback bundled.
