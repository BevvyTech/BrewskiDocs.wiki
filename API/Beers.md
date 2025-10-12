# Beers

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/beers` | Paginated beers for a team with sorting. |
| `GET` | `/beers/:beerId` | Fetch a single beer (auth, team scoped). |
| `POST` | `/beers` | Create a new beer definition for a team. |
| `POST` | `/beers/:beerId/image/generate` | Generate a badge image for a beer using AI. |

## `GET /beers`
- **Query Parameters**:
  - `teamId` *(uuid, required)*
  - `sort` *(name \| createdAt \| updatedAt, default name)*
  - `direction` *(asc \| desc, default asc)*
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

## `GET /beers/:beerId`
- **Auth**: Bearer token. Caller must belong to the beer’s team.  
- **Response 200**: Full beer record including allergens, target BBE windows, and state.  
- **Errors**: 401 unauthorized, 403 when caller is not on the team, 404 when beer missing.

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

## `POST /beers/:beerId/image/generate`
- **Auth**: Bearer token. Caller must belong to the beer’s team (any active role).  
- **Body**:
  ```json
  {
    "style": "circular-beer-data",
    "description": "Citrus forward badge with clean typography",
    "styleHints": "Flat vector illustration, gold foil border",
    "size": "1024x1024",
    "model": "gpt-image-1"
  }
  ```
  - `style` *(required)* — currently only `circular-beer-data` is supported. Additional templates will be introduced later.  
  - `description` *(required, ≤ 240 chars)* — freeform prompt describing colour palette, motifs, or copy to feature.
  - `styleHints` *(optional, ≤ 200 chars)* — extra adjectives or art directions appended to the generated prompt.  
  - `size` *(optional)* — one of `512x512`, `1024x1024`, `1024x1536`, `1536x1024` (defaults to `1024x1024`).  
  - `model` *(optional)* — override the image model; defaults to `gpt-image-1`.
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
    "meta": {
      "created": 1712345678,
      "usage": null
    }
  }
  ```
  - `prompt` reflects the prompt sent to the model (may include revisions returned by the provider).
- **Errors**:  
  - `400` invalid payload (unknown style, empty description)  
  - `401` unauthorized (missing/expired token)  
  - `403` caller is not on the team  
  - `404` beer not found  
  - `502` AI provider returned an error (retry later)  
  - `503` AI badge generation disabled (no provider configured)
