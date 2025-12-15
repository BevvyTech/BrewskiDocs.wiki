# Public Documentation Rules (`Docs/`)

This folder contains **public, shipped documentation only**. Do not place internal notes, runbooks, drafts, architecture details, or privileged/operator-only functionality here—put those in `Internal/Docs/` and `Internal/TODO/` instead.

## Scope & Audience
- Everything in `Docs/` must be safe to publish publicly.
- Never mention internal roles, privileged access, or internal-only endpoints/flows anywhere in `Docs/`.
- Keep descriptions implementation-agnostic: document the external contract and user-visible behaviour, not internal tables, secrets, or operational procedures.

## Folder Structure
- `Docs/api/` — public API reference pages.
- `Docs/help/` — public help/troubleshooting guides.
- `Docs/Home.md`, `Docs/README.md`, `Docs/Overview.md` — entry points and overview.

## Required Page Format (All `Docs/**/*.md`)

Every Markdown file in `Docs/` must start with:
1) A YAML frontmatter block
2) A single H1 title
3) A `## Summary` section immediately after the H1

### 1) YAML Frontmatter (required)
```md
---
id: api.orders
title: Orders
section: api
audience: [public]
tags: [api, orders, invoice, payments]
endpoints: ["GET /orders", "POST /orders"]
---
```

- `id` (required): stable identifier for retrieval. Keep it lowercase and stable.  
  - API pages: `api.<slug>` (e.g. `api.orders`, `api.batch-gravity-readings`).
  - Help pages: `help.<slug>` (e.g. `help.troubleshooting-login`).
  - Top-level docs: `docs.<slug>` (e.g. `docs.home`).
- `title` (required): must match the H1.
- `section` (required): `api` | `help` | `docs`.
- `audience` (required): must be `[public]` for all files in `Docs/`.
- `tags` (required): 5–10 short tags for “search by functionality” (nouns/verbs, kebab-case).
- `endpoints` (API pages only): list the primary routes covered by the page (`"METHOD /path"`). Omit if not applicable.

### 2) H1 Title (required)
Exactly one `# ...` per file.

### 3) Summary (required)
Place `## Summary` immediately after the H1 and keep it short (1–3 sentences) to improve search ranking.

## Writing Guidelines
- Prefer consistent headings across pages: `## Summary`, `## Endpoint Summary`, `## Authentication`, `## Request`, `## Response`, `## Errors`, `## Examples`.
- Use stable terminology and avoid synonyms that reduce search quality (e.g. prefer “order” consistently vs “invoice” unless both are explicitly supported).
- Use relative links within `Docs/` and keep them valid after renames.
- If a feature is not shipped, it must not appear in `Docs/`. Drafts/specs belong in `Internal/TODO/`.

## Other Documentation Sources
- API wiki: `https://github.com/BevvyTech/BrewskiDocs/wiki` (canonical reference when it exists).
- Internal docs: `Internal/Docs/` and `Internal/TODO/` (not public).
- OpenAI integration conventions: `Internal/Docs/OPENAI-API.md`.
