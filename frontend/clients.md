# Clients List (`/clients`)

## Purpose
- Provide account managers with a searchable, paginated directory of clients for the active team.
- Offer quick access to contact details and launch points for new orders or deeper profile management.

## Data & Dependencies
- Loads client summaries via `clientsService.list(teamId, token)`; the response now includes shared flags (`isWholesale`, `managedAccount`), per-team metadata, order counts, and last-order timestamps.
- Auth context supplies the active team ID and access token; pagination state is cached in `localStorage` (`clients-pagination`) so the grid remembers page size per user.
- Row actions delegate to other modules: editing opens the shared client dialog, while order creation launches the standard `AddOrderDialog`.

## Key Interactions
- Toolbar includes name/email search feeding `GET /clients?search=`, alongside column/filter/export controls and the “New client” action.
- Each row shows primary contact email/phone plus status chips: “Wholesale” indicates shareable accounts, “Managed” marks view-only records, while “Unmanaged” flags brewery-controlled entries. Private individuals receive an extra “Private” badge.
- The “Type” column centers its chips and stacks them with a 12 px gap so category + managed state pills sit together even on taller rows.
- Managed clients disable the edit/delete grid actions and surface a tooltip + status chip signalling the restriction.
- The “New order” button on each row opens the order workflow prefilled with the selected client.
- Built-in filters (toolbar chips) and column sorting continue to work; when the API fetch fails the page displays an error alert and hides stale data.
