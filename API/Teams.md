# Teams

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/teams` | Create a new team and assign the caller as owner. |
| `POST` | `/teams/:teamId/logo` | Upload (replace) a team logo (multipart/form-data). |
| `GET` | `/teams/:teamId/logo` | Fetch the stored team logo file. |
| `DELETE` | `/teams/:teamId/logo` | Remove the current team logo. |
| `DELETE` | `/teams/:teamId/members/:userId` | Soft-deactivate a team member (non-owner). |
| `POST` | `/teams/:teamId/members/:userId/owner` | Promote a member to owner (confirmation required). |

## `POST /teams`
- **Auth**: Bearer token (any authenticated user).  
- **Body** *(application/json)*:
  ```json
  {
    "name": "Lantern Brewery",
    "currencySymbol": "£",
    "locale": "en-GB",
    "temperatureUnit": "celsius",
    "brewhouseCapacity": 1200,
    "obscureBatchCode": false,
    "obscureOrderNumber": false,
    "billingName": "Lantern Brewery Ltd",
    "defaultPaymentTermsAmount": 30,
    "defaultPaymentTermsUnit": "days"
  }
  ```
- **Response 201**:
  ```json
  {
    "team": {
      "id": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
      "name": "Lantern Brewery",
      "logoUrl": null,
      "currencySymbol": "£",
      "temperatureUnit": "celsius",
      "locale": "en-GB",
      "obscureBatchCode": false,
      "obscureOrderNumber": false,
      "brewhouseCapacity": 1200,
      "billingName": "Lantern Brewery Ltd",
      "billingAddress": null,
      "vatNumber": null,
      "paymentDetails": null,
      "invoiceTerms": null,
      "defaultPaymentTermsAmount": 30,
      "defaultPaymentTermsUnit": "days",
      "defaultContainers": [
        { "id": "a90c...", "selected": true },
        { "id": "f31a...", "selected": true }
      ],
      "createdAt": "2025-02-12T11:45:00.000Z",
      "updatedAt": "2025-02-12T11:45:00.000Z"
    },
    "membership": {
      "id": "0fdb...",
      "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
      "userId": "3f3fdd2e-1bab-49e3-9d24-8a2d0b307d1d",
      "role": "owner",
      "deactivated": false,
      "createdAt": "2025-02-12T11:45:00.000Z",
      "updatedAt": "2025-02-12T11:45:00.000Z"
    }
  }
  ```
- **Behavior**:
  - Seeds default containers (30 L keg, 9 g cask, 440 ml can, 500 ml bottle) and marks them as selected.
  - Creates a default pricebook for the team when none exists.
  - Returns `409` if a team with the same name already exists.

## `POST /teams/:teamId/logo`
- **Auth**: Bearer token. Caller must be member of the team.  
- **Body**: `multipart/form-data` with a single file field (`logo`). PNG, JPEG, and SVG accepted. Max 3 MB; larger uploads return `413`. The original upload is not stored—Brewski generates a 500 px-tall logo and a 100 px icon automatically (aspect ratio preserved).
- **Response 200**:
  ```json
  {
    "logoUrl": "/assets/logos/d43c046a.png",
    "logoIconUrl": "/assets/logos/d43c046a-icon.png"
  }
  ```
- **Errors**: 400 (missing file), 413 (file too large), 415 (unsupported type), 404 (team missing).

## `GET /teams/:teamId/logo`
- **Auth**: Bearer token required.  
- **Response 200**: Binary image stream with proper `Content-Type`.  
- **Errors**: 404 when logo absent.

## `DELETE /teams/:teamId/logo`
- **Auth**: Bearer token required.  
- **Response 204**: Logo deleted if present.

## `DELETE /teams/:teamId/members/:userId`
- **Auth**: Bearer token.  
- **Rules**: Owners can remove any non-owner; members can remove themselves.  
- **Response 204**

## `POST /teams/:teamId/members/:userId/owner`
- **Auth**: Bearer token, acting user must be an existing owner.  
- **Body**:
  ```json
  {
    "confirmation": "AGREE"
  }
  ```
- **Response 200**:
  ```json
  {
    "membership": {
      "id": "1b2c...",
      "userId": "8d7e...",
      "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
      "role": "owner",
      "deactivated": false,
      "updatedAt": "2025-02-04T12:10:54.321Z"
    }
  }
  ```
- **Errors**: 403 (caller not owner), 404 (member not found), 400 (missing confirmation).

## `POST /teams/:teamId/demo-seed`
- **Auth**: Bearer token. Caller must belong to the team *and* hold a super/support membership.
- **Query params**
  - `size` *(optional, `small` \| `medium` \| `large` — default `medium`)*: Controls how many records are generated.
- **Body** *(application/json, optional)*:
  ```json
  {
    "styleNames": [
      "1A American Light Lager",
      "21B Specialty IPA"
    ]
  }
  ```
  - Omit the body to let the platform use its internal style list. Provide an array to bias seeded beers toward specific BJCP categories/substyles.
- **Response 200**:
  ```json
  {
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "teamRole": "demo",
    "migrations": [
      { "id": "20250201_seed_clients", "applied": true },
      { "id": "20250201_seed_orders", "applied": true }
    ],
    "appliedCount": 2,
    "counts": {
      "randomBeers": 24,
      "randomClients": 30,
      "randomOrders": 62,
      "randomBatches": 48
    },
    "randomSeed": {
      "size": "medium",
      "beersCreated": 24,
      "clientsCreated": 30,
      "ordersCreated": 62,
      "batchesCreated": 48
    }
  }
  ```
- **Behaviour**
  - Seeds demo migrations, then generates random data sized to the requested volume.
  - When `styleNames` are supplied the generator preferentially pulls beer styles from that list; duplicates are ignored.
  - Marks the team as `demo` once seeding succeeds.
- **Errors**: `401` unauthenticated, `403` missing membership or super/support role, `404` team missing, `400` malformed payload or no active members.

