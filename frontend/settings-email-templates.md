# Settings – Email Templates (`/settings/email-templates`)

## Purpose
- Allow team owners/admins to manage the email templates used for client communications (invoices, newsletters, etc.).
- Surface a shortcut for super users to the dedicated global template management page at `/settings/email-templates/global`.

## Data & Permissions
- Fetches team template metadata via `GET /email-templates` with the active `teamId`.
- Saving uses `PUT /email-templates/:identifier`; reverting calls `DELETE /email-templates/:identifier`.
- “Send test email” posts to `/email-templates/:identifier/test` and delivers a sample to the current user’s email address, using mock context data.
- Requires owner/admin membership for the active team. Super-user access to Brewski-wide templates now lives at `/settings/email-templates/global`.

## UI & Interactions
- Dropdown selector lists available templates (label pulled from registry). Selecting a template fills the subject/HTML/text editors.
- Side panel displays available variables (`{{variable}}` chips), the current source (custom vs default), last updated timestamp, and marketing category (where applicable).
- Actions:
  - **Save template** – persists edits; snackbar feedback on success/failure.
  - **Revert to default** – deletes the override and reloads the default file.
  - **Send test email** – dispatches a templated email to the signed-in user; disabled while a request is in flight.
- The card hides when no team is selected. Global templates are managed on the dedicated super-user page.
