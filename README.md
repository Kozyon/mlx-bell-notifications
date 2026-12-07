# Bell notifications: notification drawer

HTML prototype of the notification drawer in Multilogin X. The bell in the top bar opens a panel with Important and Other notifications

Live page: https://kozyon.github.io/mlx-bell-notifications/

## What it shows

- Open and close: the bell opens the drawer below the top bar, a second click, a click outside or Esc closes it. A new notification can arrive while the drawer is open or closed
- Collapsed and expanded items: the text is clipped to 2 lines, a click expands the item and marks it read
- Remove: an X on every notification, with or without a CTA, and Clear all with a smooth move to the empty state
- Loading, error and offline states, a failed removal and a rate limit

The left column switches the state. The toolbar changes the window width, where the CTA is shown and sends a new notification

Visuals follow Figma › Notification center and UI KIT 2025. States marked "proposal" are not in Figma yet. Notification texts are sample data

## Temporary test, not approved

[Two scroll areas](https://kozyon.github.io/mlx-bell-notifications/two-scrolls.html): Important and Other scroll separately, as in Figma 16980:26521

[Top 3 Important](https://kozyon.github.io/mlx-bell-notifications/top3.html): only 3 newest important notifications in Important, the rest in Other
