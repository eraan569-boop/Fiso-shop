# Fiso Store

Responsive React + Vite e-commerce demo with Tailwind CSS, Framer Motion, liquid-glass styling, BDT pricing, and browser-local persistence.

## Run locally
1. Install Node.js 20+.
2. In this folder run `npm install`
3. Run `npm run dev`
4. Open the local URL printed by Vite.

## Demo roles
Choose Customer or Admin / Seller on the first screen. Seller mode exposes the center + product studio.

## Included
- Responsive desktop and mobile storefront
- Customer/admin demo role selection
- Product search, categories, wishlist, cart, demo order history
- Seller product form with up to 12 image uploads, descriptions, specs, and local persistence
- Product detail gallery and image zoom
- Simulated customer-to-seller chat with quick replies and delayed auto-response
- Liquid-glass navigation, animated panels, and mobile bottom navigation
- Reference screenshots in `public/references/`

## Notes
This is a front-end demo. Login, chat, and checkout are not connected to a backend, payment gateway, shipping service, or real-time messaging provider. `localStorage` is browser/device-specific. Uploaded product images are stored as Data URLs in localStorage, so very large uploads may exceed browser storage limits.

The supplied screenshots are included as visual references. The code fragments visible inside them are partial examples, not complete source files; the app implements equivalent UI patterns in React/CSS.
