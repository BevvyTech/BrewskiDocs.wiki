---
id: api.beers
title: Beers
section: api
audience: [public]
tags: [api, beers, stock, images, generate, gallery]
endpoints: ["GET /beers", "GET /beers/stock", "GET /beers/:beerId", "PATCH /beers/:beerId", "POST /beers", "GET /beers/:beerId/image", "POST /beers/:beerId/image", "DELETE /beers/:beerId/image", "POST /beers/:beerId/image/generate", "GET /beers/:beerId/gallery", "POST /beers/:beerId/gallery", "PATCH /beers/:beerId/gallery/:imageId", "DELETE /beers/:beerId/gallery/:imageId"]
---

# Beers

## Summary

Public API reference for Beers. Covers GET /beers, GET /beers/stock, GET /beers/:beerId, PATCH /beers/:beerId.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/beers` | Paginated beers for a team with sorting. |
| `GET` | `/beers/stock` | List beers with packaged stock and container totals. |
| `GET` | `/beers/:beerId` | Fetch a single beer (auth, team scoped). |
| `PATCH` | `/beers/:beerId` | Update a beer definition. |
| `POST` | `/beers` | Create a new beer definition for a team. |
| `GET` | `/beers/:beerId/image` | Fetch stored badge artwork URLs. |
| `POST` | `/beers/:beerId/image` | Upload badge artwork manually. |
| `DELETE` | `/beers/:beerId/image` | Remove stored badge artwork. |
| `POST` | `/beers/:beerId/image/generate` | Generate badge artwork via AI. |
| `GET` | `/beers/:beerId/gallery` | List gallery images or return a summary count. |
| `POST` | `/beers/:beerId/gallery` | Upload a gallery image. |
| `PATCH` | `/beers/:beerId/gallery/:imageId` | Update gallery metadata or ordering. |
| `DELETE` | `/beers/:beerId/gallery/:imageId` | Remove a gallery image. |

## `GET /beers`
- **Query Parameters**:
  - `teamId` *(uuid, required)*
  - `sort` *(name \| createdAt \| updatedAt, default name)*
  - `direction` *(asc \| desc, default asc)*
  - `state` *(active \| inactive, optional)* — limits results to beers in a specific lifecycle state.
  - `page`, `pageSize` *(≤ 200)*
- **Response 200**:
  ```json
  {
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "page": 1,
    "pageSize": 25,
    "total": 1,
    "pages": 1,
    "sort": "name",
    "direction": "asc",
    "state": "active",
    "results": [
      {
        "id": "8f62...",
        "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
        "name": "Lantern Pale",
        "style": "Pale Ale",
        "description": "Bright, citrus-forward session ale",
        "targetAbv": 4.7,
        "allergens": ["gluten"],
        "defaultUnitPriceMinor": 5800,
        "state": "active",
        "createdAt": "2025-01-20T09:12:00.000Z",
        "updatedAt": "2025-01-22T14:04:00.000Z"
      }
    ]
  }
  ```
- **Errors**: 401 unauthorized, 403 when caller is not on the team.

## `GET /beers/stock`
- **Auth**: Bearer token. Caller must belong to the team that owns the beer stock.
- **Query Parameters**:
  - `teamId` *(uuid, required)*
  - `search` *(string, optional)* — partial match on beer name (case-insensitive).
  - `page` *(int ≥ 1, default 1)* and `pageSize` *(int ≥ 1, default 100, max 200)* — pagination controls for long inventories.
  - `includeEmpty` *(boolean, optional, default `false`)* — when `true`, include beers without any packaged stock.
- **Response 200**:
  ```json
  {
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "page": 1,
    "pageSize": 25,
    "total": 42,
    "pages": 2,
    "count": 25,
    "results": [
      {
        "beerId": "8f62...",
        "name": "Lantern Pale",
        "style": "Pale Ale",
        "state": "active",
        "badgeImageUrl": "https://cdn.brewskiapp.com/teams/.../beer.png",
        "badgeIconUrl": "https://cdn.brewskiapp.com/teams/.../beer-icon.png",
        "colorHex": "#F5A623",
        "inventoryMode": "managed",
        "lastBatchDate": "2025-01-12T00:00:00.000Z",
        "totalQuantity": 42,
        "availableQuantity": 12,
        "containers": [
          {
            "containerId": "4fb3...",
            "name": "30 L Keg",
            "containerType": "keg",
            "volumeMl": 30000,
            "availableQuantity": 12,
            "totalQuantity": 12
          },
          {
            "containerId": "c6d9...",
            "name": "440 ml Can",
            "containerType": "can",
            "volumeMl": 440,
            "availableQuantity": 30,
            "totalQuantity": 30
          }
        ]
      }
    ]
  }
  ```
- **Notes**:
  - By default only beers with a positive `totalQuantity` are returned; pass `includeEmpty=true` to include zero-stock beers.
  - Container summaries roll up all packaged lots per container; `availableQuantity` matches `totalQuantity` until allocation workflows launch.
  - Results are sorted alphabetically by beer name and trimmed by `pageSize`.
  - `count` reflects the number of entries in the current page; rely on `total`/`pages` for aggregate counts.

## `GET /beers/:beerId`
- **Auth**: Bearer token. Caller must belong to the beer’s team.  
- **Response 200**:
  ```json
  {
    "beer": {
      "id": "8f62...",
      "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
      "name": "Lantern Pale",
      "style": "Pale Ale",
      "description": "Bright, citrus-forward session ale",
      "targetAbv": 4.7,
      "targetBbeDays": { "keg": 180, "cask": 120 },
      "inventoryMode": "managed",
      "state": "active",
      "badgeImageUrl": "https://cdn.../badge.png",
      "badgeIconUrl": "https://cdn.../badge-icon.png",
      "showPublic": true,
      "createdAt": "2025-01-20T09:12:00.000Z",
      "updatedAt": "2025-02-14T11:04:00.000Z",
      "brewwIntegration": {
        "externalBeerId": "101",
        "externalBeerName": "Lantern Pale 30L Keg",
        "externalContainerId": "5001",
        "externalContainerName": "30 L Keg",
        "metadata": {
          "code": "LAN-30K",
          "containerType": "keg"
        },
        "createdAt": "2025-02-14T10:12:00.000Z",
        "updatedAt": "2025-02-14T10:12:00.000Z"
      },
      "integrations": [
        {
          "integration": "breww",
          "externalBeerId": "101",
          "externalContainerId": "5001",
          "externalContainerName": "30 L Keg",
          "metadata": {
            "code": "LAN-30K",
            "containerType": "keg"
          },
          "createdAt": "2025-02-14T10:12:00.000Z",
          "updatedAt": "2025-02-14T10:12:00.000Z"
        }
      ]
    }
  }
  ```
  - `brewwIntegration` — shortcut to the active Breww link (or `null` when no mapping exists). Stores the product id, human label, linked container identifier, and optional metadata such as Breww product code or container type.
  - `integrations` — array of all integration links for future providers. Each entry includes `integration`, external identifiers, optional container name, metadata JSON, and timestamps.
- **Errors**: 401 unauthorized, 403 when caller is not on the team, 404 when beer missing.

## `PATCH /beers/:beerId`
- **Auth**: Bearer token. Caller must belong to the beer’s team.
- **Body**: Partial payload from `POST /beers`; at least one field is required. Payload can update metadata (name, style, description), badge URLs, inventory flags, allergens, or public visibility.
- **Behaviour**:
  - Fields are normalised (trimmed strings, empty strings convert to `null` where relevant).
  - When badge URLs change, previous icon/image URLs are nulled to keep records consistent.
  - Activity log entry `beer.updated` is recorded with the set of changed fields.
- **Errors**: 400 when no fields supplied, 401, 403 (non-member), 404 (beer missing).

## `POST /beers`
- **Auth**: Bearer token. Caller must be owner/admin or delegated brewer (team membership).  
- **Body**:
  ```json
  {
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "name": "Lantern Pale",
    "style": "Pale Ale",
    "description": "Bright, citrus-forward session ale",
    "targetAbv": 4.7,
    "allergens": ["gluten"],
    "defaultUnitPriceMinor": 5800,
    "targetBbeDays": {
      "keg": 180,
      "cask": 120,
      "can": 120,
      "bottle": 150
    }
  }
