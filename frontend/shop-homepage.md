# Shop – Homepage (`/shop/homepage`)

## Purpose
- Reserved area for super user / admin teams to curate marketplace homepage content.

## Data & Dependencies
- Access limited to teams flagged as super users or platform admins; operations call the authenticated shop APIs (`/shop/homepage-promotions*`, `/shop/teams/search`).
- Image uploads pass through the promotion uploader (5 MB limit, resized server-side to 1300 px width).

## Key Interactions
- Breadcrumbs allow navigation back to Dashboard or Shop overview.
- “Team preview” card lets operators search for a team, choose the promotion start date/time, upload the hero image, and schedule (or edit) a promotion.
- “Team preview” card lets operators search for a team, choose the promotion start date/time, upload the hero image, and schedule (or edit) a promotion (with fields for hero titles/descriptions and image accessibility copy).
- Scheduled promotions appear beneath the form; edit/delete actions sit behind a 3-dot menu consistent with the beers grid.
- The card surfaces the fallback team (oldest team by created date) when no promotions exist so the homepage always has a featured brewery.
- Secondary card remains a placeholder for future homepage content tooling.
