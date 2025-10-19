# Settings – Global Email Templates (`/settings/email-templates/global`)

## Purpose
- Provide super-user operators with a dedicated workspace for Brewski-wide templates (verification, password reset, onboarding, memos).
- Allow safe editing, reverting, and testing of global templates without exposing the controls to regular teams.

## Data & Permissions
- Loads templates via `GET /email-templates?scope=global`; the API enforces super-user membership.
- Saving uses `PUT /email-templates/:identifier` with global scope, restricted to super users.
- “Revert to default” calls `DELETE /email-templates/:identifier`; defaults are sourced from the file-backed registry.
- “Send test email” posts to `/email-templates/:identifier/test`, which now validates super-user access before queueing a preview message.

## UI & Interactions
- Shares the same card UI as the team page: template selector, subject/HTML/text editors, metadata sidebar, and variable chips.
- All actions are enabled for super users; the page redirects back to `/settings` if accessed without the required membership.
- Test sends deliver to the signed-in operator using mock context so they can confirm placeholders and the unsubscribe link check before publishing.
