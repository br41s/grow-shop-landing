# grow-shop-landing

Static landing page for the sale of the grow-shop.com domain.
Extends root claude.md. Rules here are grow-shop-landing-specific only.

---

## What this project is

- **Type**: Single-file static landing page (pure HTML/CSS/JS, no framework)
- **Purpose**: Sell the domain grow-shop.com — present value, capture offers via form
- **Audience**: Domain buyers, cannabis/hydroponics/cultivation businesses
- **Status**: Live at grow-shop.com

---

## Stack

- Single file: index.html (inline CSS + inline JS)
- No build step, no dependencies, no package.json
- Form submits to grow-shop-api: POST https://api.grow-shop.com/api/submit-offer
- Cloudflare Turnstile protects the form; its script is the only external one
- Deploy: Coolify, automatic. A merge to main goes live

---

## Structure inside index.html

- Hero: domain name + value proposition
- Why buy: key selling points (short .com, cannabis/hydro niche)
- Offer form: name, email, offer amount, message, Turnstile check → POST to grow-shop-api
- Footer: contact / serious inquiries note

---

## Rules

- Keep it as a single index.html. Do not split into multiple files.
- No frameworks, no npm, no build tools — ever. Pure HTML/CSS/JS only.
- The form endpoint is grow-shop-api POST /api/submit-offer.
  Required fields: name, email, turnstileToken. Optional: offer, message.
  Do not change field names without updating grow-shop-api accordingly.
- Design changes: keep it clean, professional, and conversion-focused.
  This is a domain sales page — trust and simplicity over flashy design.
- Any copy changes (price, contact info, domain description) are low-risk
  and can be done directly without a plan.
