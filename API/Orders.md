# Orders

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/orders` | Paginated team orders with paid/overdue flags. |

## `GET /orders`
- **Query Parameters**:
  - `teamId` *(uuid, required)*
  - `state` *(draft \| confirmed \| cancelled \| due \| paid)*
  - `status` *(draft \| confirmed \| cancelled)*
  - `dispatchStatus` *(pending \| packed \| dispatched \| in_transit \| delivered)*
  - `sort` *(issueDate \| dueDate \| createdAt, default issueDate)*
  - `direction` *(asc \| desc, default desc)*
  - `page`, `pageSize` *(≤ 200)*
- **Response 200**:
  ```json
  {
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "page": 1,
    "pageSize": 25,
    "total": 1,
    "pages": 1,
    "sort": "issueDate",
    "direction": "desc",
    "state": null,
    "status": null,
    "dispatchStatus": null,
    "results": [
      {
        "id": "ord-1001...",
        "number": "INV-2025-001",
        "status": "confirmed",
        "dispatchStatus": "dispatched",
        "issueDate": "2025-01-25",
        "dueDate": "2025-02-08",
        "subtotalMinor": 185000,
        "taxTotalMinor": 37000,
        "totalMinor": 222000,
        "totalPaidMinor": 148000,
        "remainingMinor": 74000,
        "currencySymbol": "£",
        "dutySuspense": false,
        "createdAt": "2025-01-25T10:02:33.000Z",
        "updatedAt": "2025-01-30T14:45:10.000Z",
        "clientId": "5e7f...",
        "clientName": "Lantern Taproom",
        "flags": {
          "due": false,
          "paid": false
        }
      }
    ]
  }
  ```
- **Notes**: The endpoint computes overdue/paid flags but does not embed line items or payments; fetch them via future endpoints once implemented.
- **Duty suspense**: `dutySuspense` is a boolean flag (default `false`) indicating whether the order should be treated as duty suspended for Excise reporting.
