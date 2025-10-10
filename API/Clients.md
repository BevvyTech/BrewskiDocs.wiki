# Clients

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/clients` | Paginated clients for a team with order counts. |
| `POST` | `/clients` | Create a client for the given team. |
| `PATCH` | `/clients/:id` | Update an existing client. |
| `POST` | `/clients/:id/people` | Add a contact person to a client. |
| `PATCH` | `/clients/:id/people/:personId` | Update a contact person. |
| `DELETE` | `/clients/:id/people/:personId` | Remove a contact person. |

## `GET /clients`
- **Query Parameters**:
  - `teamId` *(uuid, required)*
  - `filter` *(recent \| never \| once)*
  - `recentDays` *(int ≤ 365, defaults to 30)*
  - `sort` *(name \| lastOrderedAt, default name)*
  - `direction` *(asc \| desc, default asc)*
  - `page`, `pageSize` *(≤ 200)*
- **Response 200**:
  ```json
  {
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "filter": null,
    "sort": "name",
    "direction": "asc",
    "page": 1,
    "pageSize": 25,
    "total": 2,
    "pages": 1,
    "results": [
      {
        "id": "5e7f...",
        "name": "Lantern Taproom",
        "contactEmail": "orders@lanterntaproom.com",
        "contactPhone": "+44 20 7946 0011",
        "address": "1 Brew Street, London",
        "billingAddress": "1 Brew Street, London",
        "shippingAddress": "Warehouse 3, London",
        "notes": "Prefers Monday deliveries",
        "paymentTermsAmount": 14,
        "paymentTermsUnit": "days",
        "whatThreeWords": "keg.cellar.taps",
        "orderCount": 6,
        "lastOrderedAt": "2025-01-28T09:13:00.000Z"
      }
    ]
  }
  ```
- **Errors**: 401 unauthorized, 403 when caller is not on the team.

## `POST /clients`
- **Auth**: Bearer token. Caller must belong to the target team.  
- **Body**:
  ```json
  {
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "name": "Lantern Taproom",
    "contactEmail": "orders@lanterntaproom.com",
    "contactPhone": "+44 20 7946 0011",
    "address": "1 Brew Street, London",
    "paymentTermsAmount": 14,
    "paymentTermsUnit": "days",
    "whatThreeWords": "keg.cellar.taps"
  }
  ```
- **Response 201**:
  ```json
  {
    "client": {
      "id": "5e7f...",
      "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
      "name": "Lantern Taproom",
      "contactEmail": "orders@lanterntaproom.com",
      "contactPhone": "+44 20 7946 0011",
      "address": "1 Brew Street, London",
      "billingAddress": "1 Brew Street, London",
      "shippingAddress": null,
      "vatNumber": null,
      "notes": "Prefers Monday deliveries",
      "paymentTermsAmount": 14,
      "paymentTermsUnit": "days",
      "whatThreeWords": "keg.cellar.taps",
      "createdAt": "2025-02-04T12:30:00.000Z",
      "updatedAt": "2025-02-04T12:30:00.000Z"
    }
  }
  ```
- **Errors**: 400 (validation), 401 unauthorized, 403 when caller is not on the team.

## `PATCH /clients/:id`
- **Auth**: Bearer token. Caller must belong to the client’s team.  
- **Body** (any subset):
  ```json
  {
    "name": "Lantern Taproom",
    "address": "1 Brew Street, London",
    "whatThreeWords": "keg.cellar.taps",
    "paymentTermsAmount": 21,
    "paymentTermsUnit": "days"
  }
  ```
- **Response 200**:
  ```json
  {
    "client": {
      "id": "5e7f...",
      "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
      "name": "Lantern Taproom",
      "email": "orders@lanterntaproom.com",
      "phone": "+44 20 7946 0011",
      "address": "1 Brew Street, London",
      "billingAddress": "1 Brew Street, London",
      "shippingAddress": null,
      "vatNumber": null,
      "notes": "Prefers Monday deliveries",
      "paymentTermsAmount": 21,
      "paymentTermsUnit": "days",
      "whatThreeWords": "keg.cellar.taps",
      "createdAt": "2025-02-04T12:30:00.000Z",
      "updatedAt": "2025-02-06T09:15:00.000Z"
    }
  }
  ```
- **Errors**: 400 (validation), 401 unauthorized, 403 when caller is not on the team, 404 when client missing.

## `POST /clients/:id/people`
- **Body**:
  ```json
  {
    "name": "Jane Operator",
    "email": "jane@example.com",
    "phone": "+44 20 7946 0022"
  }
  ```
- **Response 201**:
  ```json
  {
    "person": {
      "id": "cnt-1...",
      "clientId": "5e7f...",
      "name": "Jane Operator",
      "email": "jane@example.com",
      "phone": "+44 20 7946 0022",
      "createdAt": "2025-02-04T12:45:00.000Z",
      "updatedAt": "2025-02-04T12:45:00.000Z"
    }
  }
  ```
- **Errors**: 400 (validation), 401 unauthorized, 403 when caller is not on the team, 404 when client missing.

## `PATCH /clients/:id/people/:personId`
- **Body**: any subset of `name`, `email`, `phone`.  
- **Response 200**: `{ "person": { ... } }` with updated values.  
- **Errors**: 400 (validation), 401 unauthorized, 403 when caller is not on the team, 404 when contact missing.

## `DELETE /clients/:id/people/:personId`
- **Response 204**  
- **Errors**: 401 unauthorized, 403 when caller is not on the team, 404 when contact missing.
