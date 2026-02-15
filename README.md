# Intervention Manager

A web application for companies to manage technical interventions. Admins create interventions and assign them to technicians; technicians view their assignments and update status through the lifecycle **To Do → In Progress → Done**.

## Features

- **Admin**: Create interventions, assign to technicians, view all interventions and filter by status.
- **Technician**: View assigned interventions only, update status (To Do → In Progress → Done).
- **Lifecycle**: Each intervention has status `todo` → `in_progress` → `done`.

## Setup

1. Install dependencies (root and client):

```bash
npm install
cd client && npm install
```

2. Start the backend (from project root):

```bash
npm run server
```

3. In another terminal, start the frontend:

```bash
npm run client
```

- Backend: http://localhost:3001  
- Frontend: http://localhost:5173 (proxies `/api` to the backend)

Or run both with:

```bash
npm run dev
```

## Demo login

The app seeds one admin and two technicians. On the login page, select a user to sign in:

- **Admin** – create interventions and assign them.
- **Marie Dupont** / **Jean Martin** – view assigned interventions and change status.

## Tech stack

- **Backend**: Node.js, Express, SQLite (better-sqlite3)
- **Frontend**: React 18, React Router, Vite
- **Data**: Hardcoded in-memory lists in `server/data.js` (no database, for testing). Restart clears new/updated data.
