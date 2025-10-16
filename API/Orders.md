# Orders

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/orders` | Paginated team orders with payment summaries and paid/overdue flags. |
| `GET` | `/orders/:id` | Fetch a single order with line items and payment ledger. |
| `GET` | `/orders/:id/payments` | Retrieve the payment/refund ledger and summary for an order. |
| `POST` | `/orders` | Create a new order for a team (supports compliance metadata). |
| `POST` | `/orders/:id/payments` | Record a payment or refund against an order. |
| `PATCH` | `/orders/:id` | Update order status, dates, notes, or compliance fields. |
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
        "awrsNumber": "XAW000000123",
        "clientAwrsNumber": "XAW000000123",
        "createdAt": "2025-01-25T10:02:33.000Z",
        "updatedAt": "2025-01-30T14:45:10.000Z",
        "clientId": "5e7f...",
        "clientName": "Lantern Taproom",
        "flags": {
          "due": false,
          "paid": false,
          "partial": true,
          "refunded": false
        },
        "payments": {
          "summary": {
            "totalPaymentsMinor": 148000,
            "totalRefundsMinor": 0,
            "netPaidMinor": 148000,
            "remainingMinor": 74000
          }
        },
        "deposits": {
          "balanceMinor": -2500,
          "creditMinor": 2500,
          "liabilityMinor": 0
        }
      }
    ]
  }
  ```
- **Notes**:
  - The list response includes payment **summaries** only; fetch line items and the full ledger from `GET /orders/:id` or `GET /orders/:id/payments` when needed.
  - `flags.paid` indicates the order is fully settled, `flags.partial` shows part-payment, and `flags.refunded` indicates net refunds exceed collected payments.
- **Deposits**: `deposits.balanceMinor` reports the running ledger for team + client (positive = outstanding liability, negative = available credit). `deposits.creditMinor` exposes the credit that can be applied to future invoices. See [`Docs/api/Deposits.md`](Deposits.md) for ledger semantics.
- **Duty suspense**: `dutySuspense` is a boolean flag (default `false`) indicating whether the order should be treated as duty suspended for Excise reporting.
- **AWRS numbers**: `awrsNumber` stores the registration number captured for the order, while `clientAwrsNumber` mirrors the current value on the linked client record so historic paperwork retains its original context.

