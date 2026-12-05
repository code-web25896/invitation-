# Moemen & Tayssir Wedding Invitation

## Hostinger Node.js app settings

- Node.js version: `22.x`
- Entry file: `server.js`
- Start command: `npm start`
- Build command: leave blank
- Environment variable: `SITE_URL=https://your-domain.com` (recommended after connecting the domain)

The app serves the invitation and files in `assets/`. It uses Hostinger's `PORT` value automatically, with `3000` as a local fallback. If `SITE_URL` is not set, social preview URLs are generated from the incoming request host.

Deploy the repository root so `package.json`, `server.js`, `index.html`, and `assets/` are all included.
