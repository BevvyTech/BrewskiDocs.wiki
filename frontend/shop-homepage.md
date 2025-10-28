# Shop – Homepage (`/shop/homepage`)

## Purpose
- Reserved area for super user / admin teams to curate marketplace homepage content.

## Data & Dependencies
- Access limited to teams flagged as super users or platform admins; operations call the authenticated shop APIs (`/shop/homepage-promotions*`, `/shop/teams/search`, `/shop/homepage-hero`).
- Promotion images are capped at 5 MB and resized to 1300 px width; hero artwork supports up to 8 MB, must be at least 770 px tall, and is downscaled to 770 px height (with a warning when the upload isn’t 1920 px wide) before persisting as JPEG for the public `/public/hero` consumer.

## Key Interactions
- Breadcrumbs allow navigation back to Dashboard or Shop overview.
- “Team preview” card lets operators search for a team, choose the promotion start date/time, upload the hero image, and schedule (or edit) a promotion.
- Left column configures two platform-wide elements:
  - Notice strip toggles the small banner above the shop (enable switch, message text, optional link) via platform settings.
  - Hero editor captures category, title, message copy, theme (`dark`/`light`), optional call-to-action (text + link), display duration (seconds each slide stays visible), and a large hero image (previewed inline, replaceable before saving).
- Saved hero slides appear in a table beneath the editor—operators can review the category, title, and last update timestamp, load an entry back into the form for edits, delete unused slides with confirmation, and bump slides up or down with compact icon buttons to adjust the carousel order.
- Text styling controls live alongside the hero copy: toggle whether the overlay needs a background, pick between light/dark overlays at 15% or 85% alpha (selector stays visible but disabled until the toggle is on), and select a mandatory text colour.
- Scheduled promotions appear beneath the form; edit/delete actions sit behind a 3-dot menu consistent with the beers grid, and the summary badges surface the stored background scheme and text colour using the locale strings.
- Exactly one promotion is marked as the default fallback; it carries a “Default” pill, exposes a “Make default” action for non-default entries, and hides the delete option for the active default.
- The card surfaces the fallback team (oldest team by created date) when no promotions exist so the homepage always has a featured brewery.
