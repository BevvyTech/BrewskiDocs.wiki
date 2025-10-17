# Shop Administration API

Endpoints under the `/shop` prefix expose management tools for the storefront/homepage experience. All routes require an authenticated bearer token. Unless otherwise noted, only super-user/support teams (platform admins) may call them. Error responses follow the global `{ "message": "..." }` convention.

> ℹ️ In addition to the private routes below, `/public/team-promotion` now surfaces the currently promoted team (see [Public Catalogue](./Public.md)).

## `POST /shop/:teamId/publish-beers`

Force every beer owned by the team to be visible on the public catalogue.

- **Auth**: Team owner or admin of `:teamId`.
- **Body**: none.
- **Response 200**:
  ```json
  { "updated": 17 }
  ```
  `updated` is the number of beers toggled to `showPublic=true`.
- **Errors**
  - `401` unauthenticated.
  - `403` caller is not an owner/admin for the target team.
  - `404` team missing.

## `GET /shop/teams/search`

Search teams when scheduling homepage promotions.

- **Auth**: Super-user or support team membership.
- **Query params**
  - `q` (string, required, ≥2 chars) – search term.
  - `limit` (1–25, default 10) – maximum matches.
- **Response 200**:
  ```json
  {
    "results": [
      {
        "id": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
        "name": "Lantern Brewery",
        "logoUrl": "https://assets.brewskiapp.com/logos/d43c046a.png",
        "publicSlug": "lantern-brewery"
      }
    ]
  }
  ```

## `GET /shop/homepage-promotions`

List all scheduled homepage promotions.

- **Auth**: Super-user or support team membership.
- **Response 200**:
  ```json
  {
    "promotions": [
      {
        "id": "c97c...",
        "teamId": "d43c...",
        "startsAt": "2025-04-01T08:00:00.000Z",
        "imageUrl": "https://assets.brewskiapp.com/promotions/lantern.png",
        "imageKey": "promotion-1738079482.jpg",
        "imageTitle": "Lantern rooftop pour",
        "imageDescription": "Hazy saison poured at sunset on the taproom roof.",
        "mainTitle": "Featured brewery",
        "mainDescription": "Lantern Brewery leads our spring showcase...",
        "textNeedsBackground": true,
        "textBackground": "dark",
        "textColor": "white",
        "isDefault": false,
        "createdAt": "2025-02-28T15:22:17.123Z",
        "updatedAt": "2025-02-28T15:22:17.123Z",
        "team": {
          "id": "d43c...",
          "name": "Lantern Brewery",
          "logoUrl": "https://assets.brewskiapp.com/logos/d43c.png",
          "publicSlug": "lantern-brewery"
        },
        "createdBy": {
          "id": "9c3b...",
          "name": "Sophie Brewer"
        }
      }
    ],
    "fallbackTeam": null
  }
  ```
  - `fallbackTeam` echoes the oldest team (id, name, slug, logo) when no promotions exist so the UI can highlight the default selection.
  - `isDefault` marks the platform fallback promotion; only one record may be default at any time.
  - `textBackground` returns one of `dark`, `darkdeep`, `light`, or `lightdeep` when a background overlay is required (`dark`/`light` = 15% alpha, `darkdeep`/`lightdeep` = 85% alpha).

## `POST /shop/homepage-promotions`

Create a new promotion.

- **Auth**: Super-user or support team membership.
- **Body**: `multipart/form-data` with fields:
  - `teamId` (UUID, required)
  - `startsAt` (ISO string or `YYYY-MM-DDTHH:mm`, required)
  - `image` (JPEG/PNG/WEBP file ≤5 MB, required)
  - `mainTitle` (optional string ≤160 chars – send an empty string to clear an existing value)
  - `mainDescription` (optional string – empty string clears the value)
  - `imageTitle` (optional string ≤160 chars – empty string clears)
  - `imageDescription` (optional string – empty string clears)
  - `textNeedsBackground` (optional boolean; defaults to `false`)
  - `textBackground` (optional string; accepts `dark`, `darkdeep`, `light`, or `lightdeep` when `textNeedsBackground` is enabled. `dark`/`light` map to 15% overlays, `darkdeep`/`lightdeep` to 85%.)
  - `textColor` (optional string; accepts `black`, `white`, or `rainbow`)
- **Response 201**: `{ "promotion": <object> }` (same shape as list endpoint).
- When the table has no default promotion, the first created record is automatically marked as default.
- **Errors**: `400` missing fields, `413` image too large, `415` unsupported media type, `404` team not found.

## `PATCH /shop/homepage-promotions/:id`

Update an existing promotion.

- **Auth**: Super-user or support team membership.
- **Body options**:
  - `multipart/form-data` (allows replacing the image and metadata).
  - JSON object containing any subset of `teamId`, `startsAt`, `mainTitle`, `mainDescription`, `imageTitle`, `imageDescription`, `textNeedsBackground`, `textBackground`, `textColor` (provide `""` to null a text field).
- **Response 200**: `{ "promotion": <object> }` (updated record).
- **Errors**: `400` no fields supplied, `404` promotion or team missing.

## `POST /shop/homepage-promotions/:id/default`

Promote a scheduled item to be the platform default (demoting any existing default).

- **Auth**: Super-user or support team membership.
- **Response 200**:
  ```json
  {
    "promotion": { "...": "..." },
    "demotedPromotionIds": ["a12f..."]
  }
  ```
  - `promotion` matches the list payload with `isDefault: true`.
  - `demotedPromotionIds` contains any promotions that were previously marked as default and are now cleared.
- **Errors**: `404` when the promotion is missing.

## `DELETE /shop/homepage-promotions/:id`

Remove a scheduled promotion (also deletes the stored image asset).

- **Auth**: Super-user or support team membership.
- **Response 204**: No content.
- **Errors**: `400` when attempting to delete the default promotion, `404` promotion missing.

## `GET /shop/homepage-promotions/current`

Fetch the promotion that should currently appear on the homepage. Primarily used by admin tooling.

- **Auth**: Super-user or support team membership.
- **Response 200**:
  ```json
  {
    "promotion": {
      "id": "c97c...",
      "teamId": "d43c...",
      "startsAt": "2025-04-01T08:00:00.000Z",
      "imageUrl": "https://assets.brewskiapp.com/promotions/lantern.png",
      "imageTitle": "Lantern rooftop pour",
      "imageDescription": "Hazy saison poured at sunset on the taproom roof.",
      "mainTitle": "Featured brewery",
      "mainDescription": "Lantern Brewery leads our spring showcase...",
      "textNeedsBackground": true,
      "textBackground": "dark",
      "textColor": "white",
      "isDefault": false,
      "team": { ... }
    }
  }
  ```
  - If no promotion is active or scheduled, the default promotion is returned (if one exists); otherwise `promotion` is `null`.
