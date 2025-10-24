# Marketing (`/marketing`)

## Purpose
- Introduce the forthcoming marketing hub and explain how messaging channels will plug into Brewski.
- Funnel users toward the WhatsApp and Email holding pages while the real workflow ships.

## Data & Dependencies
- Static copy only; no API calls.
- WhatsApp and Email previews require the `admin.communication.whatsapp` and `admin.communication.email` feature flags respectively (super users bypass the check).
- Cards link to `/marketing/whatsapp` and `/marketing/email`.

## Key Interactions
- Card tiles render only for the enabled channels and route to the respective holding pages.
- Breadcrumb path keeps users anchored to `/dashboard` → Marketing.
- Copy sets expectations that functionality is pending and invites feedback via the child pages.
