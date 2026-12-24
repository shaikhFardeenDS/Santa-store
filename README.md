# Santa Store

A vintage editorial holiday storefront featuring Christmas trees, ornaments, and curated festive gifts with Rupee (`₹`) pricing, interactive antigravity snowfall, a workshop dashboard sidebar, product detail views, and a postal checkout ledger.

## The Problem
- Generic holiday e-commerce templates often feel cluttered, lack local relevance (USD-only pricing and Western-only gift catalogs), and drop cart state or break across pages without a heavy framework or backend.
- Static design exports look polished on desktop only, lack interactive browsing (filtering, search, product details, and live cart math), and rarely feel memorable or festive.

## What We Solved
- **Curated Storefront for Indian & Global Shoppers:** Converted all pricing to Indian Rupees (`₹`) with `en-IN` formatting, a `₹12,000` complimentary shipping tracker, and added artisanal Indian festive gifts (*Darjeeling Chai & Brass Kettle*, *Jaipur Block-Print Stocking & Throw*, and *Kashmiri Walnut Spice & Nutcracker Box*) with studio photography.
- **Zero-Backend End-to-End Flow:** Wired `index.html`, `product.html`, and `checkout.html` with `localStorage` persistence so cart items, quantities, gift notes, and dispatch postage (`₹0` standard / `₹1,990` express) stay synced through checkout confirmation.
- **Workshop Dashboard & Discovery:** Added a responsive left sidebar (`#left-sidebar`) with live bag stats, navigation links, and instant collection filters (`Indian Artisans`, `On Sale`, `In Stock Only`) alongside category tabs and live search.
- **Tactile Festive Polish Without Bloat:** Built with pure HTML, Tailwind CDN, vintage serif typography (`Playfair Display` + `EB Garamond`), staggered CSS `pageEnter` motion, an animated Santa sleigh in the hero frame, and a `pointer-events-none` antigravity snowfall canvas that reacts to cursor movement without blocking clicks.

## How to Open & Run

### Option 1: Clone and Run Locally
```bash
git clone https://github.com/shaikhFardeenDS/Santa-store.git
cd Santa-store
python -m http.server 8000
```
Then open **http://localhost:8000/** in your browser.

*(Alternatively, open the folder in VS Code and click **Go Live** with the Live Server extension, or open `index.html` directly in a browser.)*

### Option 2: Host Live with GitHub Pages
1. Open **https://github.com/shaikhFardeenDS/Santa-store** → **Settings** → **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** / **`(root)`**, and click **Save**.
3. Your live site will be available at `https://shaikhfardeends.github.io/Santa-store/`.

## Project Files
- `index.html` — Storefront, left Workshop Dashboard sidebar, category/collection filters, interactive snowfall, and slide-over bag drawer.
- `product.html` — Product detail page with description, specifications, quantity selector, and `Buy Now`.
- `checkout.html` — Postal Dispatch & Checkout ledger synced via `localStorage`.
- `images/` — Hero and product photography/illustrations.
