ELIAB BAR & RESTAURANT - CLOUDFLARE BOOKING API UPDATE

This package contains the updated index.html only.
It connects the existing guest room booking form to:
https://eliab-restaurant-api.adonayyemane153.workers.dev

GitHub Pages update:
1. Open the existing GitHub repository.
2. Open index.html and choose Edit (or upload this replacement file).
3. Replace the old index.html with this index.html.
4. Commit the change.

The booking form now checks room availability for the selected check-in/check-out dates,
saves the booking as PENDING in Cloudflare D1, then opens WhatsApp with the request details.
Only CONFIRMED bookings block overlapping dates. Admin approval/cancellation dashboard is a separate next step.

Important:
- Keep the existing manifest.json, service-worker.js, icons, and image files in the repository.
- Cloudflare Worker must have D1 binding variable named DB linked to eliab-restaurant-db.
- Admin secret should remain in Cloudflare Worker Secrets, never in this HTML.
