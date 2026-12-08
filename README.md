# Expense Tracker

A client-side app for recording and analysing personal expenses. No backend or account needed; data stays in your browser.

## Features
- Add expenses with amount, category, date and an optional note, with validation
- Table sorted by newest date, with delete confirmation
- Add, rename, recolour and delete categories, reassigning expenses when needed
- Data saved to localStorage with debounced writes
- Current month's total with % change from last month
- Category donut chart and 6-month trend chart
- CSV export of all expenses

## Tech Stack
- React 18
- Vite
- Recharts
- Plain CSS

## Getting Started
Requires Node.js 18 or newer.

```bash
git clone https://github.com/DeekshaM24/Expense-Tracker.git
cd Expense-Tracker
npm install
npm run dev
```

Then open the local address shown in the terminal. To create a production build, run `npm run build`.

## Project Structure
```
Expense-Tracker/
├── index.html
├── package.json
├── vite.config.js
├── README.md
├── .gitignore
└── src/
    ├── main.jsx                 # Entry point
    ├── App.jsx                  # App layout
    ├── App.css                  # Styles
    ├── constants.js             # Default categories and limits
    ├── analytics.js             # Monthly calculations
    ├── exportCsv.js             # CSV download
    ├── useLocalStorage.js       # Debounced persistence hook
    ├── useExpenseData.js        # Expense and category actions
    └── components/
        ├── Navbar.jsx           # Top navigation bar
        ├── EmptyState.jsx       # Message when there are no expenses
        ├── ExpenseForm.jsx      # Add expense modal
        ├── ExpenseTable.jsx     # Expense list and delete
        ├── CategoryManager.jsx  # Add, edit and delete categories
        ├── CategoryTag.jsx      # Coloured category label
        └── Analytics.jsx        # Summary, charts and export button
```

## Data Storage
Data is saved in localStorage under two keys:

| Key | Shape |
|---|---|
| `expenses` | `{ id, amount, category, date, note }` |
| `categories` | `{ id, name, color }` |

Each expense's `category` holds a category `id`.

## Known Limitations
- Saved expenses can't be edited
- No sync between devices or open tabs
- No currency symbol

---

### 👩‍💻 Project By

**Deeksha M**

**Frontend Developer | UI/UX Designer | Product Designer | Aspiring Software Engineer**

- **GitHub:** Visit My GitHub Profile --> https://github.com/DeekshaM24
- **LinkedIn:** Connect with Me --> www.linkedin.com/in/deeksha-m-a43351343

This project was designed and developed as part of my frontend development and UI/UX design practice.

- **GitHub:** Visit My GitHub Profile --> https://github.com/DeekshaM24
- **LinkedIn:** Connect with Me --> www.linkedin.com/in/deeksha-m-a43351343

---
