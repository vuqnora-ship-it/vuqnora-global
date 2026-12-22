VUQNORA GLOBAL — PRODUCTS MANAGEMENT UPDATE

This package adds Products / Add Product management to the existing admin page while preserving the storefront and existing orders workflow.

Features:
- Admin: Customer Orders and Products / Add Product tabs.
- Add product with name, price, description, image, and per-size stock quantities.
- Existing products: edit price, stock quantity, and active/inactive visibility.
- Product images upload to the existing public Supabase Storage bucket named exactly: product image.
- Storefront reads product sizes, available stock, active status, and image URL from Supabase.
- Existing COD order flow and submit_cod_order RPC are retained in index.html.

No existing product, order, or stock rows are intentionally changed by this package.

Target Cloudflare Worker: crimson-morning-9020.vuqnora.workers.dev
See README_DEPLOYMENT.txt for the deployment procedure and full-asset replacement warning.
