# TorqueDash-Next

<p align="center">
  <img src="./imgs/hero.svg" width="100%" alt="TorqueDash-Next — Self-hosted OBD-II vehicle telemetry dashboard with live PID data">
</p>

<p align="center">
  <img src="./imgs/TDN-session.png" width="100%" alt="TorqueDash-Next dashboard showing GPS route map with color-coded speed and a multi-series telemetry chart">
</p>

A self-hosted dashboard for [Torque Pro](https://torque-bhp.com/) vehicle telemetry. Torque Pro streams live OBD-II data from your car over HTTPS; TorqueDash-Next stores it in a time-series database and renders it in a React dashboard — live gauges, a route map, session replays, and per-session summaries. All data stays on your own server.

## Features

| | |
|---|---|
| **Real-time telemetry playback** | Watch your drive unfold — gauges, chart, and map all move in sync with a single playback cursor. |
| **GPS route map** | Leaflet map with color-coded speed traces and an animated position marker that follows the playback head. |
| **Dash ↔ Map session views** | Toggle the replay page between the dashboard layout and a near-fullscreen GPS map driven by the same playback transport — the scrub cursor carries across modes. |
| **Map basemaps** | Replay maps draw standard OpenStreetMap tiles by default — keyless, nothing to configure. CARTO basemaps are an opt-in admin upgrade: enable them and save your CARTO API key from the Settings page (domain-allowlist the key in the CARTO dashboard, since it ships to the browser). |
| **Multi-series overlay chart** | Toggle any combination of PIDs on a shared time axis with per-unit-group y-axes (ECharts + LTTB sampling for large datasets). |
| **Saved unit system** | Pick Metric, US customary (mph, °F, psi, US gal, MPG US) or UK (mph, °C, psi, MPG UK) per user in Settings; gauges, charts, tables, print/PDF, CSV exports and the AI prompt all follow it. Operators can set a server default with `DEFAULT_UNIT_SYSTEM`; stored telemetry is never rewritten. |
| **CSV export** | Download any session with auto-discovered PID columns — ready for Excel, Google Sheets, or Python notebooks. |
| **Print-to-PDF session report** | A "🖨️ Print / PDF" button renders the session as a clean print-ready report — expanded diagnostic charts, a min/max/median stats table, and the AI analysis — for saving as PDF. |
| **BYOK AI analysis** | Connect your own LLM (OpenAI, Anthropic, DeepSeek, Ollama, or any OpenAI-compatible endpoint) for per-session diagnostic insights. |
| **DeepSeek first-class** | `deepseek-v4-flash` / `deepseek-v4-pro` with chain-of-thought Thinking Mode and configurable reasoning effort (High / Max). |
| **PID decode engine** | Auto-discovers every OBD-II parameter from Torque's `values` JSONB — no schema changes when you add new PIDs. |
| **Session management** | Auto-named trips (`Trip DDMMYYYY HH:MM AM/PM`), inline rename, freeform notes with auto-save. |
| **Multi-vehicle support** | Define named vehicle profiles (make, model, year, engine size), assign sessions to vehicles, filter session list by vehicle. |
| **Fleet overview** | One page comparing every vehicle's session count, last activity, and peak RPM/speed over a 30/90/180/365-day window — built from the denormalized session summaries, so it stays one query no matter how much telemetry you have. |
| **Cross-vehicle analysis history** | Browse and export all AI analyses across sessions and vehicles in one view — paginated, filterable, exportable as Markdown, with **per-row delete** from the session panel or Settings → Analysis History. |
| **Configurable data retention** | Opt-in TimescaleDB retention policy auto-deletes telemetry older than 90/120/180/365 days — off by default (all data kept indefinitely), toggled from the Settings page by the admin. A separate **analysis retention** control (Off/90/120/180/365) prunes cached AI-analysis rows on a 6-hour schedule. |
| **Admin-controlled server settings** | The first registered user is the site admin: registration toggle, upload-token rotation, LLM provider config, timezone, both retention policies, and the map basemap (Standard OSM by default — keyless and needs nothing; CARTO basemaps are an opt-in upgrade using the admin's CARTO API key, admin-only via `PUT /api/settings`); other users keep their own sessions, vehicles, and analysis history. |
| **API-key upload auth** | Token authentication is **required** for Torque Pro uploads (`UPLOAD_API_TOKEN` — the 2026 security baseline); requests presenting a matching token also skip the per-IP rate limiter so reconnect bursts are never throttled. |
| **React Router v8** | Frontend routing on `react-router` 8.5.3 (exact pin, replacing `react-router-dom`), clearing the six 8.0–8.5.0 advisories — five of which need SSR/RSC/server actions, none of which this SPA uses. |

## Quick start

```bash
# Download the production files
mkdir -p ~/torquedash && cd ~/torquedash
curl -O https://raw.githubusercontent.com/moesix/torque-dash-next/master/docker-compose.yml
curl -O https://raw.githubusercontent.com/moesix/torque-dash-next/master/.env.example

# Create your .env and edit with your settings
cp .env.example .env
nano .env

# Generate an upload API token (required for production) and set it in .env
openssl rand -hex 24  # for UPLOAD_API_TOKEN

# Start the stack
docker compose up -d
```

Then open **http://localhost:8080**.

> The app **will not start** without `DATABASE_URL` and `SESSION_KEYS`. In the compose recipe `DATABASE_URL` is composed by `docker-compose.yml` from `POSTGRES_DB` / `POSTGRES_USER` / `POSTGRES_PASSWORD` — set the password with `openssl rand -base64 24`. For a manual (non-compose) run, set `DATABASE_URL` yourself. Generate `SESSION_KEYS` with `openssl rand -hex 24`. As of 2026, `UPLOAD_API_TOKEN` is the required security baseline for uploads: generate it with `openssl rand -hex 24` and set it in `.env`, or generate one from the Settings page after first login. See the full config reference below.

## Connect Torque Pro

In Torque Pro → *Settings → Web Preferences*:

| Setting | Value |
|---------|-------|
| Server URL | `https://<your-host>/api/upload` |
| Email address | The email you registered with |
| Broadcast as HTTP | Header: `Authorization: bearer <UPLOAD_API_TOKEN>` |

After creating all user accounts, disable public registration via the Settings UI or set `DISABLE_REGISTRATION=true` in your `.env` file.

## Screenshots

<details>
<summary><strong>Login</strong></summary>

<p align="center">
  <img src="./imgs/tdn-login.png" width="100%" alt="Mobile login screen">
</p>

</details>

<details>
<summary><strong>Session dash with overlay charts</strong></summary>

<p align="center">
  <img src="./imgs/tdn-dash-session.png" width="100%" alt="Session replay view with overlay chart showing multi-series PID data and a Leaflet GPS map with color-coded speed trace">
</p>

</details>

<details>
<summary><strong>Session list</strong></summary>

<p align="center">
  <img src="./imgs/tdn-session-list.png" width="100%" alt="Session list with summary cards showing trip duration and max speed">
</p>

</details>

<details>
<summary><strong>AI-powered session reasoning & analysis</strong></summary>

<p align="center">
  <img src="./imgs/tdn-ai-analysis-content.png" width="100%" alt="AI analysis panel showing a diagnostic summary generated from session telemetry data">
</p>

<p align="center">
  <img src="./imgs/tdn-ai-analysis-reasoning.png" width="100%" alt="AI analysis panel showing a reasoning, if enabled, generated from session telemetry data">
</p>

</details>

<details>
<summary><strong>Primary & Dedicated Time Series Graph</strong></summary>

<p align="center">
  <img src="./imgs/tdn-graphs.png" width="100%" alt="Combined time-series charts for a telemetry session">
</p>

</details>

<details>
<summary><strong>Map Mode</strong></summary>

<p align="center">
  <img src="./imgs/tdn-mapviewmode.png" width="100%" alt="Leaflet GPS map with color-coded speed track">
</p>

</details>

<details>
<summary><strong>Settings: User Registration, Bearer Token, AI Provider</strong></summary>

<p align="center">
  <img src="./imgs/tdn-settings01.png" width="100%" alt="Mobile AI provider settings panel with DeepSeek selected">
</p>

</details>

<details>
<summary><strong>Settings: User Registration, Bearer Token, AI Provider</strong></summary>

<p align="center">
  <img src="./imgs/tdn-settings02.png" width="100%" alt="Mobile AI provider settings panel with DeepSeek selected">
</p>

</details>

<details>
<summary><strong>Settings: Vehicles, Timezone, Data Retention</strong></summary>

<p align="center">
  <img src="./imgs/tdn-settings03.png" width="100%" alt="Mobile AI provider settings panel with DeepSeek selected">
</p>

</details>

<details>
<summary><strong>Mobile — AI analysis</strong></summary>

<p align="center">
  <img src="./imgs/tdn-mobile-ai-analysis.jpg" width="100%" alt="Mobile AI analysis view with streaming diagnostic output">
</p>

</details>

## How it works

| Layer | Stack |
|-------|-------|
| Backend | Node.js + Express 4, Sequelize 6, PostgreSQL / TimescaleDB 2.29 |
| Frontend | React 19 + Vite 8 + TypeScript 7, Tailwind CSS 4, react-router 8, ECharts, Leaflet |
| Deploy | Docker Compose: `db` (TimescaleDB) + `backend` + `frontend` (nginx) |

## Configuration

<details>
<summary>Full environment variables reference</summary>

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | **REQUIRED** | PostgreSQL/TimescaleDB connection string. App crashes on startup if missing. |
| `POSTGRES_PASSWORD` | **REQUIRED** | Database password for Docker deployments. Generate with `openssl rand -base64 24`. |
| `SESSION_KEYS` | **REQUIRED** | Comma-separated express-session secrets. App crashes on startup if missing. |
| `DEFAULT_UNIT_SYSTEM` | `metric` | Server default unit system: `metric`, `us`, or `uk`. Invalid values crash startup. A user who explicitly chose a system overrides it; users who have not chosen (`Users.unitSystem` NULL) inherit it. Changing it never rewrites stored rows. |
| `PORT` | `3000` | Backend HTTP port. |
| `NODE_ENV` | _(unset)_ | Optional. `production` skips the app-internal `sequelize.sync()` in `app.js`. The Docker image CMD runs `node scripts/migrate.js && node app.js` and does not sync at all, regardless of NODE_ENV; the migrations create an empty database's baseline tables too, so a fresh database boots migrations-only. |
| `COOKIE_SECURE` | `false` | `true` to set `Secure` on session cookies (requires HTTPS). `SameSite` is derived from it in `app.js` (`none` when true, else `lax`) — there is no separate `COOKIE_SAMESITE` variable. |
| `CORS_ORIGINS` | _(empty)_ | Comma-separated allowed origins for cross-origin API access. Also serves as the CSRF trust list. Not needed in the default same-origin nginx deployment; set it only when the SPA is served from a different origin. |
| `PUBLIC_ORIGIN` | _(unset)_ | Overrides the expected CSRF origin. Set when nginx terminates HTTPS but forwards HTTP to the backend. |
| `UPLOAD_API_TOKEN` | **REQUIRED for production** | Uploads require `Authorization: Bearer <token>`; without a matching header they return 401. Set here — the env value wins and locks the Settings UI — or generate from the Settings page after first login. |
| `UPLOAD_RATE_LIMIT_MAX` | `600` | Max uploads per window per IP. |
| `UPLOAD_RATE_LIMIT_WINDOW_MS` | `60000` | Upload rate-limit window in milliseconds. |
| `AUTH_RATE_LIMIT_MAX` | `10` | Max login/register requests per window per IP. |
| `AUTH_RATE_LIMIT_WINDOW_MS` | `60000` | Auth rate-limit window in milliseconds. |
| `WRITE_RATE_LIMIT_MAX` | `30` | Max authenticated mutations per window per IP. |
| `WRITE_RATE_LIMIT_WINDOW_MS` | `60000` | Write rate-limit window in milliseconds. |
| `READ_RATE_LIMIT_MAX` | `600` | Max requests to all other `/api` routes per window per IP. |
| `READ_RATE_LIMIT_WINDOW_MS` | `60000` | Global `/api` rate-limit window in milliseconds. |
| `AI_RATE_LIMIT_MAX` | `10` | Max AI analysis starts per window per IP (each hit calls an external LLM API). |
| `AI_RATE_LIMIT_WINDOW_MS` | `60000` | AI analysis rate-limit window in milliseconds. |
| `DISABLE_REGISTRATION` | _(unset)_ | If `true`, public sign-up is disabled. |
| `LLM_ENCRYPTION_KEY` | _(unset)_ | 64-char hex key for AES-256-GCM encryption of LLM API keys at rest. Generate with `openssl rand -hex 32`. Required for AI analysis feature. |

For detailed deployment instructions, troubleshooting, and reverse proxy setup, see [docs/deployment.md](docs/deployment.md).

</details>

## Security

For vulnerability reporting and the supported-version policy, see [SECURITY.md](SECURITY.md).

**Upload authentication:** Uploads require `Authorization: Bearer <token>` with your configured `UPLOAD_API_TOKEN` — token authentication is mandatory (the 2026 baseline), and email alone is never sufficient once a token exists. Email-only ingestion happens only when no token is configured anywhere (env or Settings UI) — a discouraged bootstrap mode that is insecure for production and should be closed off before exposing the server. If upgrading, add your token in Torque Pro → *Settings → Advanced → HTTP Auth Token*. Requests presenting a matching token **bypass the upload rate limiter** — the known uploader's reconnect bursts are never `429`'d, and the exemption is keyed on the secret token, not a spoofable query param.

**Administrator model:** The **first registered user is the site admin** (`isAdmin`); on upgraded deployments the lowest-id account is promoted automatically. Only the admin may change server settings — registration toggle, upload-token rotation, LLM provider config, timezone, and data-retention policies (`PUT /api/settings`, `POST /api/settings/upload-token` return `403` for everyone else). Non-admin users still manage their own sessions, vehicles, and analysis history. See the [deployment guide](docs/deployment.md) for the `scripts/promote-admin.js` recovery path.

**Password changes:** Users can change their password via `POST /api/users/change-password`. This validates the current password, enforces a minimum length of 8 characters, and invalidates all other sessions by bumping the user's `tokenVersion`. Bcrypt salt factor is 10.

**Registration control:** After creating accounts, the admin can disable public sign-up via the Settings UI toggle or set `DISABLE_REGISTRATION=true` in `.env`.

**BYOK LLM keys need TLS:** Set `COOKIE_SECURE=true` (or terminate TLS at the edge before the app) before configuring BYOK LLM API keys — otherwise your provider keys are submitted over plain HTTP. Custom LLM endpoints are SSRF-checked server-side (`lib/ssrfGuard.js`).

## Docs

| Document | Description |
|----------|-------------|
| [Deployment guide](docs/deployment.md) | Docker Compose setup, env vars, backup/restore, troubleshooting |
| [Architecture](docs/architecture.md) | System topology, backend internals, data flow, API contract |
| [Development](docs/development.md) | Contributing guide, known issues, manual setup, PID backfill |

## License

MIT — see [LICENSE](./LICENSE). This project is a modernization of, and is grateful for, the original [torque-dash](https://github.com/davekrejci/torque-dash) by David Krejci. Attribution is recorded in [NOTICE](./NOTICE).