## `GET /orders/:id`
- **Path Parameters**: `id` *(uuid, required)*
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
      "awrsNumber": "XAW000000123",
      "clientAwrsNumber": "XAW000000123",
      "shipping": {
        "mode": "auto",
        "ruleId": "c003...",
        "ruleName": "Standard pallet",
        "amountMinor": 5500,
        "notes": null
      },
      "payments": {
        "summary": {
          "totalPaymentsMinor": 148000,
          "totalRefundsMinor": 0,
          "netPaidMinor": 148000,
          "runningBalanceMinor": 148000,
          "remainingMinor": 74000
        },
        "items": [
          {
            "id": "pay_01H...",
            "amountMinor": 120000,
            "kind": "payment",
            "paymentMethod": "bank_transfer",
            "paymentReference": "INV-2025-001",
            "paidAt": "2025-01-28T11:32:00.000Z",
            "createdAt": "2025-01-28T11:32:05.000Z",
            "runningBalanceMinor": 120000
          },
          {
            "id": "pay_01I...",
            "amountMinor": 28000,
            "kind": "payment",
            "paymentMethod": "card",
            "paymentReference": null,
            "paidAt": "2025-02-03T15:09:00.000Z",
            "createdAt": "2025-02-03T15:09:04.000Z",
            "runningBalanceMinor": 148000
          }
        ]
      },
      "deposits": {
        "balanceMinor": -2500,
        "creditMinor": 2500,
        "liabilityMinor": 0
      },
      "deposits": {
        "balanceMinor": -2500,
        "creditMinor": 2500,
        "liabilityMinor": 0,
        "transactions": [
          {
            "id": "dep_01R...",
            "orderId": "709f31fc-9371-4e7b-a41c-0eb4e7d5d7fa",
            "containerReturnId": "ret_01R...",
            "source": "return",
            "amountMinor": -2500,
            "createdAt": "2025-02-12T10:02:33.000Z",
            "updatedAt": "2025-02-12T10:02:33.000Z"
          }
        ]
      },
      "notes": "Leave with cellar team",
      "createdAt": "2025-01-25T10:02:33.000Z",
      "updatedAt": "2025-01-31T09:12:00.000Z",
      "flags": {
        "due": false,
        "paid": false,
        "partial": true,
        "refunded": false
      }
    },
    "items": [
      {
        "id": "item_01H...",
        "orderId": "709f31fc-9371-4e7b-a41c-0eb4e7d5d7fa",
        "beerId": "82f6...",
        "beerName": "Lantern Pils",
        "multipackId": null,
        "multipackName": null,
        "packSize": null,
        "componentContainerId": "cont_30l",
        "componentContainerName": "30L Keg",
        "componentContainerType": "keg",
        "description": "Lantern Pils — 30L Keg",
        "quantity": 6,
        "unit": "30L Keg",
        "unitPriceMinor": 30000,
        "taxRate": 20,
        "discountType": null,
        "discountValue": null,
        "discountMinor": 0,
        "lineTotalMinor": 216000,
        "createdAt": "2025-01-25T10:02:33.000Z",
        "updatedAt": "2025-01-25T10:02:33.000Z"
      }
    ]
  }
  ```
- **Notes**: Payment ledger entries are returned in chronological order and include a `runningBalanceMinor` column showing the net paid amount after each entry.
- **Deposits**: `deposits.transactions` (when present) list all ledger entries associated with the order (charges, returns, adjustments). Each item exposes the signed `amountMinor` (returns are negative) and `source` (`charge`, `return`, `adjustment`).
- **Deposits**: `deposits.transactions` list all ledger entries associated with the order (charges, returns, adjustments) so UIs can display how credit was earned or applied.

## `GET /orders/:id/payments`
- **Path Parameters**: `id` *(uuid, required – the order id)*
- **Response 200**:
  ```json
  {
    "orderId": "709f31fc-9371-4e7b-a41c-0eb4e7d5d7fa",
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "totalMinor": 222000,
    "currencySymbol": "£",
    "summary": {
      "totalPaymentsMinor": 148000,
      "totalRefundsMinor": 0,
      "netPaidMinor": 148000,
      "runningBalanceMinor": 148000,
      "remainingMinor": 74000
    },
    "payments": [
      {
        "id": "pay_01H...",
        "amountMinor": 120000,
        "kind": "payment",
        "paymentMethod": "bank_transfer",
        "paymentReference": "INV-2025-001",
        "paidAt": "2025-01-28T11:32:00.000Z",
        "createdAt": "2025-01-28T11:32:05.000Z",
        "runningBalanceMinor": 120000
      },
      {
        "id": "pay_01I...",
        "amountMinor": 28000,
        "kind": "payment",
        "paymentMethod": "card",
        "paymentReference": null,
        "paidAt": "2025-02-03T15:09:00.000Z",
        "createdAt": "2025-02-03T15:09:04.000Z",
        "runningBalanceMinor": 148000
      }
    ],
    "deposits": {
      "balanceMinor": -2500,
      "creditMinor": 2500,
      "liabilityMinor": 0
    }
  }
  ```
- **Notes**: Use this endpoint when only the ledger is required—the order summary is omitted for brevity.

## `POST /orders`
- **Body**:
  ```json
  {
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "clientId": "5e7f...",
    "status": "draft",
    "issueDate": "2025-01-25",
    "dueDate": "2025-02-08",
    "dutySuspense": false,
    "awrsNumber": "XAW000000123"
  }
  ```
- **Response 201**:
  ```json
  {
    "order": {
      "id": "709f31fc-9371-4e7b-a41c-0eb4e7d5d7fa",
      "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
      "status": "draft",
      "deposits": {
        "balanceMinor": 0,
        "creditMinor": 0,
        "liabilityMinor": 0
      },
      "payments": { "summary": { "totalPaymentsMinor": 0, "totalRefundsMinor": 0, "netPaidMinor": 0, "runningBalanceMinor": 0, "remainingMinor": 0 } }
    },
    "items": []
  }
  ```
- **Notes**:
  - `awrsNumber` is optional; when omitted the API snapshots the AWRS number stored on the client (if available). Pass `null` to leave the field empty even when the client carries a value.
  - Duty suspense defaults to `false` and may be toggled on creation to ensure compliance reports include the flag from the outset.
  - The response includes the current deposit ledger summary under `order.deposits`.

## `POST /orders/:id/payments`
- **Body**:
  ```json
  {
    "amountMinor": 28000,
    "kind": "payment",
    "paymentMethod": "card",
    "paymentReference": "AUTH-9821",
    "paidAt": "2025-02-03T15:09:00.000Z",
    "depositCreditMinor": 2500
  }
  ```
- **Response 201**:
  ```json
  {
    "order": { "...": "order payload with updated payment ledger and deposits summary" },
    "payment": {
      "id": "pay_01I...",
      "amountMinor": 28000,
      "kind": "payment",
      "paymentMethod": "card",
      "paymentReference": "AUTH-9821",
      "paidAt": "2025-02-03T15:09:00.000Z",
      "createdAt": "2025-02-03T15:09:04.000Z",
      "runningBalanceMinor": 148000
    },
    "depositTransaction": {
      "id": "dep_01A...",
      "orderId": "709f31fc-9371-4e7b-a41c-0eb4e7d5d7fa",
      "source": "adjustment",
      "amountMinor": 2500,
      "createdAt": "2025-02-03T15:09:04.000Z",
      "updatedAt": "2025-02-03T15:09:04.000Z"
    }
  }
  ```
- When `depositCreditMinor` is greater than zero, the response includes `depositTransaction` describing the ledger adjustment applied to consume the credit.
- **Errors**:
  - `400`: Attempted to record a payment against a cancelled order.
  - `401`/`403`: User is not authenticated or not on the order’s team.
  - `404`: Order not found.
- **Notes**:
  - `kind` defaults to `"payment"`; set `"refund"` to record money returned to the customer.
  - `amountMinor` is always positive and expressed in the order’s minor currency unit (pence/cents).
  - Supported `paymentMethod` values: `cash`, `card`, `bank_transfer`, `cheque`, `other`.
  - `depositCreditMinor` applies available deposit credit (max the client’s current credit balance); a corresponding `depositTransaction` is returned when credit is applied.
  - When credit is applied the deposit ledger emits an `adjustment` row, which also appears under `order.deposits.transactions` on subsequent fetches.
  - The embedded `order` payload reflects the refreshed deposit balance for the associated client.

## `PATCH /orders/:id`
- **Body** (at least one field required):
  - `status` *(draft \| confirmed \| cancelled)*
  - `issueDate` *(ISO date, nullable)*
  - `dueDate` *(ISO date, nullable — must be ≥ `issueDate`)*
  - `notes` *(string ≤ 5000 chars, trimmed; empty values cleared to `null`)*
  - `dutySuspense` *(boolean)*
  - `awrsNumber` *(string ≤ 32 characters, uppercase letters/digits/spaces/hyphens, or `null` to clear)*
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
      "awrsNumber": "XAW000000123",
      "clientAwrsNumber": "XAW000000123",
      "notes": "Leave with cellar team",
      "payments": {
        "summary": {
          "totalPaymentsMinor": 148000,
          "totalRefundsMinor": 0,
          "netPaidMinor": 148000,
          "runningBalanceMinor": 148000,
          "remainingMinor": 74000
        },
        "items": [
          {
            "id": "pay_01H...",
            "amountMinor": 120000,
            "kind": "payment",
            "paymentMethod": "bank_transfer",
            "paymentReference": "INV-2025-001",
            "paidAt": "2025-01-28T11:32:00.000Z",
            "createdAt": "2025-01-28T11:32:05.000Z",
            "runningBalanceMinor": 120000
          },
          {
            "id": "pay_01I...",
            "amountMinor": 28000,
            "kind": "payment",
            "paymentMethod": "card",
            "paymentReference": null,
            "paidAt": "2025-02-03T15:09:00.000Z",
            "createdAt": "2025-02-03T15:09:04.000Z",
            "runningBalanceMinor": 148000
          }
        ]
      },
      "flags": {
        "due": false,
        "paid": false,
        "partial": true,
        "refunded": false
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
- The returned `order.deposits` summary reflects the updated ledger after the patch.

## `PATCH /orders/:id/dispatch`
- **Body**:
  - `dispatchStatus` *(pending \| packed \| dispatched \| in_transit \| delivered)*
- **Response 200**: Same payload shape as `PATCH /orders/:id`, reflecting the updated `dispatchStatus`.
- **Notes**:
  - Only team members with access to the order may update dispatch state.
  - This endpoint does **not** modify delivery note timestamps; use delivery note APIs to do so when available.
