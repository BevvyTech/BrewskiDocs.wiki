---
id: api.activities
title: Activities
section: api
audience: [public]
tags: [api, activities]
endpoints: ["GET /activities"]
---

# Activities

## Summary

Public API reference for Activities. Covers GET /activities.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/activities` | Timeline of team activity, filterable by category. |

## `GET /activities`
- **Query Parameters**:
  - `teamId` *(uuid, required)*
  - `category` *(marketing \| brewing \| admin \| production, optional)*
  - `itemId` *(uuid, optional)*
  - `page`, `pageSize` *(≤ 200, default pageSize 50)*
- **Response 200**:
  ```json
  {
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "category": "marketing",
    "page": 1,
    "pageSize": 50,
    "results": [
      {
        "id": "act-1001...",
        "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
        "userId": "3f3fdd2e-1bab-49e3-9d24-8a2d0b307d1d",
        "category": "marketing",
        "tableName": "clients",
        "itemId": "5e7f...",
        "message": "Client created: Lantern Taproom",
        "metadata": {
          "clientId": "5e7f...",
          "type": "client.created"
        },
        "createdAt": "2025-02-04T12:30:01.000Z",
        "updatedAt": "2025-02-04T12:30:01.000Z"
      }
    ]
  }
  ```
- **Errors**: 401 unauthorized, 403 when caller is not on the team.

## Recorded Activity Types

### Orders (category: `admin`)
- `order.status_changed`
  - Recorded when an order’s `status` transitions (e.g. `draft` → `confirmed`, `confirmed` → `draft`, `draft` → `cancelled`).
  - `tableName`: `orders`, `itemId`: `orderId`
  - `metadata`: `{ type, orderId, orderNumber, previousStatus, newStatus }`
- `order.dispatch_status_changed`
  - Recorded when an order’s `dispatchStatus` transitions (e.g. `pending` → `packed`).
  - `tableName`: `orders`, `itemId`: `orderId`
  - `metadata`: `{ type, orderId, orderNumber, previousDispatchStatus, newDispatchStatus }`