```
- **Response 201**: `{ "beer": { ... } }` with timestamps and generated ID.  
- **Errors**: 400 validation (duplicate name, invalid allergens), 401 unauthorized, 403 when caller is not on the team.

## `GET /beers/:beerId/image`
- **Auth**: Bearer token scoped to the beer’s team.
- **Response 200**: `{ "badgeImageUrl": "...", "badgeIconUrl": "..." }` when artwork exists.
- **Errors**: 401, 403, `404` if the beer or badge image is missing.

## `POST /beers/:beerId/image`
- **Auth**: Bearer token (team member).
- **Request**: Multipart upload (`file`) constrained to PNG, JPG, or WebP up to 3.5 MB. The route generates both original and 100 px icon variants.
- **Behaviour**:
  - Validates MIME type with both declared and detected values; rejects mismatches with `415`.
  - Replaces previous badge files and deletes their stored blobs.
  - Persists `badgeImageUrl`/`badgeIconUrl` and logs `beer.badge.updated`.
- **Response 200**: `{ "badgeImageUrl": "...", "badgeIconUrl": "..." }`.
- **Errors**: 400 (missing file), 401, 403, 404 (beer missing), 413 (file too large), 415 (invalid type), 500 (storage failure).

## `POST /beers/:beerId/image/generate`
- **Auth**: Bearer token. Caller must belong to the beer’s team (any active role).  
- **Body**:
  ```json
  {
    "style": "circular-beer-data",
    "description": "Citrus forward badge with clean typography",
    "styleHints": "Flat vector illustration, gold foil border",
    "size": "1024x1024",
    "model": "gpt-image-1",
    "includeLogo": true,
    "stylePreference": "photorealistic",
    "backgroundColor": "#1F2A44",
    "textColor": "#F5D76E",
    "addBorder": true
  }
  ```
  - `style` *(required)* — `circular-beer-data` uses the beer’s details, while `circular-plain` leaves space for custom copy. Additional templates will be introduced later.  
  - `description` *(required, ≤ 240 chars)* — freeform prompt describing colour palette, motifs, or copy to feature.
  - `styleHints` *(optional, ≤ 200 chars)* — extra adjectives or art directions appended to the generated prompt.  
  - `size` *(optional)* — one of `512x512`, `1024x1024`, `1024x1536`, `1536x1024` (defaults to `1024x1024`).  
  - `model` *(optional)* — override the image model; defaults to `gpt-image-1`.
  - `includeLogo` *(optional, default `false`)* — embed the team’s stored logo directly in the generated badge when true.  
  - `stylePreference` *(optional, default `none`)* — pick a style family (`photorealistic`, `digital_painting`, `comic_cartoon`, `illustrative_artistic`, `stylised_designer`, `three_d_cgi_rendered`, `surreal_dreamlike_abstract`, `retro_vintage`, `fashion_editorial`, or `mixed_media_experimental`).  
  - `styleSubcategory` *(optional)* — refine the style with a sub-style such as `cinematic_still`, `vector_art`, `pixel_art`, etc. Must belong to the chosen `stylePreference`.  
  - `backgroundColor` / `textColor` *(optional)* — Hex colours (e.g., `#FFAA00`) the model should prioritise.  
  - `addBorder` *(optional, default `false`)* — request a distinct badge border.
