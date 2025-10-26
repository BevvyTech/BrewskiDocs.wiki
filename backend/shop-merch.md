# Shop Merch & Experiences Discovery

## 1. Current Catalogue Capabilities
- **Storefront products** (`storefront_products`) wrap beers/multipacks today. They already support a manual source type but still expect brewing-first metadata.
- **Variants** live in `storefront_product_variants` and expose free-form `attributes` JSON, price minor units, optional SKU, and a pointer to either a container or multipack.
- **Inventory** is managed through `storefront_inventory` / `storefront_inventory_events` with tracking modes (`manual`, `external`, `infinite`).
- **Public APIs** (`GET /public/teams/:identifier/products` and detail) return products with variants but do not provide category groupings or structured option metadata.
- **Admin tooling** surfaces storefront approvals/settings but lacks a dedicated merch catalogue creator—manual SKUs are currently seeded via scripts.
- **Orders** reference beers or multipacks; `order_items` do not yet reference storefront variants or store option selections.

### Gap Summary
- No first-class categories or navigation metadata for merch.
- Variant attributes are unstructured JSON, making it hard to power size/colour selectors in Admin/Shop.
- Physical vs. digital/service fulfilment is not distinguished.
- Orders cannot yet attach to storefront variants, so fulfilment/back-office reporting would lose detail.

## 2. Touchpoints & Dependencies
- **Docs/system-overview.md** – Storefront commerce is already enumerated; any merch expansion must update this section and related diagrams.
- **Internal/marketplace.md** – Provides marketplace roadmap; merch catalogue should dovetail with planned discount, cart, and checkout work.
- **Shop frontend** – Relies on `/public/teams/:identifier/products` for product listings and data hydration; new category/variant metadata will drive navigation and add-to-cart flows.
- **Admin** – Needs CRUD for categories, products, variants, assets, inventory, and fulfilment rules. Localisation (en/de/es/fr/cs) remains mandatory.
- **Orders** – `POST /orders` / `/orders/:id/items` must accept variant references; fulfilment updates (shipping, voucher delivery) will require UI and workflow adjustments.
- **Storefront brewery profile** – Introduce a brewery details page showing the team logo (entry point from the home breweries carousel), descriptive copy, and horizontal carousels for Beers, Digital items, and Merch (rendered in that order when inventory exists). Requires a new narrative field in Admin settings and shop routing updates.

## 3. Recommended Domain Additions
1. **Category model**
   - `product_categories` scoped per team with slug, name, description, sort order, visibility flag, and optional parent for nesting.
   - Seed defaults with two top-level Admin groupings: **Merch** (physical apparel/barware) and **Digital items** (tickets, vouchers, experience passes). Both lists can draw from the same catalogue tables but surface as separate views in Admin.
   - Allow breweries to add subcategories beneath each default (e.g. Merch → Clothing, Headwear; Digital items → Festival Tickets, Gift Experiences).
2. **Unified product table**
   - Promote `storefront_products` into a catalogue hub with fields for `category_id`, `product_type` (`beer`, `merch`, `experience`), and `fulfilment_type` (`physical`, `digital`, `service`).
   - Prices continue to use the brewery shop’s configured currency from team settings (`teams.currencySymbol` / storefront config); no per-product currency overrides.
   - Store merchandising copy blocks (materials, care instructions, redemption notes) separately so Shop/Admin can map them into dedicated UI slots.
3. **Structured variant options**
   - Model option definitions (e.g. `size`, `colour`, `fit`, `event-date`) per product and map to variants via join tables.
   - Keep `attributes` JSON for backward compatibility but populate it from the structured option sets so existing API consumers keep working.
   - Require SKUs for physical variants; allow optional SKU for digital-only vouchers.
4. **Brewery storefront profile**
   - Extend team/shop settings with a lightweight WYSIWYG description field (bold, italics, bullet list only) surfaced on the new brewery detail page in the storefront.
   - Brewery detail layout: hero logo (linked from home page carousel taps), descriptive copy, then horizontally scrollable carousels in order—Beers (latest releases), Digital items, Merch—each shown only when stocked items exist.
   - Expose published Merch and Digital item lists on the brewery profile page and as “quick view” carousels on beer detail pages (displayed only when inventory exists).
5. **Product detail surfaces**
   - Provide dedicated detail pages for Merch and Digital items, including variant selectors, pricing, stock availability, validity windows, and “Add to basket” controls.
   - Ensure detail pages reuse the existing storefront product schema so cart actions respect mixed baskets (beer + merch + digital).
6. **Digital fulfilment payloads**
   - Add JSONB columns for voucher/ticket specifics (event datetime, seat block, redemption URL, terms). Consider a `ticket_templates` helper if breweries need reusable layouts.
   - Persist validity windows for every digital item: tickets use absolute `valid_from` / `valid_until` (or an explicit duration); vouchers store a relative `valid_for_days` counted from the purchase timestamp, defaulting to indefinite when omitted.
