# AGRO NOVA — Smart Agriculture

GitHub-ready source export of AGRO NOVA. This repository contains the existing dashboard frontend, a portable optional Node.js/SQLite backend, regression tests, and the standalone ESP32 hotspot firmware.

## File structure

- docs/index.html — website entry point
- docs/style.css — entire dashboard styling and responsive layout
- docs/app.js — sensors, graphs, weather, market tools, irrigation, voice, OLED preview, USB serial
- docs/upgrade.js — crop/soil/disease catalog, recommendation rules, file import, admin and hardware settings
- docs/manifest.json — web app manifest
- docs/sw.js — offline caching (only static website assets)
- server/server.mjs — HTTP server and server-side password/session authentication
- server/api.mjs — validated database and configuration API
- server/schema.sql — SQLite schema
- firmware/AGRO_NOVA_Offline/AGRO_NOVA_Offline.ino — independent ESP32-hosted dashboard
- tests/ — verification tests
- .env.example — server configuration template, no real credentials
- .gitignore — excludes credentials and runtime databases

## Option A: GitHub Pages (static website)

1. Create a GitHub repository, for example agro-nova.
2. Extract this ZIP and upload its contents to the repository, preserving the folders.
3. In the repository, open Settings → Pages.
4. Choose Deploy from a branch, then the main branch and the /docs folder. Save.
5. Open your published GitHub Pages URL after deployment.

The website works with a repository subpath (no root-only paths). There is no build step for Pages. You can also edit the docs/ files and push updates.

**Limitations:** Pages runs only static HTML/CSS/JavaScript. It cannot run the Node.js backend. The static site displays explicit demo data by default and can receive serial readings, evaluate sample rules, render charts, perform basic image screening, and access online services when available. Admin editing and persistent shared database are disabled without the backend. For hardware, use desktop Chrome/Edge Web Serial on HTTPS, or connect the ESP32 hotspot and open the separate board-hosted dashboard. A secure remote Wi-Fi bridge needs separate setup.

## Option B: full website with a persistent database and administrator portal

Requires Node.js 24 or later. The server uses built-in SQLite and has no external npm dependencies.

1. Copy .env.example to .env (do not commit .env).
2. Set AGRO_ADMIN_PASSWORD to a unique password of at least 14 characters. For local testing keep HOST and PUBLIC_ORIGIN at their defaults.
3. From the repository root, run:

    npm start

4. Open http://localhost:4173 and go to Administration. Sign in with the password you set.
5. Upload your verified crop, soil or disease references with their source fields. Configure the battery percentage and advisory thresholds. Data is stored in data/agro-nova.sqlite by default, not in browser storage alone.

For public full-stack deployment, deploy the Node server on a host that supports Node 24, set a strong admin password via that host's secret manager, set PUBLIC_ORIGIN to the actual HTTPS origin, set HOST=0.0.0.0 if required by the host, set PORT to its assigned port, and configure the host's HTTPS reverse proxy. Use a persistent disk for AGRO_DB_PATH. Serve the website and API from the same origin; the GitHub Pages URL and the full-stack URL are distinct. Do not expose the raw HTTP service to the Internet. Do not put credentials in JavaScript or a public repo. The portable server has one administrator account, an HttpOnly SameSite=Strict cookie, origin checks, a login rate limit and session expiry. Sessions are in memory and revoked on restart or a new login. This is a project prototype, not an independently audited production security system.

Normal users can read the shared catalogue and the manually configured battery percentage but cannot modify them. The new SQLite database starts with no uploaded records. Existing hosted data and credentials are not exported. Add records in the admin portal, or explicitly choose the illustrative built-in examples. Database contents are not synchronized with the original hosted site or the ESP32's LittleFS database.

## ESP32 hotspot

The firmware is an independent sketch for the classic ESP32 Dev Module. Before uploading, change the placeholder ADMIN_PASSWORD and the default AP_PASSWORD. Install ArduinoJson 7, DHT sensor library, Adafruit Unified Sensor, Adafruit GFX, and Adafruit SSD1306. Use a flash partition with a filesystem.

Connect to AGRO-NOVA and visit http://192.168.4.1. The board directly serves its own copy of the dashboard; it does not require GitHub or Node. It retains manual relay controls, 115200-baud USB serial, joystick navigation, and OLED pages. Calibrate the soil sensor before running the relay. Disconnect the pump during the first relay polarity test. The pump needs its own suitable supply and relay driver; never power a motor from an ESP32 GPIO.

The hotspot is private HTTP, not public HTTPS. Real internet weather/market services or external AI need internet. Plant image analysis is basic visual screening unless a separately configured compatible AI endpoint is available. Disease and crop recommendations are rule-based assessments of data, not a diagnosis or validated model. Forecast rainfall in mm is not supplied by a binary rain sensor. Water usage estimates depend on administrator-configured flow. No physical ESP32 or external service was tested for this export.

## Test

    npm test

Tests cover dashboard templates, sample crop/disease rule evaluation, CSV parser, administrator UI, anonymous and forged-identity write rejection, origin checks, persistent SQLite records/configuration, dataset validation, and public assets. Actual sensors, relay/pump, browser-specific capabilities (USB, Excel import, speech), remote hosting, and internet services need real-device/deployment testing.
