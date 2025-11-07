# Shop – Catalog

## Route
`/shop/catalog`

## Summary
- Lists merchandise, digital, and experience items from the storefront catalogue in a paginated data grid.
- Product types are selected via the left navigation sub-menu (`Merchandise`, `Digital & experiences`, `Experiences`), while the page-level controls expose publication state filtering and full-text search across title and slug.
- Clicking a row opens the corresponding catalogue detail view.
- Relies on the catalog admin endpoints (`GET /catalog/products`) and respects the new commerce snapshot fields when the `shop.commerce-items.v1` feature flag is enabled.
