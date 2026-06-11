# Creatively — 3D Portfolio Site (Pure Vanilla)

## Original Problem
Mumbai social-media agency portfolio for "busy founders". Spec: pure vanilla single HTML file (Three.js + GSAP via CDN), soft pastel palette, soap-bubble background system, all sections (Hero → Footer), Title Case throughout.

## Architecture
- Site lives at `/app/frontend/public/index.html` (vanilla HTML + CSS + JS).
- React `App.js` returns `null` — only acts as host shell.
- Assets: `/app/frontend/public/logo.png` (lightbulb + Creatively cursive), `/app/frontend/public/founder.jpg`.
- Brand palette: #C0B0E0 lavender, #F0C0C0 blush, #D0A0D0 mauve, #C0C0E0 periwinkle, #E0D0D0 dusty rose. Background #F5F2F7. Ink #1A1A1A.
- Font: DM Sans + Inter.

## What's Implemented (2026-12-11)
- All 14 sections: Preloader, Navbar, Hero, What We Do, Why Creatively, Work, Services, Results (animated counters), Testimonials, How It Works, Founder, Contact (form + Formspree placeholder + local success), Instagram strip, Footer + WhatsApp float.
- Hero bubble system v2: 5 large glassy soap-bubbles behind the headline — thin border, single highlight, high transparency, mouse parallax, breathing/floating animation. Bubbles fade out completely past the hero.
- Page-wide micro-dots: 220 (80 mobile) tiny brand-palette particles drifting upward across the entire document, cursor repulsion (~110px radius), redistributing across full pageH on load.
- GSAP ScrollTrigger rise-up reveal on all `.rise` elements + staggered grids + step-flip on How-It-Works.
- 3D card tilt + glossy highlight on hover. Logo cursor tilt + breathing.
- Formspree placeholder XXXXXXXX triggers local success animation + confetti burst.
- All copy in Title Case. All required edit comments present in source.

## Edit Points (placeholders the founder can swap)
- Calendly: `https://calendly.com/vrutti`
- WhatsApp: `https://wa.me/919076051169`
- Formspree: `XXXXXXXX`
- Instagram live feed: Behold.so embed comment
- Founder bio paragraph: empty `<p>` with comment
- 3 case studies, 3 packages, 3 testimonials — all marked with comments

## Next Action Items (P1)
- Add Behold.so or IG Basic Display API for live feed strip
- Wire real Formspree ID
- Add real case study screenshots / numbers
- Add /sitemap.xml + OG image for sharing
- Optionally compress founder.jpg (currently 1.8MB)

## Backlog (P2)
- Add accessibility audit (color contrast on lavender italic line)
- Add structured data (LocalBusiness schema) for SEO
- Add blog/insights subroute
