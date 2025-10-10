# Planned Endpoints

The roadmap includes additional endpoints referenced in the project brief but not yet implemented in the codebase:

- `POST /teams` – create brewery/team.
- `POST /teams/:id/invite` – invite members by email.
- `GET /me` – return authenticated user and memberships.
- `POST /batches/:id/readings` – bulk gravity reading ingestion.
- `POST /packaging`, `GET /labels/:lot_id/pdf` – packaging lots and label generation.
- `POST /orders`, `POST /orders/:id/items`, `POST /orders/:id/payments`, `PATCH /orders/:id/dispatch` – full order lifecycle APIs.
- Delivery notes, signature capture, and generated document retrieval endpoints.

Until these routes are implemented, consumers should rely on the endpoints documented elsewhere in this wiki.
