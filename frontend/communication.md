# Communication (`/communication`)

## Purpose
- Offer a single landing spot for operational support tools and in-progress marketing channels.
- Help administrators discover which communication surfaces are currently available based on their permissions and feature flags.

## Data & Dependencies
- Pulls permissions from the active team context to reveal support links only to users with support access.
- WhatsApp and Email marketing cards are controlled by `admin.communication.whatsapp` and `admin.communication.email` feature flags respectively (super users bypass the gate).
- No API calls are made—cards link to existing routes handled elsewhere.

## Key Interactions
- Support card links straight into `/support/overview` for users with support access.
- Marketing card routes to `/marketing`, and dynamically lists which preview channels are enabled.
- If neither support nor marketing are available, the route redirects to `404` to avoid a dead end.

## Follow-ups
- Replace the static marketing card once the individual channel experiences move beyond holding pages.
