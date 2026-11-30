# Version History & Releases

This file tracks all milestones and releases. Every release is tagged in Git (e.g. 1.0.0 - 1.2.0), allowing instant rollback to any exact previous state at any time.

---

### How to Rollback to Any Version
To inspect or restore any version:
- **View all versions**: git tag -l
- **Inspect a version**: git checkout <version-tag>
- **Revert to a version**: git reset --hard <version-tag> && git push origin main --force

---

### Releases

#### [v1.2.0] - 2026-12-01
- **Standalone Central Master Product Catalog & Multi-Store Inspector Portal**:
  - Created completely isolated publisher portal (master_portal/index.html) with **zero trace, links, or buttons** in the merchant Super Inventory app.
  - Secured with Master Admin Passkey Gatekeeper (super_inventory_master_2026).
  - **Universal Master Catalog (De-duplicated)**: Consolidates all products scanned across all stores by barcode with zero redundancy, tracking store counts, product name, net weight, and verification status.
  - **Store-Wise Inventory Explorer**: View individual store godown inventories with real-time stock values, prices, net weights, and one-click CSV export.
  - **Direct Barcode Entry**: Form to introduce new master products directly into the database.
  - **Offline Catalog Export**: One-click JSON export ready for future offline client device synchronization.

#### [v1.1.1] - 2026-12-01
- **Removed Online Name Fetching**:
  - Completely eliminated the background process of querying external online databases (OpenFoodFacts / FMCG lookup) when scanning or entering a barcode in Add Product to Inventory.
  - Merchants retain full direct control over entering their exact custom product names without unwanted online overwriting or spinners.
- **Added Optional NET WEIGHT Field**:
  - Added a dedicated, clean, optional **NET WEIGHT** input field (#addProdNetWeight) in the Add Product to Inventory modal (e.g. 100g, 250g, 1kg, 500ml).
  - Seamlessly saved with the product and displayed in product listings and customer receipts.

#### [v1.1.0] - 2026-11-30
- **Persistent Billing Cart Across Navigation & Sessions**:
  - Saved active in-progress billing cart items to isolated merchant storage (ACTIVE_CART_KEY).
  - When merchant navigates to Add Product, Settings, or another screen, or closes/refreshes the app, or logs out and returns, the bill cart items remain intact and billing resumes smoothly.
  - Maintained screen scroll positions across screen transitions so the billing position is preserved.
- **Edit Profile Update Navigation**:
  - Redirects the user directly to the Store Side Dropdown Menu (where profile options, quick links, and store actions are displayed) immediately upon saving changes in Edit Profile.

#### [v1.0.9] - 2026-11-30
- **Suppress Mobile On-Screen Keyboard on Continuous Scanning Error**:
  - Removed accidental ocus() call on illingDirectBarcodeInput during 'PRODUCT NOT FOUND IN INVENTORY' event.
  - Added immediate active element blur (document.activeElement.blur()) on scan not found so mobile virtual keyboard never pops up and continuous barcode scanning remains completely unobstructed.

#### [v1.0.8] - 2026-11-30
- **Disable Browser Picture-in-Picture (PiP)**:
  - Eliminated browser's native Picture-in-Picture prompt/overlay completely from both the Create Bill camera and the Add Product modal scanner using disablePictureInPicture API, disablepictureinpicture attribute, and WebKit media controls suppression.
  - Centrally synchronized APP_VERSION = 'v1.0.8' across Settings and Drawer.

#### [v1.0.7] - 2026-11-30
- **Minimalist Camera Controls & Status Indicator**:
  - Removed bulky "Camera Active" text pill from the viewfinder.
  - Added a clean status dot in the top-left corner: **green dot** when camera is ON, **red dot** when camera is OFF.
  - Removed large clunky white borders around the zoom, flashlight, and camera on/off buttons for a sleek, borderless, semi-transparent backdrop aesthetic (g-black/40).

#### [v1.0.6] - 2026-11-30
- **Border Gap Separation**:
  - Added a clean border divider line and gap between the camera scanner card and the 'Type / scan barcode' input block to provide crisp visual separation.

#### [v1.0.5] - 2026-11-30
- **Real Version Number Display & Input Spacing**:
  - Replaced hardcoded dummy version in 'About Super Inventory' with the real release version (1.0.5).
  - Added visible app release version in Store Side Drawer footer.
  - Centrally managed APP_VERSION = 'v1.0.5' across web and Flutter apps.
  - Slid down the 'Type / scan barcode' input block with increased top margin (mt-4) to eliminate visual crowding.

#### [v1.0.4] - 2026-11-30
- **Camera Viewfinder Height Adjustment**:
  - Increased camera vertical height by 5% (from 137px to 144px) for slightly wider barcode scanning comfort in Create Bill.

#### [v1.0.3] - 2026-11-30
- **Compact Barcode Input**:
  - Reduced vertical height of 'Type / scan barcode' section by an additional 15% (py-1, w-6 h-6 icon badge, tight vertical alignment).

#### [v1.0.2] - 2026-11-30
- **Fix Barcode Input Overlap & Compact Search**:
  - Eliminated camera scanner overlap onto the barcode input field by providing clean spacing (mt-2.5).
  - Reduced vertical height of both the Barcode Input section and Store Inventory Search section by 15% (py-1.5, h-7 icons).

#### [v1.0.1] - 2026-11-30
- **Camera Corners & Viewfinder Rounding**:
  - Eliminated sharp black corners around the camera viewfinder in Create Bill.
  - Aligned inner video element, Html5Qrcode container, and outer card with matching smooth 24px rounded corners (ounded-[24px]).
  - Removed black container background mismatch and synchronized CSS order-radius: inherit.

#### [v1.0.0] - 2026-11-30
- **Baseline Release**:
  - Modal improvements (removed / Size, default qty = 1, Pieces default unit, bright stock text, suppressed mobile on-screen keyboard).
  - Create bill barcode scanner kept sticky and continuous scanning enabled on 'product not found' alert.
  - Top app bar vertical size reduced by 15%.
  - Scanner container vertical size reduced by 20% to 137px.
  - Baseline Git tag established.