- **Response 200**:
  ```json
  {
    "image": {
      "mimeType": "image/png",
      "base64": "iVBORw0KGgoAAAANSUhEUgAA..."
    },
    "prompt": "Design a detailed circular beer badge for...",
    "model": "gpt-image-1",
    "size": "1024x1024",
    "imageRecordId": "15b15f55-98ed-4d8b-8a04-17a6ca2c3c5c",
    "imageUrl": "https://cdn.brewskiapp.com/teams/.../beer-uuid/generated-....png",
    "usage": {
      "inputTokensText": 120,
      "inputTokensImage": 800,
      "outputTokensImage": 1024,
      "totalTokens": 1944,
      "usageRecordId": "d4c8b999-7db7-46e6-9f9d-d1045f879f93"
    },
    "meta": {
      "created": 1712345678,
      "usage": {
        "input_tokens_text": 120,
        "input_tokens_image": 800,
        "output_tokens_image": 1024,
        "total_tokens": 1944
      },
      "usageRecordId": "d4c8b999-7db7-46e6-9f9d-d1045f879f93",
      "imageRecordId": "15b15f55-98ed-4d8b-8a04-17a6ca2c3c5c"
    }
  }
  ```
  - `prompt` reflects the prompt sent to the model (may include revisions returned by the provider).
  - `imageRecordId` references the stored generated image record; `imageUrl` serves cached retrieval.
  - `usage` surfaces the token counts persisted to the `ai_image_usage` ledger (IDs can be cross-referenced for billing).
