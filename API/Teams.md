---
id: api.teams
title: Teams
section: api
audience: [public]
tags: [api, teams, logo, members, owner]
endpoints: ["POST /teams", "POST /teams/:teamId/logo", "GET /teams/:teamId/logo", "DELETE /teams/:teamId/logo", "DELETE /teams/:teamId/members/:userId", "POST /teams/:teamId/members/:userId/owner"]
---

# Teams

## Summary

Public API reference for Teams. Covers POST /teams, POST /teams/:teamId/logo, GET /teams/:teamId/logo, DELETE /teams/:teamId/logo.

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
    "obscureBatchCode": true,
    "obscureOrderNumber": true,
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
      "obscureBatchCode": true,
      "obscureOrderNumber": true,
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
- Enables `obscureBatchCode` and `obscureOrderNumber` so new teams start with anonymised identifiers.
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
