# Off-Trade / Marketplace API

## Overview
- **Endpoint Group**: Off-trade marketplace onboarding and customer collection flows.
- **Purpose**: Allow breweries to manage public licensing details, enable off-licence retailers to register, and capture customer collection requests for IndieBrewer storefronts.
- **Availability**: Mixed — shop registration and collection requests are public, licensing update and request listing require authenticated team access.

## Endpoint Summary
| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/offtrade/shops/register` | Register an off-licence retailer (shop) and mint a mock Adyen balance account. |
| `POST` | `/offtrade/teams/:teamId/licensing` | Owners/admins update team AWRS/licensing preferences. |
| `POST` | `/offtrade/collection-requests` | Public submission for customer pickup interest routed to breweries. |
| `GET` | `/offtrade/collection-requests` | Team staff review collection requests with pagination and district summary. |
| `POST` | `/offtrade/collection-requests/:id/retry` | Owners/admins resend notifications for a given request/team pairing. |

## Authentication
- Public endpoints: `/offtrade/shops/register`, `/offtrade/collection-requests`.
- Protected endpoints: `/offtrade/teams/:teamId/licensing`, `/offtrade/collection-requests`, `/offtrade/collection-requests/:id/retry` require a valid session (`Authorization: Bearer <access token>`) and an active membership on the target team (`owner` or `admin` for licensing and retries; any active membership for listing).

## Endpoints

### `POST /offtrade/shops/register`
- **Headers**: `Content-Type: application/json`
- **Body**
```jsonc
{
  "businessName": "Northbank Bottle Shop",
  "tradingName": "Northbank Bottles",
  "companyNumber": "01234567",
  "licenceNumber": "LN/12345/2025",
  "licensingAuthority": "City of Edinburgh Council",
  "postcode": "EH3 9DC",
  "contactName": "Lesley Stewart",
  "contactEmail": "lesley@northbank.example"
}
```
- **Validation**
  - `companyNumber` must match `/^[A-Z0-9]{6,8}$/`; Companies House mock must return `status = active`.
  - `postcode` must match UK formatting; `lookupPostcode` fixture must contain it.
- **Success `201 Created`**
```jsonc
{
  "status": "pendingOnboarding",
  "shopId": "3f98e0a7-2a6f-4e9f-9d4b-5b7d76b2dd0e",
  "adyenAccountId": "adyen_bal_b8483202d5ac"
}
```
- **Side Effects**
  - Inserts row in `off_trade_shops`.
  - Calls mocked Adyen provider to mint `adyenBalanceAccountId`.
- **Error Codes**
  | Status | Body | When |
  | --- | --- | --- |
  | `400` | `{ "code": "OFFTRADE_INVALID_POSTCODE" }` | Postcode fails regex. |
  | `400` | `{ "code": "OFFTRADE_POSTCODE_NOT_FOUND" }` | Postcode not in fixtures. |
  | `400` | `{ "code": "OFFTRADE_INVALID_COMPANY_NUMBER" }` | Company number fails format. |
  | `400` | `{ "code": "OFFTRADE_COMPANY_NOT_FOUND" }` | Fixture missing company record. |
  | `400` | `{ "code": "OFFTRADE_COMPANY_NOT_ACTIVE" }` | Fixture status not `active`. |

### `POST /offtrade/teams/:teamId/licensing`
- **Headers**: `Authorization`, `Content-Type: application/json`
- **URL Params**: `teamId` *(uuid, required)*
- **Body**
```jsonc
{
  "awrsUrn": "XAW12345678901",
  "hasOffLicence": true,
  "offLicenceNumber": "SC-987654",
  "licensingAuthority": "Falkirk Council",
  "fulfilmentMode": "direct",
  "offTradeContactEmail": "sales@lantern.example",
  "companyNumber": "SC123456"
}
```
- **Validation**
  - `awrsUrn` matches `/^XAW\\d{11}$/`; required when `hasOffLicence = false`.
  - Optional `companyNumber` must pass fixture check and be `active`.
- **Success `200 OK`**
```jsonc
{
  "status": "ok",
  "fulfilmentMode": "direct",
  "awrsVerified": true
}
```
- **Side Effects**
  - Updates `teams` with AWRS/licensing fields.
  - Sets `awrsVerified = true` when URN present and company active.
- **Error Codes**
  | Status | Body | When |
  | --- | --- | --- |
  | `400` | `{ "code": "OFFTRADE_AWRS_REQUIRED" }` | Missing AWRS URN while `hasOffLicence=false`. |
  | `400` | `{ "code": "OFFTRADE_INVALID_COMPANY_NUMBER" }` | Company number format invalid. |
  | `400` | `{ "code": "OFFTRADE_COMPANY_NOT_ACTIVE" }` | Fixture status not `active`. |
  | `401` | `{ "code": "UNAUTHORIZED" }` | No session. |
  | `403` | `{ "code": "FORBIDDEN" }` | User not owner/admin on team. |

### `POST /offtrade/collection-requests`
- **Headers**: `Content-Type: application/json`
- **Body**
```jsonc
{
  "name": "Jordan Black",
  "email": "jordan@example.com",
  "postcode": "FK1 1AA",
  "message": "Looking to stock a rotating keg. Can you deliver on Fridays?",
  "breweries": ["d43c046a-10a1-4f52-bd0a-9bf16f828ab7", "Lantern Brewery"],
  "shopId": "3f98e0a7-2a6f-4e9f-9d4b-5b7d76b2dd0e"
}
```
- **Behaviour**
  1. Enforces rate limit (1 request / 15 minutes per IP).
  2. Normalises postcode and enriches with admin district & geo coords.
  3. Resolves brewery selectors (UUID or case-insensitive name).
  4. Persists `collection_requests` + join rows.
  5. Emails each team with `offTradeContactEmail`, marks join row `notified=true`, and writes an `Activity` with message `offtrade.notification`.
- **Success `201 Created`**
```jsonc
{
  "status": "ok",
  "requestId": 42,
  "notifiedTeams": ["d43c046a-10a1-4f52-bd0a-9bf16f828ab7"]
}
```
- **Error Codes**
  | Status | Body | When |
  | --- | --- | --- |
  | `400` | `{ "code": "OFFTRADE_INVALID_POSTCODE" }` | Postcode fails regex. |
  | `400` | `{ "code": "OFFTRADE_POSTCODE_NOT_FOUND" }` | Fixture lookup fails. |
  | `404` | `{ "code": "OFFTRADE_SHOP_NOT_FOUND" }` | Optional `shopId` unknown. |
  | `404` | `{ "code": "OFFTRADE_TEAMS_NOT_FOUND" }` | No breweries resolved from selectors. |
  | `415` | `{ "code": "UNSUPPORTED_MEDIA_TYPE" }` | Missing `application/json`. |
  | `429` | `{ "code": "OFFTRADE_RATE_LIMITED" }` | Rate limit exceeded. |

### `GET /offtrade/collection-requests`
- **Headers**: `Authorization`
- **Query Params**
  - `teamId` *(uuid, required)*
  - `district` *(string, optional)* — Filter by admin district.
  - `status` *(enum: `pending`, `notified`, optional)* — Join row notification status.
  - `page` *(int, default 1)*, `pageSize` *(int, default 25, max 200)*
  - `sort` *(enum: `createdAt`, `district`, default `createdAt`)* with optional `direction` (`asc`/`desc`).
- **Success `200 OK`**
```jsonc
{
  "page": 1,
  "pageSize": 25,
  "total": 3,
  "pages": 1,
  "sort": "createdAt",
  "direction": "desc",
  "districts": [
    { "district": "Falkirk", "requests": 2, "uniqueTeams": 1 }
  ],
  "requests": [
    {
      "id": 42,
      "postcode": "FK1 1AA",
      "district": "Falkirk",
      "message": "Looking to stock a rotating keg. Can you deliver on Fridays?",
      "teamsNotified": ["Lantern Brewery"],
      "createdAt": "2025-05-30T08:20:11.000Z",
      "status": "pending",
      "notifiedAt": null
    }
  ]
}
```
- **Notes**
  - Results are scoped to the requesting team.
  - `districts` aggregates pending/notified counts per admin district.
- **Error Codes**
  | Status | Body | When |
  | --- | --- | --- |
  | `401` | `{ "code": "UNAUTHORIZED" }` | No session. |
  | `403` | `{ "code": "FORBIDDEN" }` | User not a member of `teamId`. |

### `POST /offtrade/collection-requests/:id/retry`
- **Headers**: `Authorization`, `Content-Type: application/json`
- **URL Params**: `id` *(integer, required)* — collection request ID.
- **Body**
```jsonc
{
  "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7"
}
```
- **Behaviour**
  1. Validates membership (owner or admin) on the provided team.
  2. Fetches the join row for the request/team and ensures `offTradeContactEmail` is configured.
  3. Replays the notification email via the mock mailer, marks `notified = true`, and stamps `notifiedAt = now()`.
  4. Logs an `Activity` entry with message code `offtrade.notification.retry` for auditability.
- **Success `200 OK`**
```jsonc
{
  "status": "resent",
  "notifiedAt": "2025-05-30T09:15:00.000Z"
}
```
- **Error Codes**
  | Status | Body | When |
  | --- | --- | --- |
  | `400` | `{ "code": "OFFTRADE_CONTACT_EMAIL_MISSING" }` | Target team lacks an `offTradeContactEmail`. |
  | `401` | `{ "code": "UNAUTHORIZED" }` | No session. |
  | `403` | `{ "code": "FORBIDDEN" }` | User is not an owner/admin on the team. |
  | `404` | `{ "code": "OFFTRADE_REQUEST_NOT_FOUND" }` | Request/team pair not found. |

## Rate Limiting & Idempotency
- `/offtrade/collection-requests` applies a simple in-memory limiter (1 submission per IP every 900 seconds). Horizontal scaling will require a Redis-backed implementation.
- Retrying notifications is not rate-limited; the Admin UI should debounce repeated clicks.
- Other endpoints rely on standard platform protections only.

## Background Jobs
- `tsx scripts/offtrade/daily-summary.ts` aggregates `collection_request_teams` rows with `notified = false`, emails per-team summaries, and marks them as notified. Schedule with cron or DigitalOcean App Platform jobs (recommended daily at 07:00 local time).

## Configuration
- `ADYEN_MOCK_DELAY_MS` (default `0`) introduces artificial delay for mocked Adyen calls to mimic real-world latency.
- `POSTCODES_IO_BASE_URL` optionally overrides the default `https://api.postcodes.io/postcodes/` endpoint used for postcode enrichment.

## Changelog
| Date | Author | Change |
| --- | --- | --- |
| 2025-05-30 | Agent | Initial draft covering `/offtrade` module. |
| 2025-05-31 | Agent | Added notification retry endpoint and updated response contracts. |
