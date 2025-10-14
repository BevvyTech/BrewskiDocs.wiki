# Tools Overview (`/tools`)

## Purpose
- Present the catalogue of operational utilities available to authenticated users (ABV calculator, AI galleries, announcement tooling, etc.).
- Gate super-user features visually while still giving admins quick access to day-to-day tools.

## Data & Dependencies
- Relies on auth context to determine whether the current user is a super user (revealing extra cards) but does not fetch remote data itself.
- Navigation cards link to the individual tool routes where the actual feature logic lives.

## Key Interactions
- Displays breadcrumb back to dashboard plus introductory copy from i18n translations.
- Shows cards for ABV calculator and AI images to all users; super users see an additional Announcements card.
- Each card is a `CardActionArea` that routes directly into the respective tool page.
