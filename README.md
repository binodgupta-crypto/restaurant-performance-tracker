# Restaurant Performance Tracker - One-Click Deploy Bundle (Railway)

This repository contains a ready-to-deploy backend (Node.js + Postgres) and a simplified frontend (React + Vite).
The frontend is simplified to be independent of custom UI libraries so it can be deployed immediately.

## Quick local run (requires Docker)
1. Copy `.env.example` to `.env` and edit if needed.
2. Run:
   ```
   docker compose up --build
   ```
3. Web UI will be available at `http://localhost:3000` (via the web service).
4. API will be available at `http://localhost:4000/health`

## Deploy to Railway
1. Push this repository to GitHub.
2. On Railway, create a new project and **Deploy from GitHub**.
3. Add environment variables in Railway (Project → Variables) matching `.env.example`.
4. Add Railway Postgres plugin or let docker-compose run Postgres.
5. Deploy and copy the public web URL to share with outlets.

Demo users (seeded):
- Manager: manager@demo / manager
- Outlet: kormgr@demo / outlet
- Outlet: indmgr@demo / outlet

If you want, I can also generate the GitHub-ready ZIP file for download (this is provided here), or I can walk you step-by-step through Railway deployment.
