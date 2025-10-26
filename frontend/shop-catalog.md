# Shop – Catalog

## Route
`/shop/catalog`

## Summary
- Lists merchandise, digital, and experience items from the storefront catalogue in a paginated data grid.
- Supports quick filters for product type and publication state plus full-text search across title and slug.
- Clicking a row opens the corresponding catalogue detail view.
- Relies on the catalog admin endpoints (`GET /catalog/products`) and respects the new commerce snapshot fields when the `shop.commerce-items.v1` feature flag is enabled.
