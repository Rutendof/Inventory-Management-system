# Inventory Management System

A full-stack inventory app: a FastAPI backend and a React dashboard for tracking products, stock and profit.

## What it does
- Create, view, edit and delete products (name, SKU, category, price, cost).
- Bulk-import products from a CSV file (`POST /upload-csv`, parsed with pandas).
- Dashboard showing totals for revenue, cost and **profit**, and the most profitable products.
- Analytics page for stock and profit performance.

## Stack
FastAPI, pandas, SQLAlchemy and PostgreSQL models (backend); React, Tailwind CSS (frontend).

## Run it
```bash
# backend
cd backend
pip install -r requirements.txt
cp .env.example .env   # set DATABASE_URL (used by the app/ database layer)
uvicorn main:app --reload

# frontend
cd inventory-frontend
npm install
npm start
```

## Current limitations (honest status)
- **Login is a demo.** The login screen stores a placeholder token and does not check credentials; the API has no authentication. Real sign-in (hashed passwords and signed tokens) is the next piece of work.
- **Products in `main.py` are kept in memory** and are lost when the server restarts. The database models and routes under `backend/app` (SQLAlchemy and PostgreSQL) are written but are not yet the path the running app uses.
- CORS allows all origins, which is acceptable for local development only.

## Next steps
Real authentication with roles, wire the app to PostgreSQL, add tests, and keep configuration in environment variables (see `backend/.env.example`).
