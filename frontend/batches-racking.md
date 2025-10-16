# Batch Racking (`/batches/:batchId/racking`)

## Purpose
- Guide operators through distributing batch volume into configured containers, capturing packaged quantities, and handling wastage.
- Provide real-time visibility into remaining volume, packaged totals, and container mix for the selected batch.

## Data & Dependencies
- Fetches batch details (`GET /batches/:id`), team containers (`GET /containers`), pricebooks, and packaging lots via `packagingService` helpers.
- Requires access token with team membership; packaging mutations call `POST /packaging` (and related updates) under role checks.

## Key Interactions
- Breadcrumb header shows batch context with quick links back to batch detail and listing.
- Racking form lets users select container, input quantity, optionally adjust packaged date, and submit; validation prevents negative or excessive entries.
- Keg rows include a *Returnable* toggle so operators can flag one-way vs. returnable containers; changes persist immediately to the team container via `PATCH /containers/:id`.
- Containers table summarises existing packaged lots with yield, dates, best-before, tracked units, and access to edit/cancel dialogs.
- Remaining/available volume widgets track total packaged vs. actual volume, highlighting deficits.
- Dialog flows cover editing existing lots, managing wastage for tracked units, and printing labels.
- Loading states cover batch, container, and packaging fetches individually; errors surface via snackbars and inline alerts.
