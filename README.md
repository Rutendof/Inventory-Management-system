<div align="center">

# Inventory Management System

**A full-stack inventory app for tracking products, stock and profit, with CSV bulk import.**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_models-4169E1?logo=postgresql&logoColor=white)

<img src="docs/screenshots/products.png" alt="Products page with search, CSV upload and a profit column for each product" width="900">

<br>

<img src="docs/screenshots/dashboard.png" alt="Dashboard with revenue, profit, stock alerts and top profit products" width="900">

</div>

## Features

| | |
|---|---|
| **Products** | Create, view, edit and delete products with name, SKU, category, price and cost. |
| **CSV bulk import** | Upload a CSV and add many products at once (`POST /upload-csv`, parsed with pandas). |
| **Profit tracking** | Profit per product, plus revenue, cost and total profit on the dashboard. |
| **Analytics** | A category breakdown and a ranking of top products. |

<table>
<tr>
<td width="50%"><img src="docs/screenshots/products.png" alt="Products table"><br><sub><b>Products.</b> Search, CSV import and profit per product.</sub></td>
<td width="50%"><img src="docs/screenshots/analytics.png" alt="Analytics page with revenue, cost, profit, a category pie chart and a bar chart"><br><sub><b>Analytics.</b> Revenue, cost and profit, categories and top products.</sub></td>
</tr>
</table>

## Tech stack

**Backend** FastAPI, pandas, SQLAlchemy models for PostgreSQL
**Frontend** React, React Router, Tailwind CSS, charts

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

Sample files to try the import: `inventory-frontend/inventory_products.csv` and `large_inventory_products.csv`.

## Current limitations (honest status)

- **Login is a demo.** The login screen stores a placeholder token and does not check credentials, and the API has no authentication. Real sign-in (hashed passwords and signed tokens) is the next piece of work.
- **Products in `main.py` are kept in memory** and are lost when the server restarts. The SQLAlchemy and PostgreSQL models and routes under `backend/app` are written but are not yet the path the running app uses.
- **Stock counts are not tracked yet.** Imported products have no stock column, so the dashboard's stock alerts show every item as low.
- CORS allows all origins, which is fine for local development only.

## Next steps

Real authentication with roles, wire the app to PostgreSQL, add a stock-quantity field, add tests, and keep configuration in environment variables (see `backend/.env.example`).
