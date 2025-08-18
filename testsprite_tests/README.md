### TestSprite Assets

This directory contains a concise PRD and high-level frontend/backend test plans for the PriceScout project. Use these as inputs for your TestSprite workflows in Cursor (MCP) or for manual/automated testing.

Contents:
- `prd.md` — Product Requirements Document
- `frontend_test_plan.md` — UI and flow tests for the landing site and auth modals
- `backend_test_plan.md` — API tests for `/api/auth/*`

Server quickstart:
1) Populate `config.env` with `MONGODB_URI` and a strong `JWT_SECRET`.
2) Install deps: `npm install`
3) Run: `npm run dev` (or `npm start`)


