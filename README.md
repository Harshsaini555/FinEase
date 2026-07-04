# FinEase — Personal Finance Dashboard

FinEase is a cross-platform mobile application that helps individuals take control of their personal finances. Managing money is often scattered across spreadsheets, bank apps, and mental notes — FinEase brings it all into one place: log what you spend, set budgets per category, define savings goals, and review or edit everything from a single screen.

---

## Why It Was Built

Most budgeting apps are either too complex or locked behind subscriptions. FinEase was built as a lightweight, self-hosted alternative where you own your data. It runs on your own MongoDB instance and local network, making it a practical tool for personal use or as a learning project for full-stack mobile development.

---

## How It Works

The app follows a classic **client–server architecture**:

```
[ React Native App (Expo) ]
          |
          | HTTP (REST API via axios/fetch)
          ↓
[ Express.js Server (Node.js) ]
          |
          | Mongoose ODM
          ↓
[ MongoDB Database ]
```

1. The mobile app makes HTTP requests to the Express backend running on your local machine.
2. The backend processes requests through controllers and reads/writes data via Mongoose models to MongoDB.
3. The app re-renders with the updated data returned from the API.

### Navigation Flow

```
App Launch
    └── Stack Navigator
            ├── LoginScreen       ← entry point
            ├── SignUpScreen
            └── Main (Tab Navigator)
                    ├── Home          (index.tsx)
                    ├── Transactions  (transactions.tsx)
                    ├── Budgets       (budgets.tsx)
                    ├── Goals         (goals.tsx)
                    └── Explore       (explore.tsx)
```

The app opens on the **Login** screen. After logging in, users land on the **Home** screen and can navigate via the bottom tab bar.

---

## Architecture

### Frontend — `app/` & `components/`

Built with **React Native + Expo Router**. Navigation is handled by a combination of `expo-router` (file-based routing at the root) and `@react-navigation` (Stack + Bottom Tab navigators inside the tabs layout).

| File | Role |
|------|------|
| `app/_layout.tsx` | Root layout — loads fonts, manages splash screen |
| `app/(tabs)/_layout.tsx` | Defines the Stack (Login/SignUp/Main) and Tab navigators |
| `app/(tabs)/index.tsx` | Welcome screen with "Get Started" and logout button |
| `app/(tabs)/transactions.tsx` | Add transactions, view top 5 by amount, recent 5 in modal |
| `app/(tabs)/budgets.tsx` | Add budgets by category, view top 5 by amount with fade animation |
| `app/(tabs)/goals.tsx` | Add financial goals, view top 5 by target amount |
| `app/(tabs)/explore.tsx` | Full CRUD — view, edit, and delete all budgets, goals, transactions |
| `app/(tabs)/auth/LoginScreen.tsx` | Email + password login form, navigates to Main |
| `app/(tabs)/auth/SignUpScreen.tsx` | Registration form with confirm password, navigates to Login |
| `components/ui/BudgetCard.tsx` | Reusable card with edit/delete actions for a budget |
| `components/ui/GoalCard.tsx` | Reusable card with edit/delete actions for a goal |
| `components/ui/TransactionCard.tsx` | Reusable card with edit/delete actions for a transaction |

### Backend — `backend/`

Built with **Express.js + TypeScript**, following an MVC pattern.

```
backend/
├── index.ts              # App entry — Express setup, MongoDB connect, route mounting
├── config/db.ts          # Mongoose connection helper
├── models/
│   ├── Transaction.ts    # { description: String, amount: Number, date: Date }
│   ├── Budget.ts         # { category: String, amount: Number }
│   └── Goal.ts           # { title: String, amount: Number }
├── controllers/
│   ├── transactionController.ts
│   ├── budgetController.ts
│   └── goalController.ts
└── routes/
    ├── transactionRoutes.ts
    ├── budgetRoutes.ts
    └── goalRoutes.ts
```

### Data Models

**Transaction**
```
description  String   required
amount       Number   required  (positive = income, negative = expense)
date         Date     default: now
```

**Budget**
```
category     String   required
amount       Number   required
```

**Goal**
```
title        String   required
amount       Number   required
```

---

## API Reference

