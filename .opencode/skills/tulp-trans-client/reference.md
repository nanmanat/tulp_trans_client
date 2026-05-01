# TULP Trans Project Reference

This document is the factual baseline for the `tulp-trans-client` skill.
It summarizes what exists in this repository for requirement conversations.

## 1) Repository structure

- `backend/` — Node.js + Express API for booking, trips, scanner, GPS, admin, reports.
- `frontend_ship/` — Expo/React Native passenger app.
- `frontend_scanner/` — Expo/React Native scanner app for trip operations.
- `frontend_ship_web-admin/` — React + Vite web admin app.
- `docker-compose.yml` — root runtime compose file (currently malformed; see caveats).

Sources:
- `backend/package.json`
- `frontend_ship/package.json`
- `frontend_scanner/package.json`
- `frontend_ship_web-admin/package.json`
- `docker-compose.yml`

## 2) Backend overview

### 2.1 Runtime and middleware

- App bootstrap in `backend/app.js`:
  - `helmet`, `cors`, JSON/urlencoded body parsing.
  - Global rate limiter on `/api/` (`RATE_LIMIT_WINDOW_MS`, `RATE_LIMIT_MAX_REQUESTS`).
  - Trips-specific limiter on `/api/v1/trips` and `/api/v1/schedules`.
  - Mounts `app.use('/api/v1', routes)` and `app.use('/api/scanner', scannerRoutes)`.
- Server startup in `backend/server.js`:
  - Starts Express server.
  - Initializes cron jobs via `initCronJobs()`.
  - Handles graceful shutdown (`SIGTERM`, `SIGINT`) and stops cron jobs.

Sources:
- `backend/app.js`
- `backend/server.js`

### 2.2 API route groups

Main route registry:
- `auth`, `routes`, `bookings`, `schedules`, `trips`, `users`, `driver`, `scanner`, `gps`, `announcements`, `notifications`, `stops`, `admin`, `vehicle`, `feedback`, `bus-routes`, `report`.
- API health endpoint: `GET /api/v1/health`.
- API index endpoint returns endpoint map and admin endpoint notes.

Source:
- `backend/src/routes/index.js`

### 2.2.1 Route group quick map (registered prefixes)

Observed in central router registration:

- `/api/v1/auth` → auth/login/profile/token flows
- `/api/v1/routes` → route entities
- `/api/v1/bookings` → booking lifecycle + QR endpoints
- `/api/v1/schedules` → schedule/trip template operations
- `/api/v1/trips` → generated trip instances and trip queries
- `/api/v1/users` → user profile and user-side operations
- `/api/v1/driver` → driver operations
- `/api/v1/scanner` → scanner-related API under v1
- `/api/v1/gps` → GPS ingestion/tracking APIs
- `/api/v1/announcements` → news/announcement APIs
- `/api/v1/notifications` → notification APIs
- `/api/v1/stops` → stop resources
- `/api/v1/admin` → admin-oriented endpoints
- `/api/v1/vehicle` → vehicle resources
- `/api/v1/feedback` → feedback APIs
- `/api/v1/bus-routes` → route-stop mapping APIs
- `/api/v1/report` → reporting APIs

Also mounted separately in app bootstrap:
- `/api/scanner` → scanner-specific route group (non-`/api/v1` mount).

Sources:
- `backend/src/routes/index.js`
- `backend/app.js`

### 2.3 Domain models and associations

Core models:
- `User`, `Vehicle`, `Driver`, `BusRoute`, `BusStop`, `RouteStop`, `BusSchedule`, `Booking`, `Trip`, `BusTracking`, `Scanner`.

Key relationships (high-level):
- User ↔ Booking
- Vehicle ↔ BusSchedule, Trip, BusTracking
- Driver ↔ BusSchedule
- BusRoute ↔ BusSchedule, RouteStop
- BusStop ↔ RouteStop, Booking pickup/dropoff
- BusSchedule ↔ Trip
- Trip ↔ Booking
- Scanner ↔ BusTracking

Optional model loading is present for `NewsAnnouncement`, `Notification`, `Feedback`, `QRUsageLog`, `UsageStatistics` with try/catch requires.

Source:
- `backend/src/models/index.js`

### 2.4 Booking and ticketing behavior (code-observed)

