# Batches (`/batches`)

## Purpose
- List brewing runs for the active team, giving operators a quick read on state, planned/actual volumes, and beer metadata.
- Provide entry points to edit batches, generate fermenter sheets, or jump to batch-specific workflows.

## Data & Dependencies
- Pulls `GET /batches` with pagination, optional beer filters, and state filters derived from query params.
- Depends on authenticated team membership; access token is required for edits, sheet exports, and dialog actions.

## Key Interactions
- Toolbar exposes status filters (All/Active/Draft/Finished), per-beer filters, a beer-name search that forwards `search=` to `GET /batches`, CSV export, and a “New batch” action.
- Grid rows render badge, beer name/style, batch code/number, state, ABV, volume metrics, rating, and quick actions (open detail, edit, fermenter sheet).
- New/edit batch dialog enables fast adjustments without leaving the list; closing refreshes the table.
- Fermenter sheet modal generates printable brew sheets via `FermenterSheetDialog`.
- Inline alerts communicate load failures; empty states clarify when no batches match the current filter.
- Server pagination runs through the shared footer: the 10/25/50/100 selector stores its preference in `brewski.pagination.pageSize`, the “Showing X–Y of Z / Page X of Y” summary stays pinned under the grid, and the chevron-plus dropdown cluster allows direct jumps to higher page numbers without extra scrolling.
