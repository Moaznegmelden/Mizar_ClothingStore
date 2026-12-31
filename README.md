# MIZAR

A streetwear store for the Egyptian market. The front end is hand-written HTML, CSS and JavaScript. Shopify runs everything behind it: products, stock, orders and checkout. It is deployed on Cloudflare Workers as static files.

The idea was to get the look of a brand site (black stage, one blue accent, clothes hanging on a rail) with the back office of a normal Shopify store. Adding a product in Shopify is all it takes to put it on the site.

## Tech stack

| Layer | What is used |
|---|---|
| Language | JavaScript (ES2020, async/await, no TypeScript, no framework, no bundler), HTML5, CSS3 |
| Styling | Plain CSS with custom properties, CSS Grid and Flexbox, `clip-path`, `env(safe-area-inset-*)`, media queries including `prefers-reduced-motion` |
| Graphics and motion | Inline SVG (logo paths, drawn garments, the intro), the Web Animations API, CSS transitions |
| Browser APIs | Pointer Events (drag and swipe), `localStorage` (cart), `sessionStorage` (intro once per visit), `matchMedia`, hash routing with `hashchange` |
| Commerce backend | Shopify, through the Storefront API (GraphQL, API version 2026-07) |
| Hosting | Cloudflare Workers with static assets, configured in `wrangler.jsonc` |
| Fonts | Anton for display, Inter for text, loaded from Google Fonts |
| Source control | Git and GitHub, one commit per change |

The brand files (logos, social templates, packaging, icons) were generated with Python, Playwright and ffmpeg. Those scripts are not part of this repo. Only the web assets are.

## What a visitor sees

### The rack

Pieces hang on a rail. The active one steps forward, the ones beside it shrink and blur. You move with arrows, swipe, drag, keyboard arrows or a trackpad. A blue line glows under the piece in focus. Nothing looks like the usual grid of product cards.

### Sections

Drop 01, Men, Women and Archive. Women and Men get category chips (Hoodies, Jackets, T-shirts and so on) built from whatever product types exist in the store. Switching sections draws a blue line under the header, wipes the title in and lifts the rack into place. It takes about half a second.

### The piece page

Color swatches, sizes, a size guide, details, and "wear it with" suggestions. Sold-out sizes are struck through. When 3 or fewer are left in a size it says so. A whole piece with 3 or fewer left gets a "Last pieces" badge. On phones the order button sticks to the bottom of the screen.

### Checkout

A short form made for Egypt: full name, mobile number (checked against Egyptian number formats), governorate from the list of all 27, city, address and a note for the courier. Payment is cash on delivery. The cart survives a page reload.

### Opening animation

Covered in its own section below.

## The opening animation

When someone lands on the site, a short film plays on top of it while the store loads underneath.

1. A point of light stretches into the blue line.
2. A soft beam sweeps across and the letters appear behind it.
3. The four-point star pops with a flash.
4. The camera dives into the star, and the site opens through it.
5. The header logo wipes in at its final size and position.

Two versions exist, and the site picks one before the first paint:

| Visitor | Version | Length |
|---|---|---|
| Direct link or Google | Full | about 3.7 s |
| Instagram, Facebook, TikTok, Snapchat or X, any link with a tracking parameter (`utm_*`, `fbclid`, `gclid`, `ttclid`, `igshid` and others), or a link to one specific piece | Short | about 1.8 s |

It plays once per visit. A tap, click, Esc, Enter or Space skips it. Browsers set to reduce motion never see it. If anything fails, a 9 second timer removes it so the visitor can never be stuck behind it.

It is built from one SVG and the Web Animations API, with no animation library. The logo outlines are the real wordmark converted to paths, so the animation matches the brand files exactly.

One real problem came up. On a first version the intro stuttered. Measuring frame times in headless Chromium showed a stall of about 700 ms, caused by large SVG blur filters and a blended grain layer that repainted the whole page every frame. The glows are now radial gradients and the grain has no blend mode. The longest stall in the same test fell to about 67 ms, with roughly 60% more frames drawn on desktop. These numbers come from software rendering, so a real phone will differ, but the direction held.

## How it talks to Shopify

The site uses the Storefront API (GraphQL) with a public token, which is safe in a browser. There is no server of our own.

Products are read from Shopify and mapped like this:

| In Shopify | On the site |
|---|---|
| Product type | Category chip |
| Tag `men` or `women` | Audience section |
| Tag `drop-01`, `drop-02`... | The highest number is the current drop. Older ones go to Archive |
| Option named Color | Swatches. Known names get a matching color, others fall back to grey |
| Option named Size | Size buttons |
| Variant stock | Sold-out sizes, "only N left", "Last pieces" |
| Image attached to a color variant | The photo for that color |

When someone places an order the site creates a Shopify cart with their items, delivery details and a "Cash on delivery" attribute, then sends them to Shopify's own checkout page. Shopify creates the order. The site never stores customer details.

