---
id: docs.frontend.admin-pages
title: Admin Pages
section: docs
audience: [public]
tags: [admin, pages, auth, orders, documents, invoices, delivery-notes]
---

# Admin Pages

## Summary

Concise notes on what each Admin page does and the flows it supports.

## Auth

### `/auth/sign-up`

Creates a new Admin account (email + password) and sends an email verification link.

- Submits `{ name, email, password }` to `POST /auth/register`.
- Redirects to `/auth/verify-sent?email=...` after submission.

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

### `/auth/verify?token=...`

Verifies an Admin user's email address using the token from the verification email.

- Reads `token` from the query string.
- Submits `{ token }` to `POST /auth/verify-email`.
- Signs the user in and redirects to the main app on success.

### `/auth/verify-sent?email=...`

Confirmation screen shown after sign-up or when attempting to sign in with an unverified email address.

- Can resend the verification email via `POST /auth/verify-email/resend`.

## Orders

### `/orders/:orderId`

Order detail view.

- Documents menu previews invoice/delivery note PDFs and can email them to the customer (PDF attached). Keg labels email is shown but disabled pending implementation.
