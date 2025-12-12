# Communication (`/communication`)

## Purpose
- Offer a single landing spot for operational support tools and in-progress marketing channels.
- Help administrators discover which communication surfaces are currently available based on their permissions and feature flags.

## Data & Dependencies
- The entire Communication section is controlled by the `admin.communication` feature flag; when it is disabled the menu entry, landing page, and descendants return `404` regardless of role.
- Pulls permissions from the active team context to show team-scoped ticket links for owners/admins, and support-operator dashboards only to users with support access.
- WhatsApp and Email marketing cards are controlled by `admin.communication.whatsapp` and `admin.communication.email` feature flags respectively.
- No API calls are made—cards link to existing routes handled elsewhere.

## Key Interactions
- Always shows “My support tickets” linking to `/support/my-tickets`; team owners/admins also see “Team support tickets” linking to `/support/team-tickets`.
- Users with support access additionally see the support operations shortcut linking to `/support/overview`.
- Marketing card routes to `/marketing`, and dynamically lists which preview channels are enabled.
- If the category flag is disabled, all Communication routes redirect to `404`.

## Follow-ups
- Replace the static marketing card once the individual channel experiences move beyond holding pages.
