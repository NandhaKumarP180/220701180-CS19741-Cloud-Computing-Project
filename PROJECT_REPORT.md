# Classroom Booking System – Project Report

## 1) Executive Summary
A production‑ready web application for discovering, booking, and managing classrooms on campus. It provides a React frontend hosted on Azure Static Web Apps and a Node.js backend hosted on Azure Container Apps with Azure Cosmos DB as the database. The system includes an admin workflow and an AI‑assisted room suggestion endpoint.

Live URLs:
- Frontend: https://kind-bush-0518bbf0f.3.azurestaticapps.net
- API Base: https://classroom-api.blueplant-0f69d852.eastus.azurecontainerapps.io/api
- Health: https://classroom-api.blueplant-0f69d852.eastus.azurecontainerapps.io/api/health

## 2) Core Features
- Available Rooms: List all active rooms with capacity, building, and features.
- Book a Room: Submit booking requests with time range, purpose, and requester details.
- My Bookings: View personal bookings (client-side filtered in this version).
- Admin Panel: Approve or deny booking requests.
- AI Suggestions: Recommend suitable rooms by capacity/features and existing bookings.
- Production CI/CD: GitHub Actions deploys frontend and backend on pushes to main.
- HTTPS End‑to‑End: Both frontend and backend served over TLS.

## 3) Architecture Overview
- Frontend (Static + SPA)
  - React 18 + Vite 5 built SPA.
  - Deployed to Azure Static Web Apps (global CDN, HTTPS, free tier).
  - Uses an environment variable `VITE_API_BASE` during build to target the API.

- Backend (Containerized API)
  - Minimal Node.js (native `http`) server, no Express; single file `simple-server.js`.
  - Deployed as a Docker image to Azure Container Apps.
  - Reads settings from environment variables (local dev via `local.settings.json`).
  - Provides CORS headers and JSON responses.

- Database
  - Azure Cosmos DB (Core SQL API).
  - Database: `classroom-booking`.
  - Containers: `rooms` (partition key `/building`), `bookings` (partition key `/id`).

- CI/CD
  - GitHub Actions workflows:
    - `deploy-frontend.yml`: Builds with Vite and deploys to Azure Static Web Apps.
    - `deploy-backend.yml`: Builds and pushes Docker image to ACR, then updates the Container App.
    - `ci.yml`: Basic build checks for both frontend and backend.

## 4) Tech Stack
- Frontend
  - React 18, ReactDOM 18
  - Vite 5 (build/dev server)
  - Azure Static Web Apps (hosting, CDN, SSL)

- Backend
  - Node.js 18 (native `http` server)
  - `@azure/cosmos` for DB access
  - Docker (image packaging)
  - Azure Container Apps (orchestrated container hosting, HTTPS ingress)
  - Azure Container Registry (image storage)

- Database
  - Azure Cosmos DB (Core SQL)

- DevOps
  - GitHub Actions, GitHub Secrets

## 5) Data Model
- Room
  - `id: string`
  - `name: string`
  - `building: string`
  - `capacity: number`
  - `features?: string[]` (e.g., projector, whiteboard)
  - `active: boolean`

- Booking
  - `id: string`
  - `roomId: string`
  - `requesterEmail: string`
  - `requesterName: string`
  - `purpose: string`
  - `startIso: string (ISO datetime)`
  - `endIso: string (ISO datetime)`
  - `status: 'pending' | 'approved' | 'denied'`
  - Timestamps: `createdAtIso`, `approvedAtIso?`, `deniedAtIso?`

## 6) API Endpoints
Base URL: `https://classroom-api.blueplant-0f69d852.eastus.azurecontainerapps.io/api`

- GET `/rooms`
  - Returns all rooms. In production, the API ensures Cosmos is ready and auto‑seeds sample rooms if empty; falls back to safe mock data if needed.

- GET `/bookings?roomId=&date=`
  - Returns bookings, optionally filtered by `roomId` and `date` (YYYY-MM-DD).

- POST `/bookings`
  - Body: `{ roomId, requesterEmail, requesterName, purpose, startIso, endIso }`.
  - Validates required fields, date formats, and start<end. Checks for conflicts among approved bookings.

- PATCH `/bookings/:id/approve`
  - Marks booking as approved and sets `approvedAtIso`.

