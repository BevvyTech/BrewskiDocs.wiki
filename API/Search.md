# Search

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/search` | Cross-entity search scoped to the caller's teams (plus documentation snippets). |

## `GET /search`
- **Query Parameters**:
  - `q` *(string, required)* – search term (partial `ILIKE` matches).
  - `teamId` *(uuid, optional)* – restrict results to a single team the caller belongs to.
  - `limit` *(1–25, default 10)* – controls how many records are returned per group.
  - `types[]` *(optional)* – limit which datasets are searched (`users`, `clients`, `orders`, `beers`, `batches`, `announcements`, `docs`). Omit to query every dataset.
- **Response 200**:
  ```json
  {
    "query": "Lantern",
    "teams": [
      "d43c046a-10a1-4f52-bd0a-9bf16f828ab7"
    ],
    "docsTeamId": "brewski-core",
    "filters": [
      "users",
      "clients",
      "orders",
      "beers",
      "batches",
      "announcements",
      "docs"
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
          "clientId": "cli-123...",
          "clientName": "Lantern Taproom",
          "issueDate": "2025-01-25",
          "dueDate": "2025-02-08",
          "subtotalMinor": 180000,
          "taxTotalMinor": 42000,
          "totalMinor": 222000,
          "currencySymbol": "£"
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
          "state": "conditioning",
          "beerId": "8f62...",
          "beerName": "Lantern Pale",
          "batchCode": "BATCH-2410",
          "brewDate": "2025-01-31",
          "notes": "Dry hop scheduled"
        }
      ],
      "docs": [
        {
          "id": "docs-chunk-1",
          "source": "Docs/api/Orders.md",
          "snippet": "Orders transition from draft to confirmed when...",
          "chunkIndex": 4,
          "score": 12.4,
          "updatedAt": "2025-02-01T11:22:33.000Z"
        }
      ],
      "announcements": [
        {
          "id": "ann-9001...",
          "title": "New Tank Management Tutorials",
          "type": "tutorial",
          "summary": "Walk-through covering transfer scheduling, cellar checks, and packaging workflows.",
          "publishAt": "2025-01-15T09:00:00.000Z",
          "publishedAt": "2025-01-15T09:02:00.000Z",
          "authorId": "auth-123...",
          "authorName": "Product Team",
          "tags": "tutorial,release-notes",
          "imageUrl": null
        }
      ]
    }
  }
  ```
- **Notes**:
  - `docsTeamId` identifies which documentation index was queried. When `teamId` is omitted, the handler defaults to the shared `brewski-core` corpus used by the AI assistant.
  - Documentation snippets are powered by the same retrieval helper as the AI tool (`searchDocs`), returning contextual excerpts plus relevance scores.
  - Announcement results include blogs, tutorials, adverts, and product announcements that are published and opted-in for search visibility.
- **Errors**: 401 unauthorized, 403 if `teamId` not accessible.
