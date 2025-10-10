# Beers

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/beers` | Paginated beers for a team with sorting. |
| `GET` | `/beers/:beerId` | Fetch a single beer (auth, team scoped). |
| `POST` | `/beers` | Create a new beer definition for a team. |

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
