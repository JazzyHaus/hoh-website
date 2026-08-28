# Haus of Hairess — Website Build

A luxury, editorial-style website prototype for **Haus of Hairess LLC**, a premium hair extension and beauty company in San Antonio, TX. This static build implements the full brand experience, copy, and page structure from the creative brief and is meant to serve two purposes:

1. **A working visual prototype** you can open in any browser to review the full design, layout, and interactions.
2. **A copy + structure deck** — every headline, subheadline, section, and CTA in the brief has a home here, ready to be transferred into the Squarespace editor (Squarespace sites aren't built from a code repo, so this project is the design/content source of truth that a builder works from inside Squarespace, or that a developer converts into a Squarespace Code Block / custom template).

## Pages

| File | Nav label | Purpose |
|---|---|---|
| `index.html` | Home | Hero, brand intro, pillars, Collections, Featured Experience, Why HOH, Consultation CTA, Shop teaser, Transformations gallery, Testimonials |
| `about.html` | The Haus | Founder story, brand evolution |
| `collections.html` | Collections | Fusion, Weft, Foundation, Signature Consultation detail |
| `experience.html` | The Experience | 5-step client journey (Discover → Consult → Curate → Transform → Maintain) |
| `shop.html` | Shop | Retail categories (raw hair, bundles, closures, frontals, products, hair care) |
| `journal.html` | Journal | Editorial/blog landing for SEO content |
| `book.html` | Book Now | Conversion page: funnel explainer, consultation request form, location, socials |
| `policies.html` | (footer) | All 10 required policy sections |
| `faq.html` | (footer) | All 12 required FAQ items, accordion UI |

## Design system

- `css/style.css` — CSS custom properties for the full palette (ivory, champagne, taupe, espresso, black, jade accent, metallic champagne), typography, and every reusable component (nav, hero, collection cards, pillars, journey steps, accordion, gallery, forms, footer).
- Typography: **Cormorant Garamond** (serif display), **Jost** (sans-serif body/nav), **Parisienne** (script accent, used sparingly) — loaded via Google Fonts.
- Fully responsive, mobile-first; sticky header goes solid on scroll; full-screen mobile nav.
- `js/main.js` — mobile nav toggle, scroll-based header state, FAQ accordion, transformation-gallery filters, scroll-reveal animation.

## Placeholder photography

No real photography assets were provided, so every image slot (`.ph` divs) uses tasteful gradient placeholders labeled with a caption describing what should go there (e.g. "Editorial photography — luxury hair & texture"). **Before launch, replace every `.ph` block with real editorial photography** — the brief specifically calls for high-quality imagery to carry the luxury feel, and gradients are a stand-in only.

## Moving this into Squarespace

- Use this HTML/copy as the content source for Squarespace's built-in sections (Fluid Engine) rather than embedding it as raw code — Squarespace's native blocks will handle responsiveness, image cropping, and SEO fields more natively than a hand-coded page.
- Recreate the palette as a Squarespace Style/Design Panel theme (colors are defined as CSS variables at the top of `style.css` for easy reference).
- Add the Google Fonts pairing (or Squarespace's closest built-in equivalents) in Site Styles.
- The booking form in `book.html` is a non-functional placeholder — replace with Squarespace's native Scheduling/Acuity block, or a form block wired to your CRM, so the funnel (Explore → Consult → Questionnaire → Deposit → Appointment) is actually functional.
- `robots.txt` and `sitemap.xml` are included as references; Squarespace generates its own automatically once the site is live.

## SEO

Each page has a unique, keyword-informed `<title>` and meta description targeting terms from the brief (e.g. "luxury hair extensions San Antonio", "K-Tip extensions San Antonio", "luxury sew-in"), clean semantic heading hierarchy (single `h1` per page), and descriptive alt/caption text on all image placeholders to be carried over to real photography.

## Viewing locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
