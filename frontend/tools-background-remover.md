# Tools – Background Remover (`/tools/background-remover`)

## Purpose
- Provides a quick shortcut to Adobe Express’s background removal utility directly from Brewski.
- Keeps image editing in context so operators can prep product photos or labels without leaving the admin.

## Data & Dependencies
- Opens `https://new.express.adobe.com/tools/remove-background` inside an iframe-based dialog.
- No Brewski API calls; relies on an active internet connection to reach Adobe Express.

## Key Interactions
- Page loads with a modal dialog already open; the dialog hosts the Adobe Express tool.
- Users can close the dialog (or hit “Back to tools”) to return to the standard Tools index.
- Underlying breadcrumbs remain available for navigation if the third-party content fails to load.