- **Errors**:  
  - `400` invalid payload (unknown style, empty description)  
  - `401` unauthorized (missing/expired token)  
  - `403` caller is not on the team  
  - `404` beer not found  
  - `502` AI provider returned an error (retry later)  
  - `503` AI badge generation disabled (no provider configured)

## `DELETE /beers/:beerId/image`
- **Auth**: Bearer token (team member).
- **Behaviour**: Removes stored badge image/icon, deletes backing files, and records `beer.badge.removed`.
- **Response 204** on success; repeated deletes are idempotent.
- **Errors**: 401, 403, 404 (beer missing).

## `GET /beers/:beerId/gallery`
- **Auth**: Bearer token (team member).
- **Query Parameters**:
  - `summary` (`0`/`1`/`true`/`false`) — optional flag to return only `{ count }` without gallery payload.
- **Response 200**:
  ```json
  {
    "beerId": "8f62...",
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "count": 3,
    "gallery": [
      {
        "id": "5dd7...",
        "imageUrl": "https://...",
        "thumbnailUrl": "https://...",
        "tag": "keg",
        "caption": "Taproom pour",
        "position": 0,
        "uploadedBy": {
          "id": "3f3f...",
          "name": "Brew Master",
          "email": "brewer@example.com"
        }
      }
    ]
  }
  ```
- **Errors**: 401, 403, 404 (beer missing).

## `POST /beers/:beerId/gallery`
- **Auth**: Bearer token (team member).
- **Request**: Multipart upload with `file` (PNG/JPG/WebP ≤ 3 MB) and optional fields (`caption`, `position`, `tag`).
- **Behaviour**:
  - Validates MIME type/size and rewrites existing positions when inserting mid-sequence.
  - Generates resized variants (original, thumbnail, optional icon) and stores metadata.
  - Logs `beer.gallery.added`.
- **Response 201**: `{ "image": { ... } }` matching the gallery item shape.
- **Errors**: 400 (bad caption/position), 401, 403, 404, 413 (file too large), 415 (invalid type), 500 on storage issues.

## `PATCH /beers/:beerId/gallery/:imageId`
- **Auth**: Bearer token (team member).
- **Body**: Any combination of `caption`, `position`, or `tag`.
- **Behaviour**:
  - Reorders siblings when `position` changes.
  - Trims `caption`, enforces max length (280 chars), and validates `tag`.
  - Returns updated gallery record.
- **Errors**: 400 (no fields supplied), 401, 403, 404 (beer or image missing).

## `DELETE /beers/:beerId/gallery/:imageId`
- **Auth**: Bearer token (team member).
- **Behaviour**: Deletes the gallery image, shifts subsequent positions, removes stored files, and records `beer.gallery.removed`.
- **Response 204** on success.
- **Errors**: 401, 403, 404 (beer or image missing).