- PATCH `/bookings/:id/deny`
  - Marks booking as denied and sets `deniedAtIso`.

- POST `/ai/suggestRoom`
  - Body: `{ date (YYYY-MM-DD), time (HH:mm), capacity, purpose }`.
  - Suggests rooms by capacity, availability, and features (projector preferred for lectures/seminars).

- GET `/health`
  - Returns `{ ok: boolean, cosmos: boolean, sample?: number, error?: string }`.

## 7) Frontend Integration
- Config: `frontend/src/config.js`
  - `export const API_BASE = import.meta.env.VITE_API_BASE || 'https://classroom-api.blueplant-0f69d852.eastus.azurecontainerapps.io/api'`
- Example usage in components:
  - `fetch(`${API_BASE}/rooms`)` to load rooms
  - `fetch(`${API_BASE}/bookings`)` to load bookings

## 8) Environments & Secrets
Environment variables (do not hardcode secrets in code):
- Required
  - `COSMOS_ENDPOINT`
  - `COSMOS_KEY`
  - `COSMOS_DATABASE` (default `classroom-booking`)
  - `ADMIN_PASSPHRASE` (for admin actions, if enforced at UI/API)
- Frontend build
  - `VITE_API_BASE`
- GitHub repository secrets
  - `AZURE_STATIC_WEB_APPS_API_TOKEN`
  - `ACR_USERNAME`, `ACR_PASSWORD`
  - `AZURE_CREDENTIALS` (JSON for azure/login)

## 9) Deployment Flow (CI/CD)
- Push to `main` triggers:
  - Frontend: Build with Vite → Upload `dist/` via `Azure/static-web-apps-deploy@v1`.
  - Backend: Docker build → Push to ACR → `az containerapp update` with new image tag.
- Manual redeploy: Re‑run the respective GitHub Actions workflows.

## 10) Local Development
- Backend
  - `cd api && npm install`
  - Configure `local.settings.json` with Cosmos credentials.
  - `node setup-cosmos.js` to ensure DB/containers exist.
  - `node seed-db.js` to insert sample rooms/bookings.
  - `node simple-server.js` (listens on `http://localhost:7072`)

- Frontend
  - `cd frontend && npm install`
  - Create `.env` with `VITE_API_BASE=http://localhost:7072/api`
  - `npm run dev` (Vite dev server)

## 11) Reliability & Error Handling
- `/api/rooms` is resilient:
  - If Cosmos query fails or returns empty, the API ensures schema, seeds sample rooms, and returns data.
  - If Cosmos still isn’t reachable, responds with mock rooms so the UI never displays a fatal error.
- CORS: `*` for simplicity; restrict in production as needed.

## 12) Testing & Validation
- Basic build checks via `ci.yml`.
- Manual validation steps
  - Visit frontend and ensure the Available Rooms list renders.
  - Use `/health` and `/rooms` to check API readiness.
  - Create bookings and approve/deny in Admin Panel.

## 13) Security Considerations
- HTTPS enforced for frontend and backend.
- Secrets managed via GitHub Secrets and environment variables.
- Improve by:
  - Restricting CORS to the frontend domain.
  - Using proper auth (tokens/roles) for admin endpoints.
  - Validating inputs server‑side beyond current checks.

## 14) Known Limitations & Future Work
- No persistent auth for users/admins; add JWT/Entra ID.
- Basic UI/UX; can add search, filters, pagination.
- Add rate limiting and structured logging.
- Add automated tests and infra monitoring/alerts.

## 15) One‑Paragraph Summary (Paste into ChatGPT)
“Build a production‑ready Classroom Booking System: React+Vite SPA on Azure Static Web Apps calling a Node.js (native http) API on Azure Container Apps, with Azure Cosmos DB (Core SQL) for storage. Features: list available rooms, create/approve/deny bookings, and AI suggestions for best rooms. CI/CD via GitHub Actions builds the frontend with `VITE_API_BASE` and deploys Dockerized backend through ACR to Container Apps. API endpoints include `/rooms`, `/bookings`, `/ai/suggestRoom`, and `/health`. Security is HTTPS end‑to‑end; secrets via GitHub Secrets. The API auto‑seeds rooms if Cosmos is empty and returns safe mock data on failures to keep the UI reliable.”
