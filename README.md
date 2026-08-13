# TNT Window Tinting — Demo Marketing Site

Demo-first marketing site for **TNT Window Tinting**, a locally owned automotive and residential window tinting shop in Zephyrhills, FL. Built by Wilson Innovations to pitch a clean, modern service site (the business currently has no website).

## Live
- https://wilsoninnovations.net/tnt-window-tinting/

## Business facts used (from their public Google Business Profile — nothing invented)
- Phone: (813) 778-3948 — `tel:+18137783948` / `sms:+18137783948`
- Address: 5233 Gall Blvd, Zephyrhills, FL 33542 (Pasco County)
- Rating: 4.8 stars across 346 Google reviews (featured — big social proof)
- Hours: Mon closed · Tue–Sat 9:00 AM–5:00 PM · Sun closed
- Services: automotive window tint (cars/trucks/SUVs, windshield sun strips) **and** residential/home window film — both real (a review describes an in-home measure + film install in under 2 hours)
- Locally owned & operated (owner not cleanly named in reviews — not invented)

## Design
- **Tier 2 — Showpiece / Night Shift** (dark premium): smoked near-black canvas, living "dynamite" orange-red aurora blob background + film grain, glass cards with glow edges, gradient text on hero words, gradient CTAs with shine sweep, one-shot blur/transform scroll reveals (all reduced-motion gated).
- Palette: graphite/smoked black + **dynamite orange-red** (#ff4e1a → #ff8a3d / #e01e07) — a nod to the "TNT" name, distinct from every sibling tint build.
- Fonts: **Asap Condensed** (display) + **Inter** (body), Google Fonts.
- Sections: sticky glass header (icon-only call button ≤600px, flush right), hero with ghost "TNT" display type, glass stat band, why-tint benefits grid, automotive feature, residential feature, 346-review social-proof section, pull-quote divider, visit/hours + map, CTA band, footer.
- No contact form, no owner-personality section, no invented prices/emails/founding year.

## Photos — all the business's own / customer job photos (no stock)
Downloaded from the TNT Window Tinting Google Business Profile and re-encoded (≤350KB, self-hosted in `img/`):
- `hero-auto-tint.jpg` — tinted Ford Raptor (customer job photo)
- `auto-tint-truck.jpg` — tinted Toyota Tundra (customer job photo)
- `residential-window-film.jpg` — home window film before/after (TNT-posted)
- `shop-interior.jpg` — TNT shop interior, "Quality · Experience · Reputation" (TNT-posted)
- `tint-detail.jpg` — tinted truck rear glass (customer job photo)
No Unsplash / third-party stock imagery used.

## Technical
- `noindex` meta (DEMO — remove when live).
- Open Graph + Twitter `summary_large_image`, absolute self-hosted og:image.
- `AutoWindowTintingShop` JSON-LD (phone, address, hours, 4.8/346 aggregateRating).
- Semantic HTML, alt text, AA-minded contrast, reduced-motion reveals, lazy-loaded images, works from `file://`.

---
Website by Wilson Innovations.
