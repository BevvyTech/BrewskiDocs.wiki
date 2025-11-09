# Admin UI Page Documentation Guidance

Whenever you modify code under `/Admin`, capture the corresponding page behaviour in this directory.

- Add or update a Markdown file per Admin route (e.g. `orders.md`, `clients.md`).  
  - Summaries should explain the page’s purpose, primary data flows, and key UI actions.  
  - Avoid repeating global navigation items; focus on what the page enables the user to do.
- Keep the tone factual and pragmatic—no marketing copy, just the essentials future contributors need.
- When introducing a brand-new page, seed the doc with the route path, critical components, and any feature flags or prerequisites tied to it.
- Maintain a top-level navigation tree in this directory: update the list of documented pages and their routes whenever a page entry is added, removed, or renamed so contributors can see coverage at a glance.

## Page Index
- `/batches` — [Batches](batches.md)
- `/batches/:batchId` — [Batch Detail](batches-detail.md)
- `/batches/:batchId/racking` — [Batch Racking](batches-racking.md)
- `/beers` — [Beers List](beers-list.md)
- `/beers/:beerId` — [Beer Detail](beers-detail.md)
- `/beers/stock` — [Beers Stock](beers-stock.md)
- `/clients` — [Clients List](clients.md)
- `/clients/:clientId` — [Client Detail](clients-detail.md)
- `/dashboard` — [Dashboard](dashboard.md)
- `/orders` — [Orders](orders.md)
- `/orders/:orderId` — [Order Detail](orders-detail.md)
- `/orders/shop-dashboard` — [Orders – Shop Dashboard](orders-shop-dashboard.md)
- `/groups` — [Groups – Directory](orders-groups.md)
- `/groups/system` — [Groups – System Directory](groups-system.md)
- `/groups/:groupId` — [Groups – Detail](orders-groups-detail.md)
- `/orders/collection-requests` — [Orders – Collection Requests](orders-collection-requests.md)
- `/groups/shipping-requests` — [Groups – Shipping Requests](orders-group-requests.md)
- `/settings` — [Settings – General](settings.md)
- `/settings/price-lists` — [Settings – Price Lists](settings-price-lists.md)
- `/settings/containers` — [Settings – Containers](settings-containers.md)
- `/settings/integrations` — [Settings – Integrations](settings-integrations.md)
- `/settings/feature-flags` — [Settings – Feature Flags](settings-feature-flags.md)
- `/settings/widgets` — [Settings – Widgets](settings-widgets.md)
- `/settings/email-templates` — [Settings – Email Templates](settings-email-templates.md)
- `/settings/email-templates/global` — [Settings – Global Email Templates](settings-email-templates-global.md)
- `/shop/settings` — [Shop – Settings](shop-settings.md)
- `/shop/shipping` — [Shop – Shipping](shop-shipping.md)
- `/shop/billing` — [Shop – Billing](shop-billing.md)
- `/shop/stock` — [Shop – Stock](shop-stock.md)
- `/shop/store-requests` — [Shop – Store Requests](shop-store-requests.md)
- `/shop/comments` — [Shop – Comments](shop-comments.md)
- `/shop/homepage` — [Shop – Homepage](shop-homepage.md)
- `/shop/catalog` — [Shop – Catalog](shop-catalog.md)
- `/shop/catalog/:productId` — [Shop – Catalog Detail](shop-catalog-detail.md)
- `/shop/upsells` — [Shop – Upsells](shop-upsells.md)
- `/shop/approvals/beer` — [Shop – Beer Approvals](shop-approvals-beer.md)
- `/shop/approvals/store` — [Shop – Store Approvals](shop-approvals-store.md)
- `/shop/approvals/groups` — [Shop – Group Approvals](shop-approvals-groups.md)
- `/shop/approvals/group-images` — [Shop – Group Image Approvals](shop-approvals-group-images.md)
- `/shop/approvals/brewery` — [Shop – Brewery Approvals](shop-approvals-brewery.md)
- `/communication` — [Communication](communication.md)
- `/marketing` — [Marketing Overview](marketing.md)
- `/marketing/whatsapp` — [Marketing – WhatsApp](marketing-whatsapp.md)
- `/marketing/email` — [Marketing – Email](marketing-email.md)
- `/tools` — [Tools Overview](tools.md)
- `/tools/abv` — [Tools – ABV Calculator](tools-abv.md)
- `/tools/ai-images` — [Tools – AI Images](tools-ai-images.md)
- `/tools/awrs-urn` — [Tools – AWRS/URN Check](tools-awrs-urn.md)
- `/tools/ai-billing` — [Tools – AI Billing](tools-ai-billing.md)
- `/tools/announcements` — [Tools – Announcements](tools-announcements.md)
- `/tools/ai-search-debug` — [Tools – AI Search Debug](tools-ai-search-debug.md)
- `/tools/do-browser` — [Tools – DO Browser](tools-do-browser.md)
- `/tools/db-migrations` — [Tools – DB Migrations](tools-db-migrations.md)
- `/tools/system` — [Tools – Moderation Testing](tools-system-moderation.md)
- `/tools/system/palette` — [Tools – Pallette](tools-system-palette.md)
- `/tools/support/my-tickets` — [Tools – My Support Tickets](tools-support-my-tickets.md)
- `/tools/support/team-tickets` — [Tools – Team Support Tickets](tools-support-team-tickets.md)
- `/tools/background-remover` — [Tools – Background Remover](tools-background-remover.md)
- Global search palette — [Global Search](global-search.md)
- AI assistant sidebar — [AI Sidebar](ai-sidebar.md)
- Unauthorized session dialog — [Unauthorized Dialog](unauthorized-dialog.md)
- User drop-down — [User Menu](user-menu.md)
- `/tools/db-browser` — [Tools – DB Browser](tools-db-browser.md)
- Setup wizard modal — [Setup Wizard](setup-wizard.md)
- Debug overlay — [Debug Overlay](debug-overlay.md)

This directory is ingested into the RAG corpus, so structure headings consistently and prefer short paragraphs or bullet lists.

## Miscellaneous Assets
- `public/health.json` — static health ping consumed by the health dashboard at `https://health.brewskiapp.com/`.
