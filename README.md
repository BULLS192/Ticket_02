# Kitchen Ticket Intelligence MVP v2

## New in this version
- Scan Ticket is the first tab and default opening screen.
- Order Name and Table Number fields are included in scanning, storage, ticket search, dashboards, and CSV export.
- Batch Scan accepts multiple ticket images and walks through a review queue one ticket at a time.

## Run locally
1. Extract the ZIP.
2. Open a terminal in the folder.
3. Run `python -m http.server 8080`.
4. Open `http://localhost:8080`.

For camera access on another device, deploy to an HTTPS host such as GitHub Pages, Netlify, or Cloudflare Pages.

## Storage
The MVP stores ticket data and images in the browser's localStorage. Clearing browser site data removes them. Production deployment should use a shared database and cloud image storage.
