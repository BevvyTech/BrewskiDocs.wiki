# Shop – Homepage (`/shop/homepage`)

## Purpose
- Reserved area for super user / admin teams to curate marketplace homepage content.

## Data & Dependencies
- Access limited to teams flagged as super users or platform admins; operations call the authenticated shop APIs (`/shop/homepage-promotions*`, `/shop/teams/search`).
- Image uploads pass through the promotion uploader (5 MB limit, resized server-side to 1300 px width).

## Key Interactions
- Breadcrumbs allow navigation back to Dashboard or Shop overview.
- “Team preview” card lets operators search for a team, choose the promotion start date/time, upload the hero image, and schedule (or edit) a promotion.
- Left column configures the homepage notice strip (enable toggle, message text, and optional link) and still carries a placeholder card for the forthcoming Hero piece editor.
- Text styling controls live alongside the hero copy: toggle whether the overlay needs a background, pick between light/dark overlays at 15% or 85% alpha (selector stays visible but disabled until the toggle is on), and select a mandatory text colour.
- Scheduled promotions appear beneath the form; edit/delete actions sit behind a 3-dot menu consistent with the beers grid, and the summary badges surface the stored background scheme and text colour using the locale strings.
- Exactly one promotion is marked as the default fallback; it carries a “Default” pill, exposes a “Make default” action for non-default entries, and hides the delete option for the active default.
- The card surfaces the fallback team (oldest team by created date) when no promotions exist so the homepage always has a featured brewery.
