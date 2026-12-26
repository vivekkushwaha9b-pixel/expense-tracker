# Expense Tracker Backend

A Node.js, Express, and MongoDB backend API for managing personal expenses with full CRUD, search/filtering, and aggregation summaries.

## Setup
1. Run `npm install`
2. Copy `.env.example` to `.env` and configure `MONGO_URI`
3. Run `npm start` (or `npm run dev`)

## Endpoints
- `POST /api/expenses` — Add a new expense
- `GET /api/expenses` — List/filter/search expenses (`category`, `search`, `startDate`, `endDate`)
- `GET /api/expenses/summary` — Category-wise spending aggregation summary
- `PUT /api/expenses/:id` — Update an expense
- `DELETE /api/expenses/:id` — Delete an expense
