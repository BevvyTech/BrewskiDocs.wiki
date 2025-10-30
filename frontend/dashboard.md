# Dashboard

- **Route:** `/dashboard`
- **Purpose:** Landing view highlighting current announcements, order momentum, and revenue trends for the active team.
- **Key panels:** 
  - Updates card summarises unread and total announcements; clicking opens the updates drawer when available.
  - Orders sparkline surfaces recent daily order counts with a rolling trend indicator.
  - Earnings sparkline shows recent revenue estimates with comparative deltas.
  - Schedule card and the Sales/Visits/Traffic Sources/Referrals analytics are hidden by default and only render when the `admin.dash.unfinished` feature flag is enabled; these panels currently present placeholder content for upcoming scheduling and analytics tools.
