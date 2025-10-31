# Groups API

## `POST /groups/:groupId/image`

Upload or replace the hero image shown on the group detail page. The endpoint stores the asset, creates a pending content version, and sets `imageStatus` back to `pending` so the moderation workflow can approve it.

### Authentication & Permissions
- Requires a valid bearer token.
- The caller must belong to the target group as an active `owner` or `admin`. Non-members and read-only (`member`) roles receive `403 Forbidden`.

### Request
- `Content-Type: multipart/form-data`
- Body field `image` must be a single JPG, PNG, or WebP file:
  - Minimum dimensions: **690 × 420 px**
  - Aspect ratio: must be within ±2% of **23:14** (690 × 420)
  - Maximum size: **6 MB**
- Larger images are downscaled server-side to 690 × 420 px; smaller or incorrectly proportioned uploads are rejected with `400 Bad Request`.

```bash
curl -X POST "https://api.brewskiapp.com/groups/{groupId}/image" \
  -H "Authorization: Bearer $TOKEN" \
  -F "image=@/path/to/group-hero.jpg"
```

### Response
- **200 OK**

```json
{
  "group": {
    "id": "87c5d55f-7b97-4b63-bb21-4969a4a83173",
    "name": "Northern Pallet Co-op",
    "description": "Shared logistics across the North West.",
    "regionLabel": "North West England",
    "imageUrl": "https://cdn.brewskiapp.com/groups/87c5d55f/group-hero-1730226153.jpg",
    "imageStatus": "pending",
    "shopVisible": true,
    "status": "active",
    "pendingContentVersion": {
      "id": "a31e6d15-e330-4987-a52e-6ecffdf7cfe0",
      "imageUrl": "https://cdn.brewskiapp.com/groups/87c5d55f/group-hero-1730226153.jpg",
      "status": "pending",
      "submittedAt": "2025-07-27T10:15:21.000Z",
      "reviewedAt": null
    },
    "...": "truncated for brevity"
  }
}
```

The payload mirrors `GET /groups/:groupId`, reflecting the freshly uploaded asset and updated content version references.

### Error Codes
- `400 Bad Request` – missing file, insufficient dimensions, or incorrect aspect ratio.
- `401 Unauthorized` – no bearer token supplied.
- `403 Forbidden` – caller lacks owner/admin membership in the group.
- `404 Not Found` – group does not exist or has been retired.
- `413 Payload Too Large` – file exceeds the 6 MB limit.
- `415 Unsupported Media Type` – file is not JPG/PNG/WebP.

