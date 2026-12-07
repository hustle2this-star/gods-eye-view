# CLAUDE.md — gods-eye-view (Keith's fork)

Fork of bilawalsidhu/gods-eye-view (MIT — keep upstream attribution and license intact).
A live-data 3D globe in the browser: Vite + CesiumJS + a small Node proxy server.
Runs keyless out of the box (Esri satellite imagery, keyless live layers); API keys are upgrades only.

## Run it (Codespaces — the path verified working, Nov 6, 2026)

nvm install 24 && nvm use 24
npm ci
npm run doctor
GEV_ALLOWED_HOSTS="$CODESPACE_NAME-4173.$GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN" npm run dev

App serves on port 4173. Local run is the same minus the env var (Node 24.x or 26.x, WebGL2, Chrome/Edge best).

## Hard rules

- Secrets live ONLY in the workspace `.env` file (gitignored). NEVER paste a token into `.env.example`, and never type a secret into any github.com page — this fork is public, so a committed key is a published, burned key.
- The Cesium ion token must be set under BOTH names in `.env`: `VITE_CESIUM_ION_ACCESS_TOKEN` and `CESIUM_ION_TOKEN`. The doctor, server, and tests read `CESIUM_ION_TOKEN`; the VITE_ name alone is not enough.
- Run `npm run doctor` before and after changes; it is the source of truth for environment health.
- Verify globe rendering in a real desktop browser. A remote/VM browser hangs on the "Initializing photorealistic world" splash for graphics reasons — that is the environment, not the app.

## Keys (upgrades, added via the in-app POWER UP chip -> Provider Settings)

Cesium ion (free token — the big one: Google Photorealistic 3D cities), AISStream, NASA FIRMS, TomTom, Mapillary, OpenSky; paid/metered: Google Maps, OpenAI, Gemini.
