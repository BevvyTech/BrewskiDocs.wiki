---
id: api.users
title: Users
section: api
audience: [public]
tags: [api, users]
endpoints: ["PATCH /users/:userId"]
---

# Users

## Summary

Public API reference for Users. Covers PATCH /users/:userId.

| Method | Path | Description |
| --- | --- | --- |
| `PATCH` | `/users/:userId` | Owners/admins update a member's profile details. |

## `PATCH /users/:userId`
- **Auth**: Bearer token. Caller must be owner/admin in a team shared with `userId`.  
- **Body** (at least one field required):
  ```json
  {
    "name": "Updated Name",
    "avatarUrl": "https://cdn.example.com/avatar.png"
  }
  ```
- **Response 200**:
  ```json
  {
    "user": {
      "id": "d1a8b2a2-2ee5-4930-a744-9d4ce6c6ff15",
      "email": "brewer@example.com",
      "name": "Updated Name",
      "avatarUrl": "https://cdn.example.com/avatar.png",
      "updatedAt": "2025-02-04T12:08:10.123Z"
    }
  }
  ```
- **Errors**:
  - `401 Unauthorized` – missing/invalid token.  
  - `403 Forbidden` – caller lacks owner/admin rights for the user's team.  
  - `400 Bad Request` – no updatable fields supplied.
