# Tools – DB Browser (`/tools/db-browser`)

## Purpose
- Give super user team members a read-only view of production database tables for diagnostics and support triage.
- Consolidate table selection, column filtering, and pagination into a single interface so operators do not need direct database access.

## Access & Permissions
- Navigation item, landing card, and page content appear only when the current membership has `teamRoleType === "su"`.
- Non-super users attempting to load the page are redirected back to `/tools`.

## Layout
- Split layout: left column (~30% width on desktop) lists tables from the `public` schema along with row-count pills; right column houses the search controls and data preview.
- Breadcrumb trail keeps context (`Dashboard → Tools → DB Browser`), followed by a read-only notice.
- Right column stacks two cards: search/filter form on top and a results table with pagination beneath.

## Key Interactions
- Selecting a table resets pagination and clears search filters before requesting rows via `dbBrowserService.fetchRows`.
- Search form requires both a column (populated from the latest metadata) and a term; submitting triggers a re-fetch, while Reset clears filters and reloads the first page.
- Results render in an MUI table with sticky headers, displaying JSON-serialised values (nulls shown as `—`). `TablePagination` reflects backend `total`, `page`, and `pageSize`.
- Loading states display a spinner and helper copy, and API errors surface through an inline `Alert`.
- A timestamp at the bottom reflects the most recent fetch using the active locale.

## Data & Dependencies
- `dbBrowserService.listTables` → `GET /tools/db/tables` to populate the left-hand list.
- `dbBrowserService.fetchRows` → `GET /tools/db/tables/:table/rows` (with `page`, `pageSize`, optional `searchColumn`/`searchTerm`) to retrieve column metadata and row data.
- Uses the global auth token; relies on existing unauthorised handler to broadcast `brewski:unauthorized` when a 401 is returned.
