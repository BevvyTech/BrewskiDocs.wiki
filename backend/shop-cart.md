# Shop Cart & Customer Authentication

## Overview
- **Endpoint Group**: Public storefront carts & customer auth
- **Purpose**: Allow logged-in consumers to manage a cart per brewery storefront, supporting product variants and JWT-based sessions.
- **Availability**: Public APIs guarded by the “public” JWT audience; only accessible to authenticated storefront clients.

## Endpoints
| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/public/auth/register` | Register a consumer for a specific team (email/password). |
| `POST` | `/public/auth/login` | Authenticate a consumer using email/password. |
| `POST` | `/public/auth/refresh` | Rotate refresh tokens and issue a new access token. |
| `POST` | `/public/auth/logout` | Revoke a refresh token. |
| `GET` | `/public/teams/:identifier/cart` | Fetch (or lazily create) the consumer’s active cart. |
| `POST` | `/public/teams/:identifier/cart/items` | Add/update a variant within the cart. |
| `PATCH` | `/public/teams/:identifier/cart/items/:itemId` | Adjust quantity or swap the variant for an existing line. |
| `DELETE` | `/public/teams/:identifier/cart/items/:itemId` | Remove an item from the cart. |
| `GET` | `/public/teams/:identifier/products` | Fetch published storefront products with active variants. |
| `GET` | `/public/teams/:identifier/products/:slug` | Fetch a single published product (with variants). |
| `GET` | `/public/beers/latest` | Convenience listing of recently packaged beers (supports `limit` and `packaging_group`). |

`identifier` accepts either the team UUID or public slug. All cart routes require an `Authorization: Bearer <token>` header containing a “public” audience JWT.

## Payloads

### Registration
```jsonc
POST /public/auth/register
{
  "teamIdentifier": "lantern-brewery",
  "email": "jordan@example.com",
  "password": "Passw0rd!",
  "name": "Jordan Black",
  "marketingOptIn": true
}
```
- Creates (or reuses) a `clients` row with `login_enabled=true`, `login_email`, hashed password, and `is_individual=true`.
- Response mirrors the backend auth shape:
```jsonc
{
  "client": {
    "id": "...",
    "teamId": "...",
    "name": "Jordan Black",
    "email": "jordan@example.com"
  },
  "token": {
    "accessToken": "...",
    "tokenType": "Bearer",
    "expiresAt": "2025-06-01T12:00:00.000Z"
  },
  "refresh": {
    "refreshToken": "...",
    "expiresAt": "2025-06-15T12:00:00.000Z"
  }
}
```

### Add Item
```jsonc
POST /public/teams/lantern-brewery/cart/items
{
  "variantId": "1c00bce6-44e7-45c8-8f5f-4a7c33a3f14d",
  "quantity": 2,
  "replaceQuantity": false
}
```
- `variantId` must reference an active `storefront_product_variants` row belonging to the team and tied to a published product.
- `replaceQuantity=true` overwrites the line quantity instead of incrementing.
- Response returns the recomputed cart totals and snapshot metadata captured at add-time.

### Update Item
```jsonc
PATCH /public/teams/lantern-brewery/cart/items/95f0...
{
  "quantity": 6,
  "variantId": "3e5c..." // optional swap
}
```
- Quantity `0` triggers a delete. When `variantId` is supplied, the snapshot/price is refreshed from the new variant before totals are recalculated.

### Cart Response Shape
```jsonc
{
  "cart": {
    "id": "cart-123",
    "teamId": "team-1",
    "clientId": "client-9",
    "status": "active",
    "currency": "GBP",
    "subtotalMinor": 1500,
    "taxTotalMinor": 200,
    "totalMinor": 1700,
    "items": [
      {
        "id": "item-1",
        "variantId": "variant-1",
        "quantity": 2,
        "unitPriceMinor": 500,
        "unitTaxRateBps": 2000,
        "lineTotalMinor": 1000,
        "snapshot": {
          "variantId": "variant-1",
          "sku": "440-can",
          "product": {
            "id": "product-1",
            "title": "Lantern IPA",
            "slug": "lantern-ipa",
            "subtitle": "440 ml can"
          }
        }
      }
    ]
  }
}
```

## Authentication
- Access tokens for customers reuse the platform JWT secret but set `aud = "public"` and include `teamId` claims. `publicAuthPlugin` rejects any token without that audience.
- Refresh tokens live in `storefront_refresh_tokens` and rotate on each `/public/auth/refresh` call (same TTL as backend refresh tokens).

## Data Model Changes
- `clients` table gains login fields (`is_individual`, `login_enabled`, `login_email`, `password_hash`, `last_login_at`, `marketing_opt_in`, `public_profile`).
- New enums `storefront_product_state` and `storefront_cart_status`.
- New tables:
  - `storefront_products` (per-team catalogue wrapper around beers/multipacks).
  - `storefront_product_variants` (price-bearing variants tied to containers/multipacks).
  - `storefront_carts` and `storefront_cart_items` (customer baskets).
  - `storefront_refresh_tokens` (public refresh token storage).

## Notes & Limits
- Currency currently defaults to `GBP`; extend once ISO codes arrive in `teams`.
- Only published products/active variants are exposed through `/public/teams/:identifier/products`.
- Inventory reservation is not yet implemented—cart totals are optimistic; downstream checkout should revalidate stock.
- All cart endpoints enforce team ownership by comparing the JWT `sub` (
client id) with the team resolved from the URL. A `403` is returned if they mismatch.

## Changelog
| Date | Author | Change |
| --- | --- | --- |
| 2025-05-31 | Agent | Added public customer auth and cart endpoints with variation support. |
- `GET /public/beers/latest?packaging_group=smallpack` restricts results to packaged cans/bottles (use `keg` or `cask` for draught-only views).
