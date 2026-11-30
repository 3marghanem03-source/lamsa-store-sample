# Lamsa Store (لمسة) — Sample Frontend

Client sample: Arabic (RTL) women's modest-wear store (abayas, hijabs, dresses). **Frontend only, no backend.**

## Structure
- `index.html` — the whole site in one file (inline CSS + JS). No build step; open it directly in a browser.
- Products are generated in JS from the `cats` and `names` arrays at the bottom of the file.
- Images: `hero.jpg` (client-provided) is the full-screen hero background; product/category images reuse it with CSS colour tints (loremflickr was down). Swap for real product photos later.
- No emojis anywhere on the page (user request); icons are inline SVG.
- Font: Tajawal (Google Fonts). Colors are CSS variables in `:root`.

## Features
- Navbar (category links, search/favourites/cart icons, mobile menu)
- Hero banner, category circles, product grid with filter tabs
- Clicking a category filters the products and scrolls down to them
- Add to cart increments the counter and shows a toast (no real cart)
- Offer banner, store perks, footer

## Status
- [x] First version built + committed locally (git, branch `main`)
- [x] Push to GitHub (`lamsa-store-sample`, public) + enable GitHub Pages
      → live URL: https://3marghanem03-source.github.io/lamsa-store-sample/
- [ ] User still needs to send the reference link → match the design to it
- [ ] Replace placeholder images with real client photos

## Rules
- Keep it simple: single-page frontend, no backend, everything in Arabic.
- Keep token usage low; make small targeted edits.