7. **Order linkage**
   - Extend `order_items` with `storefront_product_variant_id` (nullable) and store a denormalised snapshot `{ productTitle, variantSku, options: { size: 'L', colour: 'Black' } }`.
   - For experiences, capture attendee information or redemption email collected at checkout in a dedicated payload column.
8. **Stock tracking**
   - Enforce inventory tracking per variant across both Merch and Digital items. Variants need `stock_policy` (finite, unlimited) and `available_units`.
   - Tickets/experience slots should decrement inventory the same way as physical goods unless flagged as `unlimited`. Support per-option limits (e.g. “Friday session” vs “Saturday session”) and align validity windows with the variant’s date/time span.
9. **Asset library**
   - Allow multiple media slots per product (hero, gallery, spec sheet) to support lifestyle/packaging imagery beyond beer badges.

## 4. Variant & Fulfilment Patterns (Industry Reference)
- **Clothing** – Commonly exposes nested options (size + colour + gender/fit). Shopify, BigCommerce, and CommerceTools all model this as option definitions plus variant combinations; we should mirror that so CSV imports/export align with industry tools.
- **Hard goods (beermats, bar runners)** – Typically single-variant or light option sets (material, dimensions). Weight & parcel dimensions should be captured to support shipping rate engines.
- **Gift vouchers** – Often treated as digital products with either open amount (custom price) or fixed denominations; EU/UK VAT rules distinguish between single-purpose vs multi-purpose vouchers. Tracking redemption codes and expiry is essential.
- **Tickets/experiences** – Need inventory by event date/time, attendee name capture, barcode/QR generation for validation, and automatic reminders. Competitors (Eventbrite, Shopify POS Tickets) reserve seat counts per occurrence.
- **Unlimited experiences** – Some experiences run on-demand; provide an explicit “unlimited stock” flag so Admin can bypass depletion while still tracking bookings.
- **Digital validity** – Every ticket or voucher requires explicit timing rules so redemption checks stay consistent (tickets: absolute start/end or duration; vouchers: `valid_for_days` from purchase, indefinite when empty).
- **Bundles** – Consider future support for merch bundles (t-shirt + ticket) by modelling bundle SKUs that reference child variants; keep this in scope for a later phase.

## 5. Compliance & Operations Notes (UK/EU Focus)
- **VAT handling**
  - Physical merch typically charges standard VAT; digital vouchers may defer VAT until redemption if classified as multi-purpose.
  - Tickets for cultural events can attract reduced rates—support per-product tax codes instead of inheriting beer defaults.
  - Capture the tax treatment on each variant to feed invoices and Making Tax Digital exports.
- **Consumer rights**
  - Digital goods must be delivered immediately after purchase with confirmation email; provide mechanisms to resend or revoke codes.
  - Physical goods require clear shipping timelines and return policies surfaced in checkout.
  - Gift vouchers in the UK must remain valid for the advertised period; store expiry dates and block redemption after expiry while preserving audit trails.
- **Accessibility**
  - Ensure colour selection components provide text labels (e.g. “Colour: Black”) for screen readers; avoid colour-only indicators.
- **Data privacy**
  - Tickets capturing attendee details should align with GDPR (purpose limitation and data retention). Document retention windows in the ops playbook.
- **Fraud & abuse**
  - Rate-limit voucher generation and ticket downloads; flag unusual redemption patterns in ops dashboards.

## 6. Suggested Next Actions
1. **Schema design workshop** – Finalise catalogue ERD, especially structured option tables and fulfilment metadata, then draft migrations.
2. **API contract draft** – Sketch admin/public endpoints for categories, products, variants, and voucher/ticket delivery. Confirm pagination, filtering, and access-control coverage.
3. **Admin UX wireframes** – Map category tree management, variant matrix editing, inventory toggles, and digital fulfilment panels (voucher code generation, ticket scheduling).
4. **Shop IA update** – Plan navigation surfacing (e.g. `/store/clothing`, `/store/barware`, `/store/experiences`) and variant selectors consistent with accessibility guidance.
5. **Legal/tax consultation** – Validate VAT rules for vouchers/tickets and confirm any licensing implications for shipping branded merchandise internationally.
6. **Fulfilment experiments** – Prototype digital delivery (email templating, PDF ticket export) and physical shipping rate overrides to de-risk later phases.

## 7. Open Questions
- Should brewed beers be auto-synced into the new catalogue, or should breweries opt-in per product?
- Do vouchers require unique codes per sale or can they reuse a shared redemption code with balance tracking?
- Will ticketed events integrate with external venues (necessitating webhook callbacks) or stay in-platform?
- How do we treat mixed baskets containing alcohol and merch if age verification is required?
- Are there marketplace-level category taxonomies we must align with (e.g. GS1, Google Merchant Center) for future integrations?

Document owner: Platform team – update after schema decisions or when new fulfilment rules ship.
