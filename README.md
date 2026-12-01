# Food Rescue

A food donation website. Donors (restaurants, shops, bakeries, canteens, homes) list surplus food. Accepters (NGOs, volunteers, people in need) find it on a live map and claim it. Real sign-in by emailed code, saved donor details with automatic checks, listings shared by everyone, and live numbers.

It has **no npm dependencies**. It runs on Node.js 22.13 or newer and stores everything in one SQLite file.

## What it does

- **Sign in with an emailed 6-digit code.** No passwords. Codes expire in 10 minutes, allow 5 tries, and are rate limited. Sessions use a secure HttpOnly cookie.
- **Two roles.** Donors list food. Accepters claim it. A person can switch role from "Your activity".
- **Donor details with automatic checks.** Name, contact person, mobile number, address, PIN code, FSSAI number (required for food businesses, not for homes) and optional GSTIN (including its check character). Checked live in the browser and again on the server. Donors cannot list food until their details pass.
- **Shared listings.** Food name, type, quantity, pickup time, "safe to eat for" countdown, pickup area, and an optional "use my current location". New listings appear for everyone straight away (the page refreshes every 30 seconds).
- **Live map.** Leaflet with OpenStreetMap tiles. If the map cannot load, the list still works.
- **Claiming.** First claim wins. The donor's contact person, phone and full address are shown only to the person who claimed. The donor receives an email when a listing is claimed.
- **NGO verification.** Accepters can submit organisation details for manual review at `/ngo-verification.html`. Administrators review applications at `/admin-ngo.html`; approval/rejection sends an email. A submitted registration ID is not considered proof until manually reviewed.
- **Donation notifications.** Newly listed food is emailed to verified NGOs. Notification delivery attempts are recorded in the database and can be viewed by a signed-in user at `/api/notifications`.
- **Your activity.** Donors see their listings and who claimed them, and can cancel. Accepters see claimed food with donor contact. Both can delete their account.
- **Real numbers.** Portions rescued, donations claimed, checked donors and food available now come from the database. The Top rescuers board lists only donors who opt in.
- Privacy and food safety page, dark mode, reduced-motion support, mobile layout.

## Run it on your computer

```bash
node -v          # must be v22.13 or newer
npm start        # no install step needed
```

Open http://localhost:3000. Without email settings, sign-in codes are printed in the terminal where the server runs.

Run the tests with `npm test`.

## Settings

Copy `.env.example` to `.env` and fill it in. `npm start` loads `.env` automatically.

| Setting | What it does |
| --- | --- |
| `NODE_ENV` | Use `production` when live. It requires `SESSION_SECRET` and always sets the Secure cookie flag. |
| `PORT` | Port to listen on. Default 3000. |
| `SESSION_SECRET` | Long random text, for example `openssl rand -hex 32`. Keep it secret and stable. |
| `ADMIN_API_KEY` | Separate long random secret used by the private NGO review screen. |
| `DB_PATH` | Where the SQLite file lives. Put it on a persistent disk. |
| `TRUST_PROXY` | Set to `1` behind a proxy or load balancer so the real visitor address is used for rate limits. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_STARTTLS`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` | Real email service for sign-in codes and notifications. Production refuses to start without SMTP host and credentials. Port 465 uses `SMTP_SECURE=true`; port 587 uses STARTTLS (`SMTP_SECURE=false`, `SMTP_STARTTLS=true`). |
| `CONTACT_EMAIL` | Shown in the footer (optional). |
| `GEOCODE`, `GEOCODER_EMAIL`, `GEOCODE_COUNTRY` | Turns a typed pickup area into a map pin using OpenStreetMap Nominatim. `GEOCODE=off` disables it. Default country is `in`. |

### Email

Any SMTP service works: your own domain's mail host, Brevo, Amazon SES, Mailgun, SendGrid SMTP, or Gmail with an app password. Set the `SMTP_*` values, start the server, and request a code. If sending fails the page shows "We could not send the email" and the reason is in the server log. Use a `SMTP_FROM` address on a domain you have verified with your email provider, or codes may land in spam.

## Put it on the internet

You need a host that runs Node 22 (or Docker) and keeps a disk between restarts, plus HTTPS.

**With Docker Compose (recommended)**

1. Copy `.env.example` to `.env`.
2. Generate two separate secrets: `openssl rand -hex 32` for `SESSION_SECRET` and another for `ADMIN_API_KEY`.
3. Add your SMTP provider host, username, password and a sender address verified by your email provider.
4. Start the service with `docker compose up -d --build`.
5. The named `food-rescue-data` volume keeps `/data/food-rescue.db` across container rebuilds and restarts. Keep this volume when deploying updates.

The included `docker-compose.yml` publishes port 3000. Put it behind an HTTPS reverse proxy before public use. Production startup refuses to run without SMTP credentials and a 32-character admin key.

**On a VPS without Docker:** install Node 22, copy this folder, create `.env`, and run `npm start` under a process manager such as systemd or pm2.

**Always** put it behind HTTPS (Caddy, nginx, or your host's built-in TLS). Point the proxy at port 3000 and send `X-Forwarded-For`, `X-Forwarded-Proto` and `X-Forwarded-Host`.

Hosts with only an ephemeral disk (for example free tiers that reset on every deploy) will lose accounts and listings. Use a persistent volume.

### Backups

Everything is in the one file at `DB_PATH` (plus `-wal` and `-shm` files while running). Back it up with `sqlite3 food-rescue.db ".backup backup.db"` or copy the file while the server is stopped.

## Project layout

```
server/index.js     HTTP server, API routes, security headers
server/db.js        SQLite schema
server/mailer.js    SMTP client for sign-in codes (no dependencies)
server/geocode.js   Pickup area to map position (OpenStreetMap Nominatim)
server/ratelimit.js In-memory rate limiter
public/             The website: index.html, styles.css, app.js, verify.js, privacy.html, NGO/admin review pages
docker-compose.yml  Persistent Docker deployment
test/               API and email tests (npm test)
```

`public/verify.js` holds the donor-details rules once and is used by both the browser and the server.

## Honest limits

- **The details check tests format and consistency only.** It does not look a business up in FSSAI, GST or any registry, so a passed check does not prove a business is licensed. Real verification needs access to those registries or a manual review step.
- It runs as **one process** with an in-memory rate limiter. That suits a local community. For many servers you would move the rate limits and sessions to a shared store.
- The admin screen currently covers NGO verification only. General user reports, donation moderation and audit exports are future work.
- Email delivery still depends on a correctly configured SMTP provider, verified sender domain and DNS records (SPF/DKIM/DMARC). Failed sends are recorded but are not automatically retried.
- NGO approval is a manual operational review; the app does not query government NGO registries or validate uploaded legal documents. The admin key must be kept private.
- Map tiles and Nominatim are free public services with usage policies. For heavy traffic use a tile provider or your own geocoder.
- Pins on the public map are rounded to about 1 km and the full address stays private until a claim, but donors choose the pickup area text that everyone sees.
- Review the privacy page and food-safety wording with a local adviser before launch. This software does not replace food-safety or data-protection compliance.