Fallbacks, so the page is never empty:

- If the Shopify request fails or times out after 9 seconds, the site shows a built-in sample catalog and the order form says nothing is sent.
- If the token has no inventory permission, stock falls back to available or not.
- If the address pre-fill is rejected, the cart is created with items only and the customer types the address at checkout.

## Running the store day to day

Nothing needs a code change.

- New piece: create the product in Shopify, set its type, add the tags `drop-01` and `men` or `women`, add Color and Size options, and upload a photo per color.
- New drop: tag the new pieces `drop-02`. It becomes the current drop and Drop 01 moves to Archive by itself.
- Stock, prices, sold-out and restocks: change them in Shopify and the site follows.
- Orders, customers and shipping: all in the Shopify admin.
- Business settings that are not in Shopify (currency, trust line, shipping rule, free-shipping threshold) sit together in one `CONFIG` block at the top of the script.

## Why it is different from a typical clothing site

### Look

Most small clothing stores use a theme and end up with the same product grid. This one has its own rack, its own intro and its own identity: black, white and one blue, used in roughly 60/30/10. Blue only appears on actions and on the light under the piece.

### Cash on delivery as the normal path

The form, the number validation, the governorate list and the wording are written for Egyptian customers, not translated from a template.

### Garments drawn in code

Until real photos exist, every piece is drawn as an SVG garment on a hanger (hoodie, jacket, sweatshirt, tee, pants, cap) in the color the visitor picks, with the brand printed on it. The store looked finished before a single photo was taken. When a product gets photos, they replace the drawing automatically, one photo per color. The back view button disappears for pieces that only have a front photo.

### How real the photos look

The first photos are cutouts of ordinary product shots with the background removed, so the piece floats on the black stage. They read as real clothes, not renders: you can see the knit of the sweatshirt, the printed tape down the sleeves, the ribbing of the corduroy and the metal zipper. The wooden hanger stays in the picture, which fits the rack idea, because the piece looks like it is hanging there. They are still first-pass cutouts. A few edges carry a faint dark fringe and one frame has a stray hand at its border. Each one needs a cleaner mask before launch.

### Easy to run

The owner works only in Shopify. The site rebuilds its categories, drops and archive from tags and product types.

### Small and fast to deploy

One HTML file with no framework, no build step and no dependencies to keep updated. Static hosting means no servers to look after.

### The first screen depends on who arrived

Someone who clicked an ad gets 1.8 seconds, not 3.7.

## Skills this project shows

- Front end without a framework: state, routing by hash (including deep links to a piece), event delegation, drag and swipe handling.
- SVG and the Web Animations API, including a scale animation that opens through a star-shaped hole.
- Headless commerce: Storefront GraphQL, pagination, cart creation, buyer identity, graceful fallbacks.
- Performance work driven by measurement, not guessing.
- Accessibility: keyboard use, focus outlines, dialog roles, live regions, safe-area insets on phones, `prefers-reduced-motion`.
- Deployment on Cloudflare Workers static assets, and Git as the way every change reaches production.
- Brand work done as engineering: logo geometry from the font outlines, a color system with measured contrast, favicons, app icons, a web manifest and share images.

## Project layout

```
public/
  index.html            the whole site: styles, markup, script
  products/             first product photo cutouts
  favicon.ico, favicon.svg, apple-touch-icon.png
  icons/                192, 512 and maskable app icons
  site.webmanifest
  og-image-1200x630.png, twitter-card-1200x600.png
wrangler.jsonc          Cloudflare Workers config (name: mizar)
```

## Run it locally

```
python3 -m http.server 8080 -d public
```

Then open http://localhost:8080. Without a reachable Shopify store it shows the sample catalog.

## Deploy

The Cloudflare Worker `mizar` is connected to this repo, so a push to `main` builds and deploys it. By hand: `npx wrangler deploy`.

## Where it stands

Working: the rack, piece pages, cart, Egyptian checkout through Shopify, the intro, section transitions, drops and archive, real photos for two pieces (a crew sweatshirt in three colors and a hooded jacket).

Not done yet:

- Shipping fees, free-shipping rule and discount codes (the store is built to take them from Shopify when they exist).
- Shipping, returns, privacy and terms pages.
- The "tell me when it is back" form only shows a message. It does not save the number yet.
- Meta Pixel and GA4. The site already fires events (view, add to cart, checkout) that a pixel can listen to.
- Back photos for the real pieces.
- A custom domain.
- The sample catalog fallback should be switched off at launch (`sampleFallback` in `CONFIG`).
- Shopify's default Online Store theme is still live at the store's `myshopify.com` address. It should be password-protected.

## Brand

MIZAR is the name of a star in the Big Dipper. The logo is a white wordmark, a blue glowing line and a four-point star sitting on the line. Colors: Night `#0A0A0A`, Bone `#F5F5F2`, Mizar Blue `#2442FF`. Fonts: Anton for display, Inter for text.
