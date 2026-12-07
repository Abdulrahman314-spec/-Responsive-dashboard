# Responsive Dashboard

A static dashboard interface built with HTML and CSS. The page presents a profile area, a compact sidebar navigation, summary metric cards, and a sample products table. The displayed values and links are part of the page markup; the repository does not include application logic or a data service for them.

## Features

- Sidebar navigation with dashboard, clients, projects, charts, posts, favorites, settings, and logout entries.
- Sidebar expands on hover and includes a profile image.
- Four summary cards for users, projects, posts, and revenue.
- A sample table with product, price, and count columns.
- Hover styling for navigation items, metric cards, and table rows.

The navigation entries currently use placeholder `#` links. The JavaScript file is empty, so no JavaScript-driven behavior is implemented. Although the repository is named “Responsive-dashboard,” the checked-in stylesheet contains no responsive breakpoints; responsive behavior is not documented here as a confirmed feature.

## Technologies

- HTML (`index.htm`)
- CSS (`css/style.css`)
- Font Awesome 6.4.0 stylesheet loaded from the Cloudflare CDN
- A bundled JPEG profile image (`image/e17bd728ee2ce03df8a452be0f705413.jpg`)

No package manifest or build configuration is present.

## Run locally

This is a static page and has no confirmed build or installation steps. Open `index.htm` directly in a web browser. The Font Awesome icons are served from an external CDN, so they require network access to load.
