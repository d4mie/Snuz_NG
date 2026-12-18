# snuz.ng

Source for [snuz.ng](https://snuz.ng), a static site with an online shop. It is published to GitHub Pages by GitHub Actions.

## What's in the site

- Informational pages: home, who we are, strategy, our brands, our impact, investors, news, careers, articles and contact.
- A shop (`shop.html`) with a cart (`cart.html`) and checkout (`checkout.html`) that uses Paystack. Payment setup and verification run through `api/paystack`.
- A shipping calculator and a flavour finder.
- A product admin page (`admin.html`) for stock.
- Shop data and settings are backed by Supabase.

## Stack

Plain HTML, CSS and JavaScript, deployed as a static site on GitHub Pages with the custom domain `snuz.ng`.

## Run locally

```bash
npm start
```

Then open [http://localhost:5173](http://localhost:5173).

For local development, copy `shop-config.local.example.js` to `shop-config.local.js` and fill in your own keys. Keep keys out of git: the live deploy injects them from GitHub Actions secrets (`GOOGLE_MAPS_API_KEY`, `PAYSTACK_PUBLIC_KEY`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `ADMIN_PASSWORD`).
