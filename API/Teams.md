# Teams

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/teams/:teamId/logo` | Upload (replace) a team logo (multipart/form-data). |
| `GET` | `/teams/:teamId/logo` | Fetch the stored team logo file. |
| `DELETE` | `/teams/:teamId/logo` | Remove the current team logo. |
| `DELETE` | `/teams/:teamId/members/:userId` | Soft-deactivate a team member (non-owner). |
| `POST` | `/teams/:teamId/members/:userId/owner` | Promote a member to owner (confirmation required). |

## `POST /teams/:teamId/logo`
- **Auth**: Bearer token. Caller must be member of the team.  
- **Body**: `multipart/form-data` with a single file field (`logo`). PNG, JPEG, and SVG accepted. Max 200 KB; larger uploads return `413`.  
- **Response 200**:
  ```json
  {
    "logoUrl": "/assets/logos/d43c046a.png"
  }
  ```
- **Errors**: 400 (missing file), 413 (file too large), 415 (unsupported type), 404 (team missing).

## `GET /teams/:teamId/logo`
- **Auth**: Bearer token required.  
- **Response 200**: Binary image stream with proper `Content-Type`.  
- **Errors**: 404 when logo absent.

## `DELETE /teams/:teamId/logo`
- **Auth**: Bearer token required.  
- **Response 204**: Logo deleted if present.

## `DELETE /teams/:teamId/members/:userId`
- **Auth**: Bearer token.  
- **Rules**: Owners can remove any non-owner; members can remove themselves.  
- **Response 204**

## `POST /teams/:teamId/members/:userId/owner`
- **Auth**: Bearer token, acting user must be an existing owner.  
- **Body**:
  ```json
  {
    "confirmation": "AGREE"
  }
  ```
- **Response 200**:
  ```json
  {
    "membership": {
      "id": "1b2c...",
      "userId": "8d7e...",
      "teamId": "d43c046a-10a1-4f52-bd0a-9bf16f828ab7",
      "role": "owner",
      "deactivated": false,
      "updatedAt": "2025-02-04T12:10:54.321Z"
    }
  }
  ```
- **Errors**: 403 (caller not owner), 404 (member not found), 400 (missing confirmation).