### Transactions — `/api/transactions`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/transactions` | Get all transactions |
| POST | `/api/transactions` | Create a transaction |
| GET | `/api/transactions/income` | Get transactions where amount > 0 |
| GET | `/api/transactions/expenses` | Get transactions where amount < 0 |
| PUT | `/api/transactions/:id` | Update a transaction |
| DELETE | `/api/transactions/:id` | Delete a transaction |

### Budgets — `/api/budgets`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/budgets` | Get all budgets |
| POST | `/api/budgets` | Create a budget |
| PUT | `/api/budgets/:id` | Update a budget |
| DELETE | `/api/budgets/:id` | Delete a budget |

### Goals — `/api/goals`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/goals` | Get all goals |
| POST | `/api/goals` | Create a goal |
| PUT | `/api/goals/:id` | Update a goal |
| DELETE | `/api/goals/:id` | Delete a goal |

---

## Tech Stack

| | Technology | Version |
|-|-----------|---------|
| Mobile Framework | React Native | 0.74.3 |
| Dev Platform | Expo | ~51.0 |
| Routing | Expo Router + React Navigation | ~3.5 / ^6 |
| Language (Frontend) | TypeScript | ~5.3 |
| Charts | react-native-chart-kit | ^6.12 |
| HTTP Client | fetch / axios | ^1.7 |
| Backend Runtime | Node.js + Express | ^4.19 |
| Language (Backend) | TypeScript | ^5.5 |
| Database | MongoDB + Mongoose | ^8.5 |
| Dev Server | Nodemon + ts-node | ^3.1 / ^10.9 |

---

## Prerequisites

- **Node.js** >= 18
- **MongoDB** — local instance or [MongoDB Atlas](https://www.mongodb.com/atlas)
- **Expo Go** app on your phone, or an Android/iOS emulator
- Expo CLI: `npm install -g expo-cli`

---

## Running the Project

### 1. Clone the repository

```bash
git clone <repo-url>
cd finease
```

### 2. Start the Backend

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:

```env
MONGO_URI=mongodb://localhost:27017/finease
PORT=5000
```

```bash
npm run dev
```

The server starts at `http://localhost:5000`. You should see:
```
MongoDB connected
Server running on port 5000
```

### 3. Update the API IP Address

The frontend has the backend IP hardcoded. Find your machine's local IP address (e.g. `192.168.x.x`) and update it in these files:

- `app/(tabs)/transactions.tsx`
- `app/(tabs)/budgets.tsx`
- `app/(tabs)/goals.tsx`
- `app/(tabs)/explore.tsx`

Replace `http://192.168.0.106:5000` with `http://<YOUR_LOCAL_IP>:5000`.

> This is only needed when running on a physical device. For emulators, use `http://10.0.2.2:5000` (Android) or `http://localhost:5000` (iOS simulator).

### 4. Start the Frontend

```bash
# from the root finease/ directory
npm install
npm start
```

Scan the QR code with **Expo Go** on your phone, or press `a` for Android emulator / `i` for iOS simulator.

---

## Available Scripts

### Frontend (root)

| Script | Description |
|--------|-------------|
| `npm start` | Start Expo dev server |
| `npm run android` | Run on Android |
| `npm run ios` | Run on iOS |
| `npm run web` | Run in browser |
| `npm test` | Run Jest tests |
| `npm run lint` | Lint with Expo's ESLint config |

### Backend (`backend/`)

| Script | Description |
|--------|-------------|
| `npm run dev` | Start server with nodemon (auto-restart on changes) |

---

## Project Structure

```
finease/
├── app/
│   ├── _layout.tsx                  # Root layout (fonts, splash)
│   └── (tabs)/
│       ├── _layout.tsx              # Stack + Tab navigator setup
│       ├── index.tsx                # Home / welcome screen
│       ├── transactions.tsx         # Transaction management
│       ├── budgets.tsx              # Budget management
│       ├── goals.tsx                # Goals management
│       ├── explore.tsx              # Full CRUD dashboard
│       └── auth/
│           ├── LoginScreen.tsx
│           └── SignUpScreen.tsx
├── components/
│   └── ui/
│       ├── BudgetCard.tsx
│       ├── GoalCard.tsx
│       └── TransactionCard.tsx
├── backend/
│   ├── index.ts
│   ├── config/db.ts
│   ├── models/
│   ├── controllers/
│   └── routes/
├── constants/Colors.ts
├── assets/
├── app.json
└── package.json
```

---
