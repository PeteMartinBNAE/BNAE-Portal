# Retailer Catalog + Order Form (Sample)

This is a **no-backend** sample “mini portal” you can host for free.

## What’s included
- `index.html` — catalog + order cart in one page
- `products.json` — exported from your Excel file (item number, description, EAN/GTIN-13, stock, cost, SRP, pack size)
- `catalog_export.csv` — clean CSV export of the catalog
- `images/` — put product images here
- `assets/placeholder.svg` — displayed when an image is missing

## How image integration works (EAN → Image)
If you place images into `images/` with filenames matching the EAN, they will auto-load:

- `images/3296580370542.jpg`
- `images/0045557907563.jpg`

If an item has no EAN, it will show the placeholder.

### If your images are PNG
Just change the file extension in `products.json` to `.png` (or re-export with `.png`).

## How to run locally
Open `index.html` using a local web server (browsers block `fetch()` from local files).

**Windows** (PowerShell):
```bash
python -m http.server 8000
```
Then open: http://localhost:8000

## Free hosting options
- **GitHub Pages** (free static hosting)
- **Cloudflare Pages** (free static hosting)
- **SharePoint** (as a page asset, subject to your IT policy)

## Updating the catalog
Re-generate `products.json` from an updated Excel export, then replace the file.

---
Generated from: `Bandai - Toy Order Form - Jan 26.xlsx`
