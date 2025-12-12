# Settings – General (`/settings`)

## Purpose
- Central place for owners/admins to configure team profile, billing, payment defaults, public site content, and system preferences.
- Surfaces storage integration status (Dropbox / Google Drive) and default container selections used across pricing/racking flows.

## Data & Dependencies
- Uses `ActiveTeamContext` as the source of truth for the current membership so the display card and header badge always mirror the user’s selected brewery, even when they belong to multiple teams.
- Loads via `settingsService.get(teamId)`, `teamsService.get(teamId)` (logo metadata), `containersService.list`, and `pricebooksService.list`.
- Requires an authenticated membership on the active team with owner/admin privileges for write operations.
- Storage status cards query OAuth integration endpoints before rendering call-to-action buttons.

## Key Interactions
- Display card begins with an **Account operating mode** radio group (Strict, Hybrid, Shop-only). New teams land in the `none` placeholder until a mode is chosen; saves are blocked with an inline error/snackbar if the user tries to persist without selecting a mode. Copy mirrors the setup wizard so both entry points stay consistent.
- When a team is in Shop-only mode, brewing/stock pages are grouped under a “Brewery (Preview)” menu item; clicking it navigates into the Brewery area and then shows an informational preview modal each time.
- Editable fields cover team name, billing address, VAT, payment terms, invoice notes, currency symbol, temperature unit, obscure batch/order number toggles, brewhouse capacity, and internal notes.
- Public site card lets users enable the marketing microsite, customise titles, branding colours, slug (with availability check), pricebook visibility, and logo usage.
- Location form captures town/country used for defaults; containers table selects which defaults apply plus per-container pricing inputs.
- Hash anchors (e.g. `#products`) switch tabs without reloading, so deep links from the Shop checks modal land on the correct section even when the page is already open.
- Shop profile card manages storefront contact details: 650-character public description, required contact email, optional telephone/website, sold-by disclaimer copy, and social links (Twitter, Facebook, Instagram, YouTube, TikTok, Threads) that must be valid `https://` URLs. The same panel enforces AWRS number entry, shows the backend verification badge, and exposes `hasOffLicenceShipping` / `offLicenceApproved` toggles that drive the “Can sell direct” badge on the storefront.
- Logo upload button validates file size/type and persists through `teamsService.uploadLogo`; removal clears both original/icon variants.
- Storage cards link out to OAuth flows with inline status/expiry indicators; a checkbox gate controls whether completed storage setup can be deleted.
- Email templates cards provide a dropdown to pick a template, editable subject/HTML/text fields, and a side panel listing available variables; changes can be saved, reverted to defaults, or projected via the “Send test email” button (delivers to the current user using sample data).
- Save actions persist via `settingsService.update`, with snackbar feedback on success/failure; inline alerts handle validation errors and slug availability.
