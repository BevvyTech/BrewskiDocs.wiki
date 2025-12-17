---
id: api.packaging
title: Packaging
section: api
audience: [public]
tags: [api, packaging]
endpoints: ["GET /packaging", "POST /packaging", "PATCH /packaging/:id"]
---

# Packaging

## Summary

Public API reference for Packaging. Covers GET /packaging, POST /packaging, PATCH /packaging/:id.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/packaging` | List packaging lots for a batch, including container details and unit counts. |
| `POST` | `/packaging` | Create a packaging lot for a batch. Keg/cask lots auto-create packaged unit rows. |

## `POST /packaging`
- **Auth**: Bearer token; caller must belong to the batch’s team.
- **Body**
  ```jsonc
  {
    "batchId": "b2410...",
    "containerId": "4fb3...",
    "yieldQuantity": 18,
    "packagedOn": "2025-02-14",          // optional, defaults to today's date
    "bestBeforeDate": "2025-06-14",      // optional, defaults to container defaultBbeMonths when unset
    "labelPayload": {                    // optional JSON payload echoed back in the response
      "beerName": "Lantern Pale",
      "abv": "4.6%",
      "batchCode": "LP-104"
    }
  }
  ```
- **Response 201**
  ```json
  {
    "lot": {
      "id": "lot-9041...",
      "batchId": "b2410...",
      "containerId": "4fb3...",
      "yieldQuantity": 18,
      "packagedOn": "2025-02-14",
      "bestBeforeDate": "2025-06-14",
      "labelPayload": {
        "beerName": "Lantern Pale",
        "abv": "4.6%",
        "batchCode": "LP-104"
      },
      "createdAt": "2025-02-14T11:00:00.000Z",
      "updatedAt": "2025-02-14T11:00:00.000Z"
    },
    "container": {
      "id": "4fb3...",
      "name": "30 L Keg",
      "containerType": "keg",
      "volumeMl": 30000,
      "defaultBbeMonths": 6
    },
    "packagedUnitCount": 18,
    "hasTrackedUnits": true,
    "packagedUnits": [
      {
        "id": "unit-9001...",
        "lotId": "lot-9041...",
        "serialCode": "LOT9041-0001",
        "qrCodeUrl": null,
        "status": "issued",
        "returnedAt": null
      }
    ]
  }
  ```
- **Behaviour & Notes**
  - The caller must be an active member of the batch’s team; otherwise `403 Forbidden` is returned.
  - The batch and container must both belong to the same team. Missing resources return `404 Not Found`.
  - When `packagedOn` is omitted the current date is used. If `bestBeforeDate` is omitted the API applies the container’s `defaultBbeMonths` (if present).
- For `keg` and `cask` containers the API creates one row per packaged unit in `packaged_units` with automatically generated serial codes. Other container types omit unit tracking by default.
- Packaged units report a `status` (`issued`, `returned`, `lost`) and `returnedAt` timestamp so downstream workflows can distinguish reusable containers that have been handed back.
  - A production activity record is created with metadata under the `batch.racking.*` namespace so that racking history surfaces via the activity log APIs.
  - Responses include `packagedUnitCount` and `hasTrackedUnits` so clients can determine whether the lot contains individually tracked containers.

## `GET /packaging`
- **Auth**: Bearer token; caller must belong to the batch’s team.
- **Query Parameters**
  - `batchId` *(uuid, required)* – batches are team-scoped and the caller must be a member.
- **Response 200**
  ```json
  {
    "batchId": "b2410...",
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "results": [
      {
        "lot": {
          "id": "lot-9041...",
          "batchId": "b2410...",
          "containerId": "4fb3...",
          "yieldQuantity": 18,
          "packagedOn": "2025-02-14",
          "bestBeforeDate": "2025-06-14",
          "labelPayload": {
            "beerName": "Lantern Pale",
            "abv": "4.6%",
            "batchCode": "LP-104"
          },
          "createdAt": "2025-02-14T11:00:00.000Z",
          "updatedAt": "2025-02-14T11:00:00.000Z"
        },
        "container": {
          "id": "4fb3...",
          "name": "30 L Keg",
          "containerType": "keg",
        "volumeMl": 30000,
        "defaultBbeMonths": 6
      },
        "packagedUnitCount": 18,
        "hasTrackedUnits": true
      }
    ]
  }
  ```
- **Behaviour & Notes**
  - Results are ordered newest-first by `packagedOn`.
  - Containers that have been deleted since the lot was created return `container: null`.
  - `packagedUnitCount` matches the number of rows in `packaged_units` for the lot (useful for keg/cask tracking).
- `hasTrackedUnits` is `true` when at least one `packaged_units` row exists for the lot.
- Return events are stored in the new `container_returns` table (one row per return action). Each return optionally links to a specific packaged unit and records the credited deposit amount so downstream ledgers can reconcile reusable kegs.

## `PATCH /packaging/:id`
- **Auth**: Bearer token; caller must belong to the batch’s team.
- **Body** (at least one field required)
  ```json
  {
    "yieldQuantity": 16,
    "packagedOn": "2025-02-18",
    "bestBeforeDate": "2025-06-18"
  }
  ```
- **Response 200**
  ```json
  {
    "lot": {
      "id": "lot-9041...",
      "batchId": "b2410...",
      "containerId": "4fb3...",
      "yieldQuantity": 16,
      "packagedOn": "2025-02-18",
      "bestBeforeDate": "2025-06-14",
      "labelPayload": {
        "beerName": "Lantern Pale",
        "abv": "4.6%",
        "batchCode": "LP-104"
      },
      "createdAt": "2025-02-14T11:00:00.000Z",
      "updatedAt": "2025-02-18T09:30:00.000Z"
    },
    "container": {
      "id": "4fb3...",
      "name": "30 L Keg",
      "containerType": "keg",
      "volumeMl": 30000,
      "defaultBbeMonths": 6
    },
    "packagedUnitCount": 18,
    "hasTrackedUnits": true
  }
  ```
- **Behaviour & Notes**
  - Updating `yieldQuantity` is forbidden when the lot already has tracked `packaged_units` and the new quantity would be lower than the number of tracked units; the API responds with HTTP `422` and the message “This racking contains tracked containers, please report wastage.”
  - `packagedOn` accepts ISO 8601 dates; omit the field to leave the original value unchanged.
  - `bestBeforeDate` accepts ISO 8601 dates (or `null` to clear). The API rejects updates where the best-before date is earlier than the racking date.
