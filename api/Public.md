# Public Catalogue

Brewski exposes a read-only surface for marketing/landing pages. These endpoints do not require authentication, but only return data for teams that have enabled their public site.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/public/teams` | List all teams that have a public presence. |
| `GET` | `/public/:identifier` | Fetch the public profile for a team (slug or UUID). |
| `GET` | `/public/:identifier/logo` | Redirect to the team logo asset when it is publicly visible. |

## `GET /public/teams`
- **Response 200**:
  ```json
  {
    "teams": [
      {
        "id": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
        "name": "Lantern Brewery",
        "slug": "lantern-brewery",
        "title": "Wild-fermented saisons",
        "subtitle": "Small batches, big flavour",
        "currencySymbol": "£",
        "logoUrl": "https://assets.brewskiapp.com/logos/d43c046a.png",
        "location": { "town": "Bristol", "country": "GB" }
      }
    ]
  }
  ```
  - `location` is included when the team has provided town/country details in Settings.

## `GET /public/:identifier`
- **Path Parameters**: `identifier` is either the team UUID or the public slug (case-insensitive).
- **Response 200**:
  ```json
  {
    "team": {
      "id": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
      "name": "Lantern Brewery",
      "locale": "en-GB",
      "currencySymbol": "£",
      "slug": "lantern-brewery",
      "location": { "town": "Bristol", "country": "GB" },
      "publicSite": {
        "title": "Wild-fermented saisons",
        "subtitle": "Small batches, big flavour",
        "backgroundColor": "#FFFFFF",
        "textColor": "#111827",
        "useTeamLogo": true,
        "logoBackgroundColor": "#FFFFFF",
        "logoCornerRadius": 5,
        "showPrices": false,
        "pricebookId": null
      },
      "logoUrl": "https://assets.brewskiapp.com/logos/d43c046a.png"
    }
  }
  ```
  - `logoUrl` is only populated when the team has chosen to expose their logo publicly.

## `GET /public/:identifier/logo`
- **Behaviour**: Issues a `302` redirect to the stored logo asset when one is available and the public site is configured to display it.
- **Errors**: `404` if the team has not enabled their public site or no logo is available.

> ℹ️ Public endpoints never surface private billing/payment data—only the fields required by the marketing site (name, localisation, logo, and themed copy).
