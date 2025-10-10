# Search

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/search` | Cross-entity search scoped to the caller's teams. |

## `GET /search`
- **Query Parameters**:
  - `q` *(string, required)* – search term (partial `ILIKE` matches).
  - `teamId` *(uuid, optional)* – restrict results to a single team the caller belongs to.
  - `limit` *(1–25, default 10)* – controls how many records are returned per group.
  - `types[]` *(optional)* – limit which datasets are searched (`users`, `clients`, `orders`, `beers`, `batches`).
- **Response 200**:
  ```json
  {
    "query": "Lantern",
    "teamIds": [
      "d43c046a-10a1-4f52-bd0a-9bf16f828ab7"
    ],
    "filters": [
      "users",
      "clients",
      "orders",
      "beers",
      "batches"
    ],
    "results": {
      "users": [
        {
          "id": "3f3fdd2e-1bab-49e3-9d24-8a2d0b307d1d",
          "name": "Brew Master",
          "email": "brewer@example.com",
          "avatarUrl": "https://.../avatar.png",
          "teams": [
            { "id": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7", "name": "Lantern Brewery" }
          ]
        }
      ],
      "clients": [
        {
          "id": "5e7f...",
          "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
          "teamName": "Lantern Brewery",
          "name": "Lantern Taproom",
          "contactEmail": "orders@lanterntaproom.com",
          "contactPhone": "+44 20 7946 0011"
        }
      ],
      "orders": [
        {
          "id": "ord-1001...",
          "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
          "teamName": "Lantern Brewery",
          "number": "INV-2025-001",
          "status": "confirmed",
          "dispatchStatus": "dispatched",
          "clientName": "Lantern Taproom",
          "issueDate": "2025-01-25",
          "dueDate": "2025-02-08",
          "totalMinor": 222000
        }
      ],
      "beers": [
        {
          "id": "8f62...",
          "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
          "teamName": "Lantern Brewery",
          "name": "Lantern Pale",
          "style": "Pale Ale",
          "description": "Bright, citrus-forward session ale"
        }
      ],
      "batches": [
        {
          "id": "b2410...",
          "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
          "teamName": "Lantern Brewery",
          "beerId": "8f62...",
          "beerName": "Lantern Pale",
          "beer": {
            "id": "8f62...",
            "name": "Lantern Pale",
            "style": "Pale Ale",
            "state": "active",
            "targetAbv": 4.7,
            "colorHex": "#FFA500"
          },
          "batchCode": "BATCH-2410",
          "brewDate": "2025-01-31",
          "notes": "Dry hop scheduled"
        }
      ]
    }
  }
  ```
- **Errors**: 401 unauthorized, 403 if `teamId` not accessible.
