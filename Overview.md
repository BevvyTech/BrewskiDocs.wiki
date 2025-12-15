---
id: docs.overview
title: API Overview
section: docs
audience: [public]
tags: [docs, overview, api]
---

# API Overview

## Summary

Public documentation overview for Brewski.

Brewski exposes a RESTful API grouped by feature areas (authentication, teams, orders, brewing, etc.). Unless an endpoint is explicitly marked as **Public**, every request must include a valid bearer token issued by the Brewski Identity Provider and the caller must belong to the team referenced in the request.

## Base Concepts
- **Base URL**: `https://api.brewskiapp.com` in production.
- **Authentication**: Bearer access tokens (JWT) carried in the `Authorization: Bearer <token>` header. Tokens are issued via Keycloak (email/password and Google federation).
- **Pagination**: List endpoints accept `page` (1-based) and `pageSize` (max 200 unless documented otherwise) and return `total`/`pages` metadata.
- **Sorting**: Most list endpoints support `sort` and `direction` query parameters (`asc`/`desc`).
- **Team Scoping**: Nearly every resource is owned by a team. The caller must be an active member of that team and possess the appropriate role (`owner`, `admin`, or `member`).
- **Minor Units**: Monetary fields are expressed in minor currency units (pence/cents).

## Documentation Map
- [Authentication](api/Auth.md)
- [Users](api/Users.md)
- [Teams](api/Teams.md)
- [Clients](api/Clients.md)
- [Beers](api/Beers.md)
- [Batches](api/Batches.md)
- [Batch Gravity Readings](api/BatchGravityReadings.md)
- [Containers](api/Containers.md)
- [Packaging](api/Packaging.md)
- [Pricebooks](api/Pricebooks.md)
- [Activities](api/Activities.md)
- [Orders](api/Orders.md)
- [Settings](api/Settings.md)
- [Search](api/Search.md)
- [Business Rules](api/BusinessRules.md)
