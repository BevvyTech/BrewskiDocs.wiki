# Beers Detail (`/beers/:beerId`)

## Purpose
- Central workspace for reviewing and updating a single beer’s specification, public visibility, default pricing, and badge assets.
- Entry point for operational actions tied to the beer (create batches, view recent brews, tweak default container pricing/BBE values).

## Data & Dependencies
- Loads `GET /beers/:beerId` plus supporting fetches for containers, pricebooks, team settings, and recent batch activity.
- Requires active team membership; state updates and badge upload endpoints demand an access token.

## Key Interactions
- Header actions allow editing the beer, creating a new batch, and archiving (pending implementation for archive flow).
- Overview card summarises style, status (with inline toggle), public visibility, ABV/FG, allergens, ingredients, description, and tasting notes with placeholder fallbacks.
- Pricing section lets users manage default container prices, including enabling containers, editing amounts, and persisting changes per container id.
- Badge panel supports uploading/removing badge images and reflects generator status/error messages; interactions respect size/type guards.
- Default BBE section collapses to reveal per-container defaults when configured.
- Sidebar surfaces recent brews via `DashboardRecentBrews`, giving context on latest production runs.
