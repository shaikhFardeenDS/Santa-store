# Santa Store

A vintage editorial holiday storefront featuring Christmas trees, ornaments, and curated festive gifts with Rupee (`₹`) pricing, interactive antigravity snowfall, a workshop dashboard sidebar, product detail views, and a postal checkout ledger.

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
