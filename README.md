# Subscription Tracker Backend

Backend API for a **Subscription Tracker** app built with **Node.js + Express**.  
Provides endpoints for **authentication**, **user management**, and **subscription management**.

## Features

- REST API with Express
- Cookie parsing support
- Centralized error handling middleware
- MongoDB database connection
- API route structure:
  - `/api/v1/auth`
  - `/api/v1/users`
  - `/api/v1/subscriptions`

## Tech Stack

- **Node.js**
- **Express**
- **MongoDB**
- **cookie-parser**
- ESLint (project includes an ESLint config)

## Project Structure (high-level)

- `app.js` – Express app setup, middleware, routes, server start
- `ROUTES/` – Route definitions (`auth`, `users`, `subscriptions`)
- `controllers/` – Request handlers (business logic)
- `models/` – Database models
- `database/` – MongoDB connection logic
- `middlewares/` – Custom middleware (errors, request protections, etc.)
- `config/` – Environment configuration (ex: `PORT`)

## Getting Started

### 1) Install dependencies

```bash
npm install
```

### 2) Configure environment variables

This repo includes:
- `.env.development.local`
- `.env.production.local`

Create/update your env file as needed for your environment (Mongo URI, PORT, etc).

> Note: **Do not commit real secrets** (database credentials, API keys). Use `.env` locally and secret managers in production.

### 3) Run the server

Typical options (depends on your `package.json` scripts):

```bash
npm run dev
```

or

```bash
npm start
```

When running, the API should respond at:

- `GET /` → `Welcome the the Subscription Tracker API`

## API Routes

Base path (from `app.js`):

- `POST/GET ... /api/v1/auth` – Auth routes
- `POST/GET ... /api/v1/users` – User routes
- `POST/GET ... /api/v1/subscriptions` – Subscription routes

> For exact request/response formats, check the route files inside `ROUTES/`.

## Error Handling

The app uses a custom error middleware registered after the routes:

- `middlewares/error.middleware.js`

So route handlers can forward errors to a centralized handler.

## Notes / Recommendations

- Consider removing `node_modules/` from the repository (best practice is to keep it out of git and rely on `package-lock.json` + `npm install`).
- Add API documentation (OpenAPI/Swagger) for easier frontend integration.

## Author

APrem-7
