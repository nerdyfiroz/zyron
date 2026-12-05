# Zyron

Portfolio site for Zayn Kabir — Full-Stack Web Developer, Web3 and Performance Engineering.

Live site: https://www.zy-ron.tech

## What it is

A static portfolio (`index.html`, `portfolio.html`, `site.css`) with a small
Express backend for the contact form:

- `server.js` — serves the static site and the `POST /api/contact` endpoint.
- `api/contact.js` — validates project inquiries, stores them in MongoDB
  (collection `project_requests` by default), and sends a Telegram
  notification when configured.
- `build.js` — copies the static files into `public/` for Vercel deployment.
- `vercel.json` — Vercel build/output config and rewrites.
- `new style/` — a separate interactive Zyron Department of Intake &
  Whitelist Quest experience, with its own README. See
  [`new style/README.md`](new%20style/README.md).

## Run locally

```bash
npm install
cp .env.example .env   # fill in MONGODB_URI and TELEGRAM_BOT_TOKEN
npm run build          # copies static files into public/
npm start              # serves on http://localhost:3000
```

The contact form works without MongoDB or Telegram configured — the
inquiry is still acknowledged — but nothing is stored or notified until
those are set. See `.env.example` for the supported variable names.

## Deploy

Vercel: build command `npm run build`, output directory `public`.

## License

MIT — see [LICENSE](LICENSE).
