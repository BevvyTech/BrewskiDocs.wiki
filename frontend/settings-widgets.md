# Settings – Widgets (`/settings/widgets`)

## Purpose
- Introduce configurable UI widgets that can be embedded across admin views.
- Gives owners/admins a central description of available widget types while gating access for other roles.

## Data & Dependencies
- No remote fetch today beyond auth context; access is restricted to team owners/admins (others are redirected back to `/settings`).
- Gated by feature flag `admin.settings.widgets` (disabled hides the page + nav).
- Strings are sourced from i18n resources (`settings-widgets-*`).

## Key Interactions
- Breadcrumb header links back to dashboard and Settings root.
- Static cards describe the “Listing” and “Item” widget blueprints with supportive copy; future configuration hooks will extend this surface.
- If a non-manager visits, they are immediately navigated away via `<Navigate replace>`.
