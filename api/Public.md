# Public Catalogue

Brewski exposes a read-only surface for marketing/landing pages. These endpoints do not require authentication, but only return data for teams that have enabled their public site.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/public/teams` | List all teams that have a public presence. |
| `GET` | `/public/:identifier` | Fetch the public profile for a team (slug or UUID). |
| `GET` | `/public/:identifier/logo` | Redirect to the team logo asset when it is publicly visible. |
| `GET` | `/public/:identifier/beers/:beerId/gallery` | Return public gallery images for a specific beer. |
| `GET` | `/public/team-promotion` | Fetch the currently promoted team, promotion image, and latest beers. |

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

## `GET /public/:identifier/beers/:beerId/gallery`
- **Path Parameters**
  - `identifier`: Team UUID or public slug (case-insensitive).
  - `beerId`: Beer UUID. Only beers marked as `showPublic` and `active` are returned.
- **Response 200**
  ```json
  {
    "team": {
      "id": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
      "name": "Lantern Brewery",
      "slug": "lantern-brewery",
      "currencySymbol": "£",
      "locale": "en-GB"
    },
    "beerId": "9c3b06ff-8e52-4169-b35a-b80fc0e4dab7",
    "count": 2,
    "gallery": [
      {
        "id": "5ddf8e2a-7ad9-47c2-8a62-1a68fa3ada72",
        "imageUrl": "https://assets.brewskiapp.com/public/beer-9c3/gallery/pour.png",
        "thumbnailUrl": "https://assets.brewskiapp.com/public/beer-9c3/gallery/pour-thumb.png",
        "iconUrl": "https://assets.brewskiapp.com/public/beer-9c3/gallery/pour-thumb.png",
        "tag": "keg",
        "caption": "Freshly poured pint",
        "position": 0,
        "createdAt": "2025-03-31T15:07:18.012Z",
        "updatedAt": "2025-03-31T15:07:18.012Z"
      }
    ]
  }
  ```
- **Errors**
  - `404` when:
    - The team identifier does not resolve to a public team.
    - The beer does not belong to the team, is inactive, or is not marked `showPublic`.
- **Notes**
  - Results are ordered by gallery `position` and creation time.
  - `thumbnailUrl`/`iconUrl` point to a 160×160 rendition suitable for cards or grids; `imageUrl` remains the full 1024×1024 asset.

## `GET /public/team-promotion`
- **Behaviour**: Returns the brewery currently scheduled for the shop homepage. The endpoint automatically resolves the active promotion (or the next upcoming one). If no promotions exist, it falls back to the oldest team in the database so the homepage always has content.
- **Response 200**:
  ```json
  {
    "team": {
      "id": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
      "name": "Lantern Brewery",
      "slug": "lantern-brewery",
      "logoUrl": "https://assets.brewskiapp.com/logos/d43c046a.png",
      "imageUrl": "https://assets.brewskiapp.com/promotions/d43c046a-home.png",
      "imageTitle": "Lantern rooftop pour",
      "imageDescription": "Hazy saison poured at sunset on the taproom roof.",
      "mainTitle": "Featured brewery",
      "mainDescription": "Lantern Brewery leads our spring showcase with farmhouse ales and oak-aged specialties.",
      "startsAt": "2025-04-01T08:00:00.000Z",
      "isFallback": false,
      "beers": [
        {
          "id": "9c3b06ff-8e52-4169-b35a-b80fc0e4dab7",
          "name": "Summer Saison",
          "style": "Farmhouse ale",
          "description": "Zesty saison fermented warm with Brett.",
          "slug": "summer-saison",
          "badgeImageUrl": "https://assets.brewskiapp.com/badges/9c3b06ff.png",
          "createdAt": "2025-03-21T12:14:31.000Z",
          "updatedAt": "2025-03-21T12:14:31.000Z"
        }
      ]
    }
  }
  ```
  - `imageUrl` is `null` when the record is the fallback team (no explicit promotion on file).
  - `isFallback=true` indicates the response was derived from the oldest team rather than a scheduled promotion.
- **Errors**: Always returns `200`; the payload carries `team: null` when no public teams exist.
- **Notes**
  - `imageTitle`/`imageDescription` stem from the promotional hero card (useful for alt text and captions).
  - `mainTitle`/`mainDescription` surface the headline copy configured in the admin UI; consumers can safely fall back to the team name if these are `null`.
