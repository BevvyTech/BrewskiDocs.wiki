# Beers List (`/beers`)

## Purpose
- Provide team members with a paginated catalogue of every beer definition, including state and badge metadata.
- Serve as the launch point for creating new beers or drilling into existing records.

## Data & Dependencies
- Queries `GET /beers` with team, pagination, sort, and state params stored in local storage (`beers-filter` key).
- Relies on the authenticated membership and active team context; missing team access renders an alert instead of a grid.

## Key Interactions
- Toolbar supports status filtering (All/Active/Disabled), server-backed text search (hits `GET /beers?search=` to match name/style), column visibility controls, filter panel, CSV export, and a “New beer” action.
- Data grid rows display avatar/badge, core metadata, state, batch counts, and per-row action menu (edit, change active/inactive, open detail, start new batch, open documents).
- State changes propagate via `BeerStateMenu`, reflecting updates without a full reload; the edit dialog now mirrors the detail view with BJCP (plus custom `X` Sours) style family → category/substyle selection before saving, and the same modal also covers new batch creation from the list.
- Creating a beer now prompts for an inventory mode (managed or manual); the selector honours the team’s operating mode so strict teams are locked to managed while shop-only teams default to manual.
- The AI sidebar can launch “New beer” with a `prefill` payload, so pasted website copy is converted to JSON and applied to the dialog before the user confirms.
- Follow-up corrections such as “it’s called …” update the in-flight prefill (name/style) without having to restart the dialog manually.
- Empty and error states surface inline messages; loading is indicated with grid skeletons.
- The shared pagination footer sits under the grid, forcing the summary text onto one line, persisting the 10/25/50/100 rows-per-page preference via `brewski.pagination.pageSize`, and exposing the compact chevron + page-jump selector so admins can move directly to any page.
