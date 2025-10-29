# Settings

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/settings` | Retrieve team profile plus billing/payment defaults. |
| `PUT` | `/settings` | Update team settings (owner/admin only). |
| `GET` | `/settings/storage/state` | Issue signed state for third-party storage integrations. |
| `GET` | `/settings/storage/dropbox/callback` | Dropbox OAuth callback handler. |
| `GET` | `/settings/storage/google-drive/callback` | Google Drive OAuth callback handler. |

## `GET /settings`
- **Query Parameters**: `teamId` (uuid, required)  
- **Response 200**:
  ```json
  {
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "teamName": "Lantern Brewery",
    "currencySymbol": "£",
    "temperatureUnit": "celsius",
    "locale": "en-GB",
    "obscureBatchCode": false,
    "obscureOrderNumber": false,
    "brewhouseCapacity": 1000,
    "defaultContainers": [
      { "id": "d7f82a16-dadf-4f76-8e4e-19449ac7e81e", "priceMinor": 450, "selected": true },
      { "id": "59ab0f91-2fbf-4d8d-913f-8a5678c2ce61", "selected": false }
    ],
    "billingName": "Lantern Brewery Ltd",
    "billingAddress": "1 Brew Street, London",
    "vatNumber": "GB123456789",
    "paymentDetails": "Bank transfer preferred",
    "invoiceTerms": "Payment due within 14 days",
    "defaultPaymentTermsAmount": 14,
    "defaultPaymentTermsUnit": "days",
    "deposits": {
      "keg": { "enabled": true, "amountMinor": 2500 },
      "cask": { "enabled": false, "amountMinor": null }
    },
    "dropboxConnected": false,
    "dropboxExpiresAt": null,
    "googleDriveConnected": false,
    "googleDriveExpiresAt": null,
    "location": {
      "town": "Bristol",
      "country": "GB"
    },
    "info": {
      "notes": "Reserved for future use",
      "publicDescription": "Wild-fermented saisons brewed in Bristol.",
      "publicEmail": "sales@lantern.example",
      "publicTelephone": "+44 20 7946 0992",
      "publicWebsite": "https://lantern.example/",
      "soldByDisclaimer": "Sold and shipped by Lantern Brewery Ltd.",
      "socialLinks": {
        "instagram": "https://instagram.com/lanternbrew",
        "tiktok": "https://www.tiktok.com/@lanternbrew"
      }
    },
    "awrsUrn": "XAW12345678901",
    "awrsVerified": true,
    "hasOffLicenceShipping": true,
    "offLicenceApproved": true
  }
  ```

## `PUT /settings`
- **Body** (partial updates allowed):
  ```json
  {
    "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
    "currencySymbol": "€",
    "locale": "de-DE",
    "obscureBatchCode": true,
    "obscureOrderNumber": true,
    "defaultPaymentTermsAmount": 30,
    "defaultPaymentTermsUnit": "days",
    "deposits": {
      "keg": { "enabled": true, "amountMinor": 2500 },
      "cask": { "enabled": null, "amountMinor": null }
    },
    "awrsUrn": "XAW12345678901",
    "hasOffLicenceShipping": true,
    "offLicenceApproved": true,
    "info": {
      "publicDescription": "Wild-fermented saisons brewed in Bristol.",
      "publicEmail": "sales@lantern.example",
      "publicTelephone": "+44 20 7946 0992",
      "publicWebsite": "https://lantern.example/",
      "soldByDisclaimer": "Sold and shipped by Lantern Brewery Ltd.",
      "socialLinks": {
        "instagram": "https://instagram.com/lanternbrew"
      }
    },
    "defaultContainers": [
      { "id": "d7f82a16-dadf-4f76-8e4e-19449ac7e81e", "priceMinor": 450, "selected": true }
    ]
  }
  ```
- **Notes**:
  - `teamName` can be updated here or via `PATCH /teams/:teamId`.
  - `location` expects ISO 3166-1 alpha-2 country codes (`country`) and freeform town/city names.
  - `info` controls the public shop profile. `publicDescription` (≤ 650 chars) and `publicEmail` must be supplied; `publicTelephone`, `publicWebsite`, and `soldByDisclaimer` are optional. Social links accept `twitter`, `facebook`, `instagram`, `youtube`, `tiktok`, `threads` keys and are only persisted when they validate as `https://` URLs.
  - `awrsUrn` is required for trading teams; providing a new value resets `awrsVerified` to `false`. `hasOffLicenceShipping` combined with `offLicenceApproved` drives the storefront badge (“Can sell direct” vs “Ships to approved locations & wholesale”).
  - `deposits` customise keg/cask deposit defaults. Provide `null` for `enabled` or `amountMinor` to fall back to Brewski-wide defaults; otherwise supply explicit toggles and per-container prices in minor units.
