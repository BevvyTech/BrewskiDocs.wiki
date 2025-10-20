# User Menu

## Overview
- Triggered from the avatar button in the global header using the `User` layout component (`src/components/layout/user/user.tsx`).
- Shows the authenticated user’s name, email, current team, and quick links for navigation, support, and account management.
- Superuser accounts expose a permission simulation control so operators can emulate different team role combinations without switching accounts.

## Permission Simulation
- The `View as` selector reflects the current simulation state stored by `permission-simulation-context`.
- Control styling mirrors the team picker directly above it: a pastel two-line button with leading icon and dropdown chevron, keeping spacing and typography consistent.
- Availability is based on the user’s original super-user membership, so the control remains visible even while simulating lower-permission roles.
- Options cover team role types (`Super user`, `Support agent`, `Standard team`, `Demo team`) paired with membership roles (`Owner`, `Admin`, `Member`) plus a reset option for real permissions. Each entry shows the membership role in the primary line, with the team type beneath in a colour-matched accent that mirrors the avatar badge.
- The dropdown renders inside the user menu card with overflow enabled so the menu surface no longer clips the option list; interaction keeps the user menu open while choosing a simulated role.
