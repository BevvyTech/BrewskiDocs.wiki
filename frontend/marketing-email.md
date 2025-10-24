# Marketing – Email (`/marketing/email`)

## Purpose
- Set expectations for the upcoming email campaign tooling and highlight the first workflows in scope.
- Give operations teams a single reference point to request additional automations before the feature launches.

## Data & Dependencies
- Displays static copy sourced from the `marketing-email-*` translation keys.
- No API calls or forms yet.
- Only renders when the `admin.communication.email` feature flag is enabled (super users bypass the gate).

## Key Interactions
- Info alert makes it clear that the page is a holding view.
- Card outlines three planned email journeys to guide customer conversations.
- Breadcrumb preserves navigation context back to `/marketing`.

## Follow-ups
- Swap the static roadmap for real configuration controls when email automation is implemented.