`BookingService` includes:
- Booking creation flow with transaction and validations:
  - Trip availability check.
  - Time-period uniqueness constraints for user/day/direction.
  - Booking deadline validation (implemented as ~1 minute before departure in code).
  - Stop validation.
  - QR generation and persistence to booking.
- Booking retrieval/filtering and detailed response mapping.
- Cancellation rules (reject within 2 hours before departure).
- QR retrieval/regeneration if expired.
- QR scan/check-in flow and verification helper.
- User booking summaries and available slot calculation.

Source:
- `backend/src/services/bookingService.js`

### 2.5 Trip generation and querying

`TripService` includes:
- Generate trips for a date from active schedules (`booking_enabled: true`).
- Generate upcoming trips for N days.
- Date-based trip querying with filters and deep includes.
- Response transform that enriches route first/last stop and booking flags.
- Booking eligibility/deadline/perk timing logic.
- Capacity statistics and seat availability update helpers.

Source:
- `backend/src/services/tripService.js`

### 2.6 QR service and scanner service

`QRCodeService` provides:
- QR generation (`toDataURL` PNG and SVG variant).
- Token/hash-based validation and expiry checks.
- Booking-linked verification and optional check-in helper.

`ScannerService` provides:
- Scanner login (`/api/scanner/login` used by scanner frontend).
- Hardcoded scanner↔vehicle mapping in service constructor.
- QR scan logging and stats/history retrieval.
- Bus location update and scanner schedule retrieval.

Sources:
- `backend/src/services/qrCodeService.js`
- `backend/src/services/scannerService.js`

### 2.7 GPS tracking behavior

`GPSTrackingService` includes:
- In-memory caches for active locations, route stops, vehicle-route mapping, tracking progress.
- Route stop loading from `RouteStop` + `BusStop`.
- Vehicle-route mapping inferred from schedules.
- GPS webhook ingestion with nearest-stop detection.
- Route progress and destination-reached logic (consecutive visits at last stop).
- Active location retrieval with optional route filtering.

Source:
- `backend/src/services/gpsTrackingService.js`

### 2.8 Reporting and constants

- Reporting service aggregates booking details and derives summary stats (`total`, `used`, `noShow`).
- Constants define user types, booking statuses, time periods, direction semantics, feedback/notification types.

Sources:
- `backend/src/services/reportService.js`
- `backend/src/utils/constants.js`

### 2.9 Scheduled jobs and automation

Cron manager (`node-cron`) in Bangkok timezone:
- Initializes two recurring trip generation jobs (tomorrow and today backup).
- Tracks job logs and exposes status/trigger helpers.

Sources:
- `backend/src/utils/cronJobs.js`
- `backend/server.js`

### 2.9.1 Cron operational behavior details

Observed implementation details:

- Cron manager timezone is `Asia/Bangkok`.
- Two jobs are initialized and started:
  - "generate trips for tomorrow" job.
  - "generate trips for today" backup job.
- Job manager supports:
  - `getCronStatus()`
  - `triggerJob(jobName)` for manual execution
  - in-memory execution log with retention of recent entries.

Source:
- `backend/src/utils/cronJobs.js`

### 2.10 Backend scripts and dev tooling

Notable npm scripts:
- `start`, `dev`, `test`, `lint`, migrations/seeds.
- `generate:trips`, `cron:status`, `manual:generate-tomorrow`, `manual:generate-today`.

Stack indicators:
- Express, Sequelize, PostgreSQL (`pg`), JWT, QR code libs, Redis client, node-cron, multer/sharp, winston.

Source:
- `backend/package.json`

### 2.11 Middleware and validator landscape

Middleware present:

- `auth` middleware for token auth and role checks (`requireAdmin`, role gates, etc.)
- `scannerAuth` middleware for scanner endpoints
- `rateLimiter` middleware collection (api/login/booking/gps/admin/payment/feedback limiters)
- `validation` middleware for request validation handling
- `errorHandler` centralized error response middleware
- `cache` middleware module exists

Validator modules present:

- `authValidator.js`
- `bookingValidator.js`
- `tripValidator.js`
- `userValidator.js`

Sources:
- `backend/src/middleware/auth.js`
- `backend/src/middleware/scannerAuth.js`
- `backend/src/middleware/rateLimiter.js`
- `backend/src/middleware/validation.js`
- `backend/src/middleware/errorHandler.js`
- `backend/src/middleware/cache.js`
- `backend/src/validators/*.js`

