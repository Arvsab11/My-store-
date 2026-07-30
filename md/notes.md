# Web Template Store — Project Notes

_Last synced: 2026-07-29_

Building a small collection of HTML website templates to sell as digital products. Built with plain HTML/CSS/JS only (no WordPress, Webflow, or frameworks).

This project spans 3 folders — the same copy of these notes lives in each so none of them are a single point of failure:
- `../claude-test/` — Template 1
- `../cafe-template/` — Template 2
- `../my-store/` (this folder) — the seller landing page

## What's Been Built

**Template 1 — Skinsoul (Skincare)**
- Path: `/Users/sabrinaarvi/projects/claude-test/index.html`
- Elegant minimal skincare brand site
- Features: sticky nav, hero with bg image, product grid with prices + Add to Cart buttons, working cart sidebar (open/close, qty controls, total), testimonials section, contact, footer
- README.md added with customization + deploy instructions
- Was previously deployed as a standalone live demo: skinsoul.netlify.app / https://arv11.github.io/skinsoul (per claude-test/notes.md — not yet re-verified as still live)

**Template 2 — Roastwood Café**
- Path: `/Users/sabrinaarvi/projects/cafe-template/index.html`
- Warm cozy cafe/coffee shop site
- Features: dark brown nav, hero with left-aligned text, perks bar, menu grid with tabs, our story section with stats, testimonials, hours & location, footer
- README.md added with customization + deploy instructions
- No standalone live demo deployed yet

**Seller Landing Page — PixelReady**
- Path: `/Users/sabrinaarvi/projects/my-store/index.html`
- Store page showcasing both templates for sale
- Git repo, remote on GitHub (`Arvsab11/My-store-`) — has local uncommitted changes as of 2026-07-29
- Buy Now buttons: simplified from a full JS cart/checkout system to direct per-template "Buy Now →" links straight to Gumroad product pages (decided 2026-07-29 for fastest launch — no multi-item cart/checkout logic needed)
  - Skinsoul button → `https://pixelreadystudio.gumroad.com/l/skinsoul` (PLACEHOLDER — swap once real product exists)
  - Roastwood Café button → `https://pixelreadystudio.gumroad.com/l/roastwood-cafe` (PLACEHOLDER — swap once real product exists)
- **Known issue found 2026-07-29, not yet fixed:** the "Live Preview →" buttons on both template cards are non-functional (no link wired up).

## Gumroad Account Status (checked live 2026-07-29)

- Account exists: `pixelreadystudio.gumroad.com`, payee name "Arvia nur fadila"
- **Only 1 of 3 products uploaded so far:** "Match Day – Tennis Instagram Templates" ($7, Published, 0 sales) — link: `pixelreadystudio.gumroad.com/l/nfqhxh`
- Skinsoul and Roastwood Café are **not yet uploaded** as Gumroad products
- Bank payout method is filled in (account ending 2583, Individual account type)
- **Blocker: ID verification pending via Stripe** — yellow banner on gumroad.com/settings/payments says "Complete pending verification requirements via Stripe" / "Before you upload your ID". This must be completed before payouts will actually work.
- Minimum payout threshold for Indonesia is $100 — sales will process and accumulate even before that, but no money moves to the bank account until the balance crosses $100.

## Pending Next Steps

1. **User:** Complete Stripe ID verification on Gumroad (blocker for getting paid)
2. **User:** Upload Skinsoul and Roastwood Café as new Gumroad products ($29 each), publish, get the real product links
3. **Then:** paste the two real Gumroad links into the placeholder hrefs in `my-store/index.html` (search for `CUSTOMIZE:` comments)
4. Fix or remove the non-functional "Live Preview" buttons in `my-store/index.html`
5. Commit the pending `my-store` changes to git and push
6. Deploy `my-store` to Netlify (free, drag and drop)

**Why:** User wants to sell templates as passive income digital products and wants to launch ASAP.
