# Tools – Background Remover (`/tools/background-remover`)

## Purpose
- Provides a quick shortcut to Adobe Express’s background removal utility directly from Brewski.
- Keeps image editing in context so operators can prep product photos or labels without leaving the admin.

## Data & Dependencies
- Launches `https://new.express.adobe.com/tools/remove-background` in a separate browser window via `openBackgroundRemoverPopup`.
- No Brewski API calls; relies on an active internet connection to reach Adobe Express and on browsers allowing popups.

## Key Interactions
- Page loads with `BackgroundRemoverDialog` already open. The dialog attempts to launch the Adobe Express window automatically and includes a manual **Launch background remover** button in case popups are blocked.
- The Tools overview card also opens the popup and keeps the dialog available so operators can retry the launch without leaving the page.
- Users close the dialog (close icon) to return to the standard Tools index. Breadcrumbs remain visible underneath in case the third-party window fails to open.
