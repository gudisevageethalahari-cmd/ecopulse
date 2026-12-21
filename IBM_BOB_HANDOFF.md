# IBM Bob handoff — EcoPulse

## Objective
Continue the EcoPulse MSME industrial energy optimisation hackathon prototype in IBM Bob. Preserve the product direction and honest prototype boundaries.

## Existing implementation
- Frontend: public/index.html, public/app.css, public/app.js (plain HTML/CSS/JavaScript; no build step).
- Backend: api/data.js and api/health.js (Hatchable-specific API handler contract).
- Database: migrations/001_ecopulse.sql and seed.sql (PostgreSQL).
- Product guide: README.md.

## Portability warning
The current live deployment is hosted on Hatchable and uses its database and SDK. It is NOT deployed to IBM Cloud. IBM Bob should migrate the backend and database integration to the chosen IBM target rather than assuming Hatchable's import "hatchable" or API routing will work in IBM.

Suggested IBM architecture to evaluate:
1. Frontend: static web app hosting or IBM Code Engine.
2. API: IBM Code Engine container/service or IBM Cloud Functions, depending on the team's selected account and region.
3. Data: IBM Cloud Databases for PostgreSQL (or the approved managed database service).
4. Device ingestion: MQTT broker / IoT gateway or HTTPS API through an authenticated gateway.
5. Notifications: IBM Event Notifications and an approved email/SMS/WhatsApp provider, subject to consent and credentials.
6. Vision: optional image upload/storage plus a separately evaluated and validated vision inference service.

These are architecture suggestions, not provisioned IBM resources. Confirm availability, pricing, region, credentials and service lifecycle in the IBM account before implementation.

## Bob implementation tasks
- Inspect every source file before changing it.
- Port API route handlers to the selected IBM runtime and use parameterised SQL.
- Preserve schema entities: machines, telemetry, alerts, maintenance, app_settings.
- Add device identity, per-device credentials, HMAC signatures, TLS, timestamp/replay protection, input validation, rate limiting and machine-to-device authorisation before field deployment.
- Add real time-series history and shift/production context before forecasting; do not call a formula-based projection AI.
- Add a real, validated computer-vision model only if images are lawfully collected and the model is tested for the target equipment.
- Implement persistent inspection records; current camera preview/capture is browser-local and notes are not stored.
- Implement outbound notifications only after owner contact verification, opt-in/consent, provider setup, retry policy and audit logging.
- Add tests for threshold boundaries, duplicate alerts, invalid telemetry, authentication, authorisation and maintenance lifecycle.
- Keep a clear demo mode banner until real calibrated hardware data is connected.

## Demo narrative
EcoPulse brings energy consumption and equipment health into one dashboard. Meter telemetry identifies unusually high electricity use; temperature and vibration signals help flag abnormal operating conditions; owners can review alerts and schedule maintenance. Camera preview is a supporting visual-inspection workflow, not an electrical meter and not AI defect detection in this version.

## Safety and truthfulness
Do not connect to or control industrial machinery from this prototype. Do not use demo readings for operational decisions. Do not recommend replacing a machine based on one threshold breach. Confirm with qualified technicians and manufacturer guidance. Camera installation must respect worker privacy and machine guarding.