- **Response 200**:
  ```json
  {
    "settings": {
      "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
      "teamName": "Lantern Brewery",
      "currencySymbol": "€",
      "locale": "de-DE",
      "obscureBatchCode": true,
      "obscureOrderNumber": true,
      "billingName": "Lantern Brewery Ltd",
      "billingAddress": "1 Brew Street, London",
      "vatNumber": "GB123456789",
      "paymentDetails": "Bank transfer preferred",
      "invoiceTerms": "Payment due within 14 days",
      "defaultPaymentTermsAmount": 30,
      "defaultPaymentTermsUnit": "days",
      "deposits": {
        "keg": { "enabled": true, "amountMinor": 2500 },
        "cask": { "enabled": null, "amountMinor": null }
      },
      "defaultContainers": [
        { "id": "d7f82a16-dadf-4f76-8e4e-19449ac7e81e", "priceMinor": 450, "selected": true }
      ],
      "dropboxConnected": false,
      "dropboxExpiresAt": null,
      "googleDriveConnected": false,
      "googleDriveExpiresAt": null,
      "location": {
        "town": "Bristol",
        "country": "GB"
      },
      "info": {
        "notes": "Reserved for future use",
        "publicDescription": "Wild-fermented saisons brewed in Bristol.",
        "publicEmail": "sales@lantern.example",
        "publicTelephone": "+44 20 7946 0992",
        "publicWebsite": "https://lantern.example/",
        "soldByDisclaimer": "Sold and shipped by Lantern Brewery Ltd.",
        "socialLinks": {
          "instagram": "https://instagram.com/lanternbrew",
          "tiktok": "https://www.tiktok.com/@lanternbrew"
        }
      },
      "awrsUrn": "XAW12345678901",
      "awrsVerified": true,
      "hasOffLicenceShipping": true,
      "offLicenceApproved": true,
      "updatedAt": "2025-02-04T12:22:00.000Z"
    }
  }
  ```
- **Errors**: 403 if caller is not owner/admin, 404 if team missing.  
- **Batch code preferences**: Toggle `obscureBatchCode` to have the API generate five-character alphanumeric batch codes whenever `batchCode` is omitted during creation. When disabled (default), autogenerated codes use the `BATCH-YYYYMMDD-XXXX` pattern.
- **Order number preferences**: Toggle `obscureOrderNumber` to randomise order numbers (`ORD-YYYYMMDD-XXXX`) whenever one isn’t supplied. When disabled (default), orders receive sequential `ORD-00001` style identifiers.

## `GET /settings/storage/state`
- **Auth**: Bearer token (owner/admin).  
- **Query Parameters**: `teamId` *(uuid, required)*  
- **Response 200**:
  ```json
  {
    "state": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
  ```
  Use the signed `state` value when kicking off Dropbox/Google Drive OAuth flows.

## `GET /settings/storage/dropbox/callback`
- **Auth**: Public OAuth redirect; validated via `state` token.  
- **Query Parameters** (from Dropbox OAuth redirect):
  - `state` *(required)* – signed token produced by `/settings/storage/state`
  - `access_token`, `refresh_token`, `expires_in` *(optional)*
- **Behaviour**: Stores tokens against the team and returns an HTML success message.  
- **Errors**: 400 invalid payload/state, 403 unauthorized state, 500 on storage failure.

## `GET /settings/storage/google-drive/callback`
- Same contract as the Dropbox callback but persists Google Drive tokens.
