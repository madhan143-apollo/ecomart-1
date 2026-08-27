# Waste2Worth backend

Express REST API for the existing Waste2Worth frontend. It uses MongoDB when `MONGODB_URI` is configured and falls back to an in-memory store for local development. The frontend currently stores data in localStorage and does not call this API, so no frontend files were changed.

## Run

```powershell
cd backend
npm install
Copy-Item .env.example .env
npm run dev
```

Set `MONGODB_URI` in `.env` to your MongoDB Atlas connection string. `SEED_DEMO=true` creates the demo accounts and starter marketplace data on an empty database.

## Deploy to Render

Create a Render Web Service from this repository with:

- Root directory: `backend`
- Build command: `npm install`
- Start command: `npm start`
- Health check path: `/api/health`

Add these environment variables in Render:

- `MONGODB_URI`: your MongoDB Atlas connection string; make sure Atlas allows Render's connections
- `JWT_SECRET`: a long, random production secret
- `FRONTEND_URL`: the deployed Netlify URL, without a path
- `SEED_DEMO`: `true` for the first deployment, then `false` after the demo data is seeded

Render provides `PORT` automatically. The API root is `/api`, and the health endpoint is `/api/health`.

API root: `http://localhost:5000/api`

Health check: `GET /api` returns `{ "success": true, "message": "WASTE2WORTH backend is running" }`.

Demo accounts: `admin@ecomart.in / Admin@123`, `seller@ecomart.in / Seller@123`, `buyer@ecomart.in / Buyer@123`, `TRM001 / Manager@123`, `DRV001 / Driver@123`.

Authentication uses `Authorization: Bearer <token>`. Role names are `ADMIN`, `SELLER`, `BUYER`, `TRANSPORT_MANAGER`, and `TRANSPORT_DRIVER`.

Localhost origins on ports 5173 and 4173 remain enabled for development. Set Netlify's `VITE_API_URL` to the complete Render URL ending in `/api`, for example `https://your-backend.onrender.com/api`, then trigger a new Netlify deploy because Vite embeds this value at build time.
