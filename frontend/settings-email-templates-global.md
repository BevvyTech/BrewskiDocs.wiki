# Settings – Global Email Templates (`/settings/email-templates/global`)

## Purpose
- Provide super-user operators with a dedicated workspace for Brewski-wide templates (verification, password reset, onboarding, memos).
- Allow safe editing, reverting, and testing of global templates without exposing the controls to regular teams.

## Data & Permissions
- Gated by feature flag `admin.settings.email-templates` (disabled hides the pages + nav).
- Loads templates via `GET /email-templates?scope=global`; the API enforces super-user membership.
- Saving uses `PUT /email-templates/:identifier` with global scope, restricted to super users.
- “Revert to default” calls `DELETE /email-templates/:identifier`; defaults are sourced from the file-backed registry.
- “Send test email” posts to `/email-templates/:identifier/test`, which now validates super-user access before queueing a preview message.

## UI & Interactions
- Shares the same card UI as the team page: template selector, metadata sidebar, collapsible HTML/text editors, and the variables table where each `{{variable}}` field uses placeholders to show the page defaults while storing overrides in `brewski_email_template_variable_overrides`. The overrides feed the test-email/preview payload. Save/Revert/Test actions render in the page header to stay consistent with other detail screens. The selected template persists between reloads via a cookie keyed to global scope. HTML previews render in an iframe; text previews render in a `<pre>` block so formatting is preserved.
- All actions are enabled for super users; the page redirects back to `/settings` if accessed without the required membership.
- Test sends deliver to the signed-in operator using mock context so they can confirm placeholders and the unsubscribe link check before publishing.
