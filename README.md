# StockFlow — Frontend (UI phase)

React + Vite + Tailwind v4, mobile-first, styled exactly to the StockFlow PRD design system.

## Run locally
```
npm install
npm run dev
```
Open http://localhost:5173 — starts on the Login screen. Pick Admin or Worker and enter anything to get in (auth is mocked for now).

## What's built (UI only, mock data)
- `/login` — role toggle, username/password
- `/admin` — Dashboard (stats, stock levels, today's activity, quick actions)
- `/admin/stock` — Stock Entry (pack/loose steppers, add-product sheet, history sheet)
- `/admin/assign` — Assign Stock (worker select → qty steppers capped by stock → cash/notes)
- `/admin/reports` — Reports (Today/Week/Month, By Worker, By Product, CSV export button)
- `/admin/workers` — Workers & Catalog (list + add sheets)
- `/worker` — Home (assignment card, return steppers, cash settlement) — toggle `DEMO_STATE` in `WorkerHome.jsx` to preview the "no assignment" / "day complete" states
- `/worker/history` — expandable past returns

## Structure
```
src/
  components/ui.jsx      reusable primitives: Card, Chip, StatCard, Avatar, Stepper, Button, ProductIcon...
  layouts/                AdminLayout (topbar+5-tab nav), WorkerLayout (dark navy topbar+2-tab nav)
  pages/admin, pages/worker, pages/Login.jsx
  data/mockData.js        placeholder data shaped exactly like the PRD's data models — will be
                           swapped for Supabase queries in the next phase with minimal changes
```

## Next phase
Wire up Supabase (auth, tables per PRD section 3, RLS policies) and replace `mockData.js` calls
with real queries — the component/page structure won't need to change, just the data source.
