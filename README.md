# Plex → Stremio Addon V3

Self-hosted Stremio addon that uses Plex PIN login to discover owned/shared Plex servers, lets you choose libraries, and generates a private Stremio manifest URL.

## Run locally

```bash
npm install
npm start
```

Open:

```text
http://localhost:7000/configure
```

## Deploy on Replit

1. Import this repo/zip into Replit.
2. Run `npm install` if needed.
3. Run `npm start`.
4. Open the web preview URL + `/configure`.
5. Click **Login with Plex**.
6. Pick your server and libraries.
7. Copy the generated manifest URL into Stremio.

## Environment variables

Optional:

```env
PORT=7000
PUBLIC_URL=https://your-public-host.example.com
SECRET_KEY=replace-with-a-long-random-secret
ADDON_NAME=My Plex in Stremio
PLEX_CLIENT_ID=stremio-plex-bridge-custom-id
DATA_DIR=./data
```

`SECRET_KEY` encrypts saved Plex server tokens. If omitted, tokens are stored in plain JSON on the host.

## Notes

- Shared servers should work when Plex returns a reachable connection and a valid server access token.
- Free hosts may sleep, causing slow addon startup.
- This is a personal/self-hosted addon. Do not run this publicly for strangers unless you add production security and user isolation.
