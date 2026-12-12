# Deploy the existing frontend and backend on Render

The browser uses relative `/api` and `/socket.io` URLs. Vite proxies them in
development; the frontend's Nginx container must proxy them in production.
A Render Static Site alone does not run this Nginx proxy.

## Frontend

Deploy a **Docker Web Service** from this repository:

| Setting | Value |
| --- | --- |
| Root Directory | Leave empty (repository root) |
| Dockerfile Path | `apps/web/Dockerfile` |
| Docker Build Context Directory | `.` |
| Docker Command | Leave empty |
| Health Check Path | `/` |
| Environment: `PORT` | `8080` |
| Environment: `BACKEND_URL` | `https://multiplayer-game-qgyf.onrender.com` |

Use the backend origin without a trailing slash or path. Nginx forwards both
HTTP requests and WebSocket upgrades, using the backend hostname for HTTPS
routing and TLS SNI. The browser continues to use the frontend origin, so
session cookies and CSRF protection work with their existing settings.

If the current frontend is a Static Site, create a Docker Web Service instead.
Render assigns that service a new URL; use that actual URL as `PUBLIC_ORIGIN`
on the backend. If you retain or reassign the original frontend hostname,
`PUBLIC_ORIGIN` remains `https://doodle-dash-frontend.onrender.com`.

## Backend

Keep the existing working backend and its `DATABASE_URL`. Set:

```dotenv
NODE_ENV=production
PUBLIC_ORIGIN=https://doodle-dash-frontend.onrender.com
COOKIE_SECURE=true
TRUST_PROXY=1
```

Replace `PUBLIC_ORIGIN` if your new frontend has a different URL. No trailing
slash. Set the backend Health Check Path to `/api/health/ready`. Render's
assigned `PORT` is already supported by the server.

For a native Node backend deployed from the repository root, the commands are:

```sh
# Build Command
corepack enable && pnpm install --frozen-lockfile && pnpm --filter server build

# Start Command (also applies migrations before starting)
pnpm --filter server db:deploy && pnpm --filter server start
```

Keep a single backend instance: live rooms are held in memory. The existing
Docker Compose database/migration services are for Compose; Render does not
automatically run them when deploying a Dockerfile.

## Verify after redeploying

1. Open the backend's `/api/health/ready`: expect HTTP 200 and all checks true.
2. Open the **frontend's** `/api/session`: expect JSON with `session` and
   `csrfToken`, rather than a 404 or the frontend HTML page.
3. Save a player profile, create a room, and open its invite in a private
   browser window. Both players should connect and receive room updates.
4. Refresh a `/room/...` URL to verify the SPA fallback.

`Cannot GET /` on the backend is expected: there is no backend homepage.
The health endpoint is the correct check.

The IP ranges shown under Render's Connect > Outbound tab are for allowlisting
connections from Render to an external database or other restricted service.
They are not frontend/backend URLs and should not be entered as `BACKEND_URL`.

References: https://render.com/docs/docker,
https://render.com/docs/websocket,
https://render.com/docs/outbound-ip-addresses.
