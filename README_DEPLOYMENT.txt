VUQNORA GLOBAL — CLOUDFLARE PRODUCTS MANAGEMENT DEPLOYMENT

TARGET: crimson-morning-9020.vuqnora.workers.dev
This is the confirmed live VUQNORA Worker. Do NOT deploy this package to delicate-sun-15ac or any other Worker.

PACKAGE CONTENTS
- index.html: existing storefront with Supabase product/size/stock loading, COD submit_cod_order flow, order feedback, and daily hero image rotation with bundled hero-model.jpg fallback.
- admin.html: existing admin orders view plus Products / Add Product section, per-size stock editing, visibility control, and image upload.
- assets/: fixed category images, hero fallback image, and bundled product fallback images.

DATABASE COMPATIBILITY
The required columns have already been added and verified in Supabase project tegzdeeacovipvnigegb:
- public.products.is_active boolean NOT NULL DEFAULT true
- public.products.image_url text NULL
No additional SQL migration is required for this package.
The existing products rows, orders, and stock were not modified by the migration.

IMPORTANT — FULL ASSET REPLACEMENT
Cloudflare's static-assets deployment replaces the complete deployed asset set. Upload the entire extracted package contents together. Do not upload only admin.html or only assets/.
Ensure index.html and admin.html are at the deployment root and assets/ is a sibling folder.

DEPLOYMENT STEPS
1. In Cloudflare Dashboard, open Workers & Pages.
2. Open the Worker named crimson-morning-9020.
3. Choose New deployment.
4. Upload the complete extracted folder contents (not the ZIP file itself if the dashboard asks for individual files/folders).
5. Confirm index.html, admin.html, and assets/ are all included at the root.
6. Review the target Worker name carefully, then click Deploy.
7. Verify both the homepage and /admin.html after deployment.

This package has been prepared for the confirmed live Worker, but it has NOT been deployed yet.
