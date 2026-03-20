# Stockmarket Workspace

This repository contains a stock trading simulation project with separate frontend and backend applications.

## Projects

- `dsa-stockathon-frontend/`: React + Vite frontend for authentication, dashboards, and trading UI.
- `server/`: Node.js + Express backend with MongoDB models and REST APIs.
- `utils/`: Shared utility scripts.

## Prerequisites

- Node.js 18+
- npm 9+ (or yarn, if you prefer)
- MongoDB connection string for backend

## Quick Start

1. Install frontend dependencies:

```bash
cd dsa-stockathon-frontend
npm install
```

2. Install backend dependencies:

```bash
cd ../server
npm install
```

3. Configure environment files:

- Frontend: copy `dsa-stockathon-frontend/.env.example` to `dsa-stockathon-frontend/.env`
- Backend: create `server/.env.development.local` using `server/.env.example` as reference

4. Start backend:

```bash
cd server
npm run dev
```

5. Start frontend (in a second terminal):

```bash
cd dsa-stockathon-frontend
npm run dev
```

Frontend runs at `http://localhost:5173` by default.

## Environment Notes

- Ensure frontend API base URL points to backend (example: `http://localhost:3090/api/v1`).
- Ensure API keys/secrets match between frontend and backend where required.

## Existing Detailed Docs

- Frontend details: `dsa-stockathon-frontend/README.md`
- Backend details: `server/README.md`
