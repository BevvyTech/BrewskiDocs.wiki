# Admin Pages

Concise notes on what each Admin page does and the flows it supports.

## Auth

### `/auth/password-reset`

Requests a password reset email for an Admin user.

- Submits the email address to `POST /auth/password/forgot`.
- Redirects to `/auth/password-sent` after submission (regardless of whether an account exists).

### `/auth/password-sent`

Confirmation screen shown after requesting a password reset email.

### `/auth/password-new?token=...`

Sets a new password using the reset token from the email.

- Reads `token` from the query string.
- Submits `{ token, password }` to `POST /auth/password/reset`.
- Redirects to `/auth/sign-in` on success.
