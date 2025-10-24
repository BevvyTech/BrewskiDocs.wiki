# Marketing – WhatsApp (`/marketing/whatsapp`)

## Purpose
- Preview the WhatsApp automation roadmap while the engineering work is scoped.
- Capture brewery interest in specific capabilities so prioritisation can be guided by feedback.

## Data & Dependencies
- Purely static content; no API integration yet.
- Requires the `admin.communication.whatsapp` feature flag to be enabled (super users bypass the check).
- Relies on locale strings under the `marketing-whatsapp-*` keys for all copy.

## Key Interactions
- Informational alert at the top explains the feature status.
- Card lists the first-wave capabilities using a simple checklist to prompt feedback conversations.
- Breadcrumb trail links back to `/marketing` for quick context switching.

## Follow-ups
- Replace the static checklist with live configuration once WhatsApp automation moves into delivery.