## 3) Passenger app (`frontend_ship`)

### 3.1 App shell and navigation

- Entry uses auth-gated stack:
  - unauthenticated: `Login`
  - authenticated: `Tab`
- Bottom tabs: `Schedule`, `MyBooking`, `Location`, `Profile`.
- Extra stack pages: booking flow pages, news pages, booking detail pages, comment page.

Sources:
- `frontend_ship/App.js`
- `frontend_ship/src/components/layouts/navigationTab/NavbarTab.js`

### 3.2 Auth and secure storage

- Login via `POST /api/v1/auth/login`, stores token and user in secure storage.
- Logout clears secure storage.

Source:
- `frontend_ship/src/services/useAuth.js`

### 3.3 Service/API usage patterns

- Schedules:
  - `GET /api/v1/schedules`
  - `GET /api/v1/schedules/:id`
- Bookings:
  - `GET /api/v1/bookings`
  - `GET /api/v1/bookings/:id`
  - `POST /api/v1/bookings`
  - `PUT /api/v1/bookings/:id/cancel`
  - `GET /api/v1/bookings/:id/qr-code`
- Notifications:
  - `GET /api/v1/notifications`
- Announcements:
  - `GET /api/v1/announcements`
  - `GET /api/v1/announcements/:id`
- Feedback:
  - `POST /api/v1/users/feedback`

Sources:
- `frontend_ship/src/services/scheduleService.js`
- `frontend_ship/src/services/bookingService.js`
- `frontend_ship/src/services/notificationService.js`
- `frontend_ship/src/services/newsService.js`
- `frontend_ship/src/services/feedbackService.js`

### 3.4 Technology

- Expo 54, React Native 0.81, React Navigation, Secure Store, Axios.

Source:
- `frontend_ship/package.json`

## 4) Scanner app (`frontend_scanner`)

### 4.1 App shell

- Auth-gated stack:
  - unauthenticated: scanner `Login`
  - authenticated: `StartTrip`
- Camera scanning page: `CameraReading`.

Source:
- `frontend_scanner/App.js`

### 4.2 Scanner auth and actions

- Scanner login uses `POST /api/scanner/login`.
- StartTrip checks assigned vehicle from stored scanner payload.
- Camera page scans QR, parses JSON, calls scan API, and sends periodic GPS updates (~10s interval).

Sources:
- `frontend_scanner/src/services/useAuth.js`
- `frontend_scanner/src/pages/scanner/StartTrip.js`
- `frontend_scanner/src/pages/scanner/CameraReading.js`

### 4.3 Scanner service/API calls

- QR check service posts to `/api/v1/scanner/scan` with parsed QR payload.
- GPS updates post to `/api/v1/gps/webhook` with latitude/longitude/vehicle_id/timestamp.

Sources:
- `frontend_scanner/src/services/qrCheckService.js`
- `frontend_scanner/src/services/locationService.js`

### 4.4 Technology

- Expo 53, React Native 0.79, `expo-camera`, `expo-location`, nativewind.

Source:
- `frontend_scanner/package.json`

## 5) Web admin (`frontend_ship_web-admin`)

### 5.1 App shell and route protection

- App wrapped with `AuthProvider`.
- `ProtectedRoute` redirects unauthenticated users to `/`.
- Managed routes include home, schedule CRUD pages, route management pages, vehicle/driver pages, news pages, report, feedback.

Sources:
- `frontend_ship_web-admin/src/main.jsx`
- `frontend_ship_web-admin/src/context/AuthContext.jsx`
- `frontend_ship_web-admin/src/context/ProtectedRoute.jsx`
- `frontend_ship_web-admin/src/router/Routes.jsx`

### 5.2 Admin auth/API behavior

- Admin login via `POST /api/v1/auth/admin/login`.
- Token stored in cookie (`js-cookie`).
- Service modules consume token and call admin/resource endpoints.

Sources:
- `frontend_ship_web-admin/src/context/AuthContext.jsx`
- `frontend_ship_web-admin/src/services/scheduleService.js`
- `frontend_ship_web-admin/src/services/selectService.js`
- `frontend_ship_web-admin/src/services/driverApi.js`
- `frontend_ship_web-admin/src/services/vehicleApi.js`

### 5.3 Technology

- React 19 + Vite 7, React Router 7, Tailwind 4, Radix UI components, Axios.

