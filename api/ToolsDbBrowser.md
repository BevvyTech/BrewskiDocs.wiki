# Tools – DB Browser

## Overview
- **Endpoint Group**: Tools / Diagnostics
- **Purpose**: Provide read-only visibility of production database tables for super user investigations.
- **Availability**: Requires super user team membership (Brewski internal operations).

## Endpoint Summary
| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/tools/db/tables` | List tables in the `public` schema available to the browser. |
| `GET` | `/tools/db/tables/:table/rows` | Retrieve paginated rows for a specific table with optional column search. |

## Authentication
- `Authorization: Bearer <token>` — the caller must belong to a team with `role = 'su'`. Other memberships receive `403 Forbidden`.

## Request
### `GET /tools/db/tables`
No parameters.

### `GET /tools/db/tables/:table/rows`
#### URL Parameters
- `:table` *(string, required)* — table name in the `public` schema. Only alphanumeric and underscore identifiers are accepted.

#### Query Parameters
- `page` *(integer, optional, min 1)* — 1-based page index (default `1`).
- `pageSize` *(integer, optional, min 1, max 200)* — rows per page (default `25`).
- `searchColumn` *(string, optional)* — column name to filter on. Must exist on the table.
- `searchTerm` *(string, optional)* — value to search for within `searchColumn`. When provided, `searchColumn` is required. The backend performs a case-insensitive `ILIKE` match against the column coerced to text.

## Response
### `GET /tools/db/tables` — Success `200 OK`
```jsonc
{
  "tables": [
    { "name": "users", "rowCount": 1432 },
    { "name": "orders", "rowCount": 276 }
  ]
}
```

### `GET /tools/db/tables/:table/rows` — Success `200 OK`
```jsonc
{
  "table": "orders",
  "columns": [
    { "name": "id", "dataType": "uuid" },
    { "name": "status", "dataType": "text" },
    { "name": "created_at", "dataType": "timestamp with time zone" }
  ],
  "rows": [
    {
      "id": "c5b6d0da-8d5a-4fca-8f76-2b1547bca9de",
      "status": "confirmed",
      "created_at": "2025-02-07T12:34:56.000Z"
    }
  ],
  "page": 1,
  "pageSize": 25,
  "total": 134,
  "pages": 6,
  "sort": "created_at",
  "direction": "asc"
}
```
- `columns` lists every column in ordinal order with the underlying Postgres data type.
- `rows` contains JSON-serialised results. `bigint` and numeric decimals are returned as strings, timestamps are ISO 8601.
- `sort` reflects the column used for ordering (falls back to the first column when no timestamp or id field exists).
- `rowCount` in the table list reflects the approximate live row count reported by `pg_stat_user_tables` (suitable for diagnostics, not auditing).
- Pagination metadata follows the standard Brewski contract.

### Error Codes
| Status | Body Example | When It Happens |
| --- | --- | --- |
| `400 Bad Request` | `{ "message": "Invalid table" }` | The table name fails identifier validation. |
| `400 Bad Request` | `{ "message": "searchColumn required when searchTerm is provided" }` | Search term supplied without a column. |
| `400 Bad Request` | `{ "message": "Invalid search column" }` | Column name not present on target table. |
| `401 Unauthorized` | `{ "message": "Unauthorized" }` | Missing or invalid bearer token. |
| `403 Forbidden` | `{ "message": "Forbidden" }` | Caller is not part of the super user team. |
| `404 Not Found` | `{ "message": "Table not found" }` | Table exists outside the `public` schema or is not permitted. |

## Side Effects & Events
- None. These endpoints perform read-only queries with parameterised filters.

## Rate Limiting & Idempotency
- No special limits beyond standard API gateway policies. All requests are safe to retry.

## Examples
```bash
curl -H "Authorization: Bearer $TOKEN" \
  https://api.brewskiapp.com/tools/db/tables/orders/rows?page=2&pageSize=50&searchColumn=status&searchTerm=confirmed
```

## Changelog
| Date | Author | Change |
| --- | --- | --- |
| 2025-02-07 | Automation | Added DB Browser read-only diagnostics endpoints. |
