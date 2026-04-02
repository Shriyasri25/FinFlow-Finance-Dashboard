# FinFlow-Finance-Dashboard

A clean, interactive finance dashboard built to track income, expenses, and spending patterns. Submitted as part of the Frontend Developer Intern assignment.

## Live Demo

> [Add your GitHub Pages / Netlify / Vercel URL here]

## Setup Instructions

No installation required. This is a zero-dependency single-file application.

1. Download or clone the repository
2. Open `index.html` in any modern browser
3. That's it — the dashboard loads with mock data automatically
```bash
git clone https://github.com/Shriyasri25/finflow-Finance-Dashboard
cd finflow-dashboard
open index.html   # or double-click the file
```

## Tech Stack

- **Vanilla JavaScript** (ES6+) — no framework, no build step
- **Chart.js 4.4** — via CDN for all visualizations
- **Google Fonts** — Syne (display), DM Sans (body), DM Mono (numbers)
- **localStorage** — for client-side data persistence

## Features Implemented

### Dashboard Overview
- Summary cards: Total Balance, Monthly Income, Monthly Expenses, Savings Rate
- Color-coded accent bars per card type (green/red/blue/amber)
- Live calculation from transaction data

### Visualizations
- **Line chart** — 6-month net balance trend
- **Doughnut chart** — current month spending by category with custom legend
- **Bar chart** — monthly income vs expenses comparison (last 6 months)

### Transactions
- Full transaction table with date, description, category, type, and amount
- **Search** — live filtering by description or category
- **Filter** — by type (income/expense) and by category
- **Sort** — click any column header; toggles ascending/descending
- **Pagination** — 10 per page with smart page number display
- **Add/Edit/Delete** — available to Admin role only
- **Export** — CSV and JSON export of currently filtered transactions

### Role-Based UI
- **Admin** — full access: add, edit, delete transactions; all controls visible
- **Viewer** — read-only: write controls hidden, informational notice shown
- Switch roles via the dropdown in the top bar; persists across sessions

### Insights Section
- Top spending category with proportion bar
- Month-over-month expense and income change (% with direction)
- Net savings / deficit for current month with savings rate
- 6-month savings rate bar chart (color-coded: green >30%, amber >0%, red negative)
- Top 6 spending categories with proportional bars

### Additional Features
- **localStorage persistence** — data and role survive page refreshes
- **Toast notifications** — success, error, and info feedback for all actions
- **Collapsible sidebar** — for compact/mobile viewing
- **Empty state handling** — friendly message when filters return no results
- **Confirmation dialog** — before deleting a transaction

## State Management Approach

Application state is managed through a single central `state` object:
```javascript
let state = {
  transactions: [],   // source of truth for all data
  role: 'admin',      // current role
  currentPage: '...',
  search: '',
  typeFilter: '',
  catFilter: '',
  sortField: 'date',
  sortDir: 'desc',
  txPage: 1,
  editId: null,
};
```

State mutations are explicit and always followed by targeted render calls — only the affected section re-renders, not the entire UI. This mirrors a unidirectional data flow pattern similar to how React state works, adapted for vanilla JS. Persistence is handled via `localStorage` on every write.

## Project Structure
```
finflow-dashboard/
└── index.html        # Complete application — HTML, CSS, and JS in one file
└── README.md
```

## Design Decisions

- **Single file** — maximizes portability; runs anywhere without a server or build tool
- **Dark theme** — reduces eye strain for data-heavy interfaces; common in finance dashboards
- **Indian locale** — currency formatted as ₹ with `en-IN` locale; mock data uses realistic Indian expense categories (Zomato, Swiggy, Metro, etc.)
- **DM Mono for numbers** — monospaced font prevents layout shift when numbers change length
- **Chart.js over D3** — appropriate complexity level; Chart.js is declarative and fast for standard chart types

## Trade-offs

| Decision | Reason | Trade-off |
|---|---|---|
| Vanilla JS over React | Zero setup, instant demo | Doesn't showcase React ecosystem knowledge |
| Single HTML file | Maximum portability | Not scalable for larger codebases |
| Chart.js over D3 | Faster to implement standard charts | Less customizable for complex visualizations |
| localStorage over backend | No server needed for demo | Data is browser-local only |
| Mock data generation | Realistic demo out of the box | Not connected to real financial data |

## Assumptions Made

- Currency is Indian Rupee (₹) based on the internship context
- "Viewer" role sees all data but cannot modify anything
- "Admin" role has full CRUD access
- Insights are calculated for the current calendar month vs the previous month
- Savings rate = (Income − Expenses) / Income × 100