Source:
- `frontend_ship_web-admin/package.json`

## 6) Infrastructure and operations

### 6.1 Docker compose (root)

- Defines `frontend` and `backend` services.
- Exposes frontend at `9005:80`, backend at `9003:9003`.
- Includes environment variables for DB, JWT, QR config, TU API, Redis, rate limiting, admin users.
- Mounts `./logs` and `./uploads` into backend container.

Source:
- `docker-compose.yml`

### 6.1.1 Root compose environment surface (observed groups)

Environment variables in compose are grouped by concern:

- Runtime: `NODE_ENV`, `PORT`
- Database: `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`
- Auth: `JWT_SECRET`, `JWT_REFRESH_SECRET`, expiry values
- QR: `QR_*` group (secret, expiry, scan limits, JWT issuer/audience)
- TU integration: `TU_API_URL`, `TU_API_APP_KEY`
- Redis: `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`
- Rate-limiting: `RATE_LIMIT_*`, `LOGIN_RATE_LIMIT_*`, `QR_SCAN_RATE_LIMIT_*`
- Admin/bootstrap config: `ADMIN_USERS`
- Booking/check-in settings: `BOOKING_DEADLINE_MINUTES`, `CHECK_IN_WINDOW_MINUTES`
- Logging toggles/levels: `LOG_LEVEL`, `LOG_QR_SCANS`, `LOG_SECURITY_EVENTS`

Source:
- `docker-compose.yml`

### 6.2 CI/CD and deployment hints

- Backend has `.gitlab-ci.yml` present.
- Additional compose for backend production exists.

Sources:
- `backend/.gitlab-ci.yml`
- `backend/docker-compose.prod.yml`

### 6.3 Runtime config files observed

- Backend runtime env files:
  - `backend/.env`
  - `backend/.env.example`
- Frontend runtime env files:
  - `frontend_ship/.env` (`EXPO_PUBLIC_API_URL`)
  - `frontend_scanner/.env` (`EXPO_PUBLIC_API_URL`)
  - `frontend_ship_web-admin/.env` (`VITE_BASE_URL`)

Source files:
- `backend/.env`
- `backend/.env.example`
- `frontend_ship/.env`
- `frontend_scanner/.env`
- `frontend_ship_web-admin/.env`

## 7) Known caveats and inconsistencies (code-observed)

Use these for realistic requirement discussions and risk awareness:

1. Root `docker-compose.yml` is malformed:
   - `LOG_SECURITY_EVENTS: ${LOG_SECURITY_EVENTS` is missing closing `}`.
2. Scanner QR payload mismatch risk:
   - scanner frontend sends `schedule_id` in QR payload,
   - booking/QR service logic commonly references `trip_id`.
3. Backend contains multiple implementations around QR/scan behavior (`bookingService`, `qrCodeService`, `scannerService`) that may overlap.
4. Mixed API base URL patterns in admin frontend:
   - Some services use `import.meta.env.VITE_BASE_URL`,
   - others hardcode `http://localhost:9003/api/v1`.

Sources:
- `docker-compose.yml`
- `frontend_scanner/src/services/qrCheckService.js`
- `backend/src/services/bookingService.js`
- `backend/src/services/qrCodeService.js`
- `backend/src/services/scannerService.js`
- `frontend_ship_web-admin/src/services/*.js`

5. Backend health endpoint mismatch risk across runtime artifacts:
   - App defines `/health` in bootstrap.
   - Some health checks/scripts reference `/api/v1/health`.

Sources:
- `backend/app.js`
- `backend/Dockerfile`
- `backend/docker-compose.prod.yml`
- `backend/package.json`

6. Port expectation inconsistency exists across files:
   - Dockerfile exposes/checks `3000`.
   - Env/compose commonly target `9003`.

Sources:
- `backend/Dockerfile`
- `backend/.env`
- `docker-compose.yml`
- `backend/docker-compose.prod.yml`

## 8) How the client-simulator should use this reference

When roleplaying as the TULP Trans client:

- Treat sections above as known project facts.
- For unclear questions:
  - answer at business level,
  - keep some uncertainty,
  - ask pointed follow-up questions.
- For clear questions:
  - provide direct scope/constraint/acceptance details,
  - stay consistent with module boundaries and capabilities here.
- If asked about non-documented details:
  - explicitly mark as not finalized,
  - provide a reasonable assumption and call it provisional.
