---
id: api.readme
title: API Reference
section: api
audience: [public]
tags: [api]
---

# API Reference

## Summary

Index for public API reference pages.

This folder is indexed for search. Every page should include a small YAML frontmatter block plus a short `## Summary` section near the top so the AI/search pipeline can rank and retrieve the right content.

## Page Metadata

Add this block at the top of each page:

```md
---
id: api.orders
title: Orders
section: api
audience: [public]
tags: [orders, invoices, payments]
endpoints: ["GET /orders", "POST /orders"]
---
```

- `id` is a stable identifier used by search/retrieval (keep it lowercase and stable).
- `title` is the page title (matches the first `# ...` heading).
- `section` is `api` for API reference pages.
- `audience` must include `public` for anything under `Docs/`.
- `tags` should be short, concrete nouns/verbs to support “search by functionality”.
- `endpoints` should list the primary routes covered by the page (omit if not applicable).

### Reference Pages
- [`Overview`](../Overview.md)
- [`Public Endpoints`](Public.md)
- [`Auth`](Auth.md)
- [`Users`](Users.md)
- [`Teams`](Teams.md)
- [`Orders`](Orders.md)
- [`Clients`](Clients.md)
- [`Groups`](Groups.md)
- [`Beers`](Beers.md)
- [`Batches`](Batches.md)
- [`Batch Gravity Readings`](BatchGravityReadings.md)
- [`Containers`](Containers.md)
- [`Packaging`](Packaging.md)
- [`Pricebooks`](Pricebooks.md)
- [`Activities`](Activities.md)
- [`Settings`](Settings.md)
- [`Search`](Search.md)
- [`Business Rules`](BusinessRules.md)

Operator-only endpoints (tools and internal maintenance routes) are documented separately in internal documentation.
