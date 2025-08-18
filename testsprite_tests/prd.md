### Product Requirements Document (PRD) — PriceScout

- **Product**: PriceScout (price comparison and deals discovery)
- **Goal**: Help users find the best price across stores, save items, and check out deals quickly.
- **Users**: Shoppers (primary); Admin/merchant partners (secondary)
- **Tech Stack**: Frontend HTML + Tailwind; Backend Node/Express; MongoDB; JWT auth

### Objectives
- **Core**: Account creation/login, browse landing content, see Top Picks/Best Deals, basic newsletter capture.
- **Near-term**: Product catalog, search/filter, price comparison view, wishlist, alerts.
- **Long-term**: Store integrations, feeds/scraping, price history charts, checkout redirects, reviews, admin CMS.

### KPIs
- Activation (register→login) > 60%
- CTR on primary CTAs > 8%
- 7‑day returning users > 25%
- Auth error rate < 1%; p95 TTFB: auth < 300ms, static < 800ms

### User Stories (key)
- Register: create account with name/email/password; reject duplicates; enforce validation.
- Login: receive JWT; UI shows “Welcome, {name}”; logout clears state.
- View pages: Home, About, Contact, Privacy Policy, More.
- Newsletter: submit email; show toast feedback.
- Top Picks/Deals: view curated products and click CTAs.

### Functional Requirements
- Frontend: responsive pages, modals (login/register), toast, smooth scroll, AOS animations, sticky header, progress bar, localStorage token/user.
- Backend: routes `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me` (Bearer); static HTML routes and dynamic `/:page` for any existing `.html`.
- Data: `User` with `name`, `email` (unique), `password` (bcrypt), `isActive`, `lastLogin`, timestamps.

### API
- POST /api/auth/register → 201 with user (no password); 400 on validation/duplicate.
- POST /api/auth/login → 200 with token + user; 401 on invalid/deactivated.
- GET /api/auth/me → 200 with user; 401/404/401-expired.

### Non-Functional
- Security: bcrypt(12), JWT 7d, input validation/sanitization.
- Performance: gzip/caching, CDN assets, minimal blocking JS.
- Reliability: graceful 500/404; fail-fast on DB connect.
- Privacy: env-managed secrets; avoid logging PII; policy page present.

### Phasing
- Phase 2: Catalog + search/filter + price sources.
- Phase 3: Comparison + wishlist + alerts + price history + admin.


