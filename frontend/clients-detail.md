# Client Detail (`/clients/:clientId`)

## Purpose
- Present a single client’s profile, contact list, address book, and ordering context for account managers.
- Highlight deposit balances so finance teams can see available credit or outstanding liability at a glance.

## Data & Dependencies
- Fetches the client record via `clientsService.get(clientId, token)` which returns contact list, address book, and deposit summary (`client.deposits.summary`).
- Pulls team currency symbol with `settingsService.fetch(teamId, token)` to format deposit values consistently with other finance views.
- Reuses dialogs from the existing client workflow to manage contacts, addresses, and client metadata.

## Key Interactions
- Metric strip shows total orders, last order, payment terms, and the deposit ledger balance (positive = liability, negative = credit) using the team currency.
- “New order” CTA opens the standard order creation dialog prefilled with the client.
- Contacts/address cards support create/edit/delete via modal forms; confirmation prompts guard deletions.
- When the deposit summary is unavailable, the UI falls back to a placeholder string rather than showing stale values.
