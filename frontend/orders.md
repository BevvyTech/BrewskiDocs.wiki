# Orders (`/orders`)

## Purpose
- Provide operations teams with a live view of orders across the active team, including payment state and dispatch progress.
- Offer quick access to create new orders and drill into order detail without leaving the list.

## Data & Dependencies
- Fetches paginated results from `ordersService.list(teamId, token, options)`; query string filters (`status`, `state`, `dispatchStatus`) map directly to API params.
- Enriches client contact columns by resolving missing email/phone via `clientsService.list` once per session.
- Persists pagination state per team in `localStorage` (`orders-pagination-<teamId>`) so operators return to the same page size.

## Key Interactions
- Toolbar exposes column, filter, export controls, a client-name search (`GET /orders?search=`), plus an “Add order” button (guarded by auth).
- The “New order” dialog surfaces a searchable client autocomplete; launching it from the Clients list pre-selects the clicked row so operators can confirm details without retyping.
- If any due invoices are present in the current list, the toolbar shows a “Send invoice reminders” CTA (left of “New order”); clicking it keeps the current view and shows a “Coming soon” info toast.
- Fully paid orders display a “Paid” badge in the due-date column; due dates and countdowns remain for all other invoices.
- Inline menus allow updating order status or dispatch status; reverting a Confirmed order to Draft, restoring a Cancelled order, and cancelling an order prompt confirmation before the API call, and optimistic updates roll back if requests fail.
- Rows are clickable; non-interactive clicks navigate to `/orders/:orderId` carrying order number and client name as state.
- Server-side pagination keeps DataGrid row count in sync with API totals for smooth navigation across large datasets.
- Loading is handled via the DataGrid `loading` overlay; the page does not render an extra top loading bar.
- The footer below the grid now uses the shared pagination component so the 10/25/50/100 selector writes to the global `brewski.pagination.pageSize` cookie, exposes the page-jump dropdown between chevrons, and keeps the “Showing X–Y of Z / Page X of Y” summary locked to one line.
