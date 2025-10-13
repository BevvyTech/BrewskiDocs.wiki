# Orders

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/orders` | Paginated team orders with paid/overdue flags. |
| `PATCH` | `/orders/:id` | Update order status, dates, notes, or duty suspense. |
| `PATCH` | `/orders/:id/dispatch` | Update the delivery status for an order. |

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

## `PATCH /orders/:id`
- **Body** (at least one field required):
  - `status` *(draft \| confirmed \| cancelled)*
  - `issueDate` *(ISO date, nullable)*
  - `dueDate` *(ISO date, nullable — must be ≥ `issueDate`)*
  - `notes` *(string ≤ 5000 chars, trimmed; empty values cleared to `null`)*
  - `dutySuspense` *(boolean)*
- **Response 200**:
  ```json
  {
    "order": {
      "id": "709f31fc-9371-4e7b-a41c-0eb4e7d5d7fa",
      "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
      "clientId": "5e7f...",
      "clientName": "Lantern Taproom",
      "number": "INV-2025-001",
      "status": "confirmed",
      "dispatchStatus": "packed",
      "issueDate": "2025-01-25",
      "dueDate": "2025-02-08",
      "subtotalMinor": 185000,
      "taxTotalMinor": 37000,
      "totalMinor": 222000,
      "totalPaidMinor": 148000,
      "remainingMinor": 74000,
      "currencySymbol": "£",
      "dutySuspense": false,
      "notes": "Leave with cellar team",
      "flags": {
        "due": false,
        "paid": false
      },
      "createdAt": "2025-01-25T10:02:33.000Z",
      "updatedAt": "2025-01-31T09:12:00.000Z"
    }
  }
  ```
- **Errors**:
  - `400`: `dueDate` before `issueDate`.
  - `401`: Missing/invalid authentication.
  - `403`: User not on the order’s team.
  - `404`: Order not found.

## `PATCH /orders/:id/dispatch`
- **Body**:
  - `dispatchStatus` *(pending \| packed \| dispatched \| in_transit \| delivered)*
- **Response 200**: Same payload shape as `PATCH /orders/:id`, reflecting the updated `dispatchStatus`.
- **Notes**:
  - Only team members with access to the order may update dispatch state.
  - This endpoint does **not** modify delivery note timestamps; use delivery note APIs to do so when available.
