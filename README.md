# FinTrack --- React + TypeScript Expense Tracker Roadmap

**Stack:** React 19, TypeScript, Vite, React Router DOM v6, Tailwind
CSS, Recharts\
**Estimated effort:** 38--45 hours\
**Approach:** Build incrementally with mock data/API first. Add a real
backend only after the frontend is working.

------------------------------------------------------------------------

## 1. Project goal

Build a personal finance application that lets a user:

-   View their current balance, income, expenses, and savings.
-   Record, edit, and delete income and expense transactions.
-   Organize transactions into categories.
-   Set monthly budgets and monitor spending.
-   Search and filter transaction history.
-   View charts and financial analytics.
-   Save data locally during the frontend phase.
-   Handle asynchronous form submissions, pending states, and optimistic
    UI updates.

This project is intended to practise React hooks, TypeScript, reusable
custom hooks, and client-side routing in a realistic application.

## 2. Technology and setup

Create the project:

``` bash
npm create vite@latest fintrack -- --template react-ts
cd fintrack
npm install
```

Install React Router DOM v6 and the UI/chart libraries:

``` bash
npm install react-router-dom@6 lucide-react recharts
```

Use Tailwind CSS with the installation instructions for the Tailwind
version you choose.

Check the installed router version:

``` bash
npm list react-router-dom
```

**Routing compatibility:** All routing examples in this roadmap use
React Router DOM v6 and import from `react-router-dom`. Do not use the
v7-only package/import examples.

## 3. Suggested folder structure

Create files as they become necessary; you do not need to create every
empty file at the start.

``` text
fintrack/
├── public/
├── src/
│   ├── app/
│   │   ├── App.tsx
│   │   └── AppProvider.tsx
│   │
│   ├── routes/
│   │   ├── AppRoutes.tsx
│   │   ├── ProtectedRoute.tsx
│   │   └── NotFound.tsx
│   │
│   ├── layouts/
│   │   ├── MainLayout.tsx
│   │   └── AuthLayout.tsx
│   │
│   ├── pages/
│   │   ├── DashboardPage.tsx
│   │   ├── TransactionsPage.tsx
│   │   ├── TransactionDetailsPage.tsx
│   │   ├── AddTransactionPage.tsx
│   │   ├── BudgetsPage.tsx
│   │   ├── AnalyticsPage.tsx
│   │   ├── SettingsPage.tsx
│   │   ├── LoginPage.tsx
│   │   └── RegisterPage.tsx
│   │
│   ├── components/
│   │   ├── navigation/
│   │   │   ├── Sidebar.tsx
│   │   │   ├── Header.tsx
│   │   │   └── NavItem.tsx
│   │   ├── dashboard/
│   │   │   ├── BalanceCard.tsx
│   │   │   ├── IncomeExpenseCard.tsx
│   │   │   ├── SpendingChart.tsx
│   │   │   └── RecentTransactions.tsx
│   │   ├── transactions/
│   │   │   ├── TransactionList.tsx
│   │   │   ├── TransactionItem.tsx
│   │   │   ├── TransactionForm.tsx
│   │   │   └── TransactionFilters.tsx
│   │   ├── budgets/
│   │   │   ├── BudgetList.tsx
│   │   │   └── BudgetForm.tsx
│   │   └── common/
│   │       ├── Modal.tsx
│   │       ├── SearchInput.tsx
│   │       └── SubmitButton.tsx
│   │
│   ├── context/
│   │   ├── FinanceContext.tsx
│   │   └── AuthContext.tsx
│   │
│   ├── reducers/
│   │   └── financeReducer.ts
│   │
│   ├── hooks/
│   │   ├── useLocalStorage.ts
│   │   ├── useDebounce.ts
│   │   ├── useClickOutside.ts
│   │   ├── useCurrency.ts
│   │   └── useFinance.ts
│   │
│   ├── types/
│   │   ├── transaction.types.ts
│   │   ├── budget.types.ts
│   │   ├── category.types.ts
│   │   ├── finance.types.ts
│   │   └── auth.types.ts
│   │
│   ├── utils/
│   │   ├── financeCalculations.ts
│   │   ├── formatters.ts
│   │   └── mockApi.ts
│   │
│   ├── data/
│   │   └── sampleData.ts
│   │
│   ├── styles/
│   │   └── index.css
│   │
│   ├── main.tsx
│   └── vite-env.d.ts
│
├── index.html
├── package.json
└── tsconfig.json
```

## 4. Core TypeScript types

Start with these types and adjust them when the requirements become
clearer.

### `src/types/transaction.types.ts`

``` ts
export type TransactionType = "income" | "expense";

export interface Transaction {
  id: string;
  title: string;
  amount: number;
  type: TransactionType;
  categoryId: string;
  description: string;
  date: string; // ISO date string; convert to Date when needed
}

export interface TransactionFormValues {
  title: string;
  amount: number;
  type: TransactionType;
  categoryId: string;
  description: string;
  date: string;
}
```

### `src/types/category.types.ts`

``` ts
export interface Category {
  id: string;
  name: string;
  color: string;
  icon: string;
}
```

### `src/types/budget.types.ts`

``` ts
export interface Budget {
  id: string;
  categoryId: string;
  amount: number;
  month: number; // 0–11
  year: number;
}
```

### `src/types/finance.types.ts`

``` ts
import type { Transaction } from "./transaction.types";
import type { Budget } from "./budget.types";
import type { Category } from "./category.types";

export interface FinanceState {
  transactions: Transaction[];
  budgets: Budget[];
  categories: Category[];
}

export type FinanceAction =
  | { type: "ADD_TRANSACTION"; payload: Transaction }
  | { type: "UPDATE_TRANSACTION"; payload: Transaction }
  | { type: "DELETE_TRANSACTION"; payload: string }
  | { type: "SET_TRANSACTIONS"; payload: Transaction[] }
  | { type: "ADD_BUDGET"; payload: Budget }
  | { type: "UPDATE_BUDGET"; payload: Budget }
  | { type: "DELETE_BUDGET"; payload: string };
```

### `src/types/auth.types.ts`

``` ts
export interface User {
  id: string;
  name: string;
  email: string;
}

export interface AuthContextValue {
  user: User | null;
  isAuthenticated: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}
```

For the first frontend version, authentication can be simulated. Do not
treat a frontend-only boolean as real security; the backend must
authenticate and authorize protected API requests.

------------------------------------------------------------------------

# 5. Milestones

## Milestone 1 --- Build the dashboard UI

**Estimated time:** 3--4 hours\
**Hooks:** `useState` only where local interactive state is needed.

**Files:** - `pages/DashboardPage.tsx` -
`components/navigation/Sidebar.tsx` -
`components/navigation/Header.tsx` -
`components/dashboard/BalanceCard.tsx` -
`components/dashboard/IncomeExpenseCard.tsx` -
`components/dashboard/RecentTransactions.tsx` - `data/sampleData.ts`

**Features:** 1. Create the main dashboard layout. 2. Display total
balance, income, expenses, and savings. 3. Display recent transactions.
4. Add a basic transaction list with sample data. 5. Make the layout
responsive. 6. Use reusable cards rather than duplicating markup.

**Learning focus:** Component composition, props, TypeScript interfaces,
rendering lists, and lifting state when necessary.

**Completion test:** You can explain where each piece of data lives and
how it reaches the component displaying it.

## Milestone 2 --- React Router DOM v6

**Estimated time:** 4--5 hours\
**Files:** - `main.tsx` - `routes/AppRoutes.tsx` -
`routes/NotFound.tsx` - `layouts/MainLayout.tsx` -
`layouts/AuthLayout.tsx` - All page components listed below.

**Routes to build:**

  URL                              Page
  -------------------------------- --------------------------
  `/`                              Redirect to `/dashboard`
  `/dashboard`                     Dashboard
  `/transactions`                  Transaction list
  `/transactions/new`              Add transaction
  `/transactions/:transactionId`   Transaction details
  `/budgets`                       Budgets
  `/analytics`                     Analytics
  `/settings`                      Settings
  `/login`                         Login
  `/register`                      Register
  `*`                              Not found

**Part A --- Basic routing** - `BrowserRouter` - `Routes` - `Route` -
`Navigate` - `Link` - `NavLink`

**Part B --- Nested routes and layouts** - `Outlet` - Index routes -
Shared dashboard layout - Separate authentication layout

The sidebar and header should remain mounted while navigating between
dashboard pages.

**Part C --- Dynamic routes and URL state** - `useParams` to read
`transactionId`. - `useSearchParams` to support filters such as
`?type=expense&category=food`. - Keep filters reflected in the URL so a
filtered page can be bookmarked or shared.

**Part D --- Programmatic navigation** - `useNavigate` to return to the
transaction list after saving. - Navigate to a transaction's details
after selecting it. - Use `NavLink` to style the active sidebar item.

**Part E --- Protected routes** - Create `AuthContext.tsx`. - Create
`ProtectedRoute.tsx` using `Navigate` and `Outlet`. - Redirect
unauthenticated users to `/login`. - Preserve the requested destination
and return there after simulated login.

**Part F --- Route errors and lazy loading** - Create a 404 page. -
Practise `React.lazy` and `Suspense`. - If using the v6.4+ Data Router
APIs, optionally explore `createBrowserRouter`, loaders, actions,
`errorElement`, and `useRouteError` as an extension. These are not
required for the declarative routing milestones.

**Completion test:** Every route works on direct navigation, refresh,
and sidebar navigation. Dynamic transaction URLs display the correct
transaction.

## Milestone 3 --- `useRef` and `useLayoutEffect`

**Estimated time:** 3 hours\
**Files:** - `components/transactions/TransactionForm.tsx` -
`components/common/Modal.tsx` - `hooks/useClickOutside.ts`

**Features:** 1. Focus the first form input when the transaction form
opens. 2. Keep a timer ID in a ref without causing renders. 3. Close a
modal when the user clicks outside it. 4. Measure a dropdown and
position it above or below its trigger. 5. Use `useLayoutEffect` only
where a layout measurement must happen before paint.

**Learning focus:** DOM references, mutable values, effect timing,
cleanup, and the difference between `useEffect` and `useLayoutEffect`.

**Completion test:** Explain why changing `ref.current` does not trigger
a render and why layout measurement may need `useLayoutEffect`.

## Milestone 4 --- `useReducer` and `useContext`

**Estimated time:** 4 hours\
**Files:** - `reducers/financeReducer.ts` -
`context/FinanceContext.tsx` - `app/AppProvider.tsx` -
`hooks/useFinance.ts` - `types/finance.types.ts`

**Features:** 1. Manage transactions and budgets with a reducer. 2.
Implement add, update, and delete actions. 3. Share finance state
through context. 4. Create a `useFinance` custom hook that reads the
context. 5. Keep reducer logic pure and immutable.

**Learning focus:** Discriminated unions, reducer actions, state
transitions, context providers, and avoiding prop drilling.

**Completion test:** A transaction component can dispatch an action
without receiving the dispatch function through several intermediate
components.

## Milestone 5 --- Custom hooks and TypeScript generics

**Estimated time:** 4--5 hours\
**Files:** - `hooks/useLocalStorage.ts` - `hooks/useDebounce.ts` -
`hooks/useClickOutside.ts` - `hooks/useCurrency.ts`

**Build:**

1.  `useLocalStorage<T>` --- persist and retrieve typed values.
2.  `useDebounce<T>` --- return a value after it has remained unchanged
    for a delay.
3.  `useClickOutside<T extends HTMLElement>` --- detect clicks outside a
    referenced element.
4.  `useCurrency` --- format values using the selected currency.

Example target signatures:

``` ts
function useLocalStorage<T>(
  key: string,
  initialValue: T
): [T, (value: T) => void];

function useDebounce<T>(
  value: T,
  delay: number
): T;
```

**Important:** JSON serialization does not preserve `Date` instances.
Keep dates as ISO strings in stored transaction data, or explicitly
revive them when parsing.

**Completion test:** Reuse the generic hooks with more than one type,
such as a string, a settings object, and a transaction array.

## Milestone 6 --- `useMemo` and `useCallback`

**Estimated time:** 3 hours\
**Files:** - `components/dashboard/BalanceCard.tsx` -
`components/dashboard/IncomeExpenseCard.tsx` -
`components/transactions/TransactionList.tsx` -
`utils/financeCalculations.ts`

**Features:** - Calculate total income. - Calculate total expenses. -
Calculate remaining balance. - Calculate spending by category. -
Calculate monthly totals. - Stabilize callbacks passed to memoized child
components where useful.

Example:

``` tsx
const totalExpenses = useMemo(() => {
  return transactions
    .filter((transaction) => transaction.type === "expense")
    .reduce((total, transaction) => total + transaction.amount, 0);
}, [transactions]);
```

Use `useCallback` for handlers passed to components wrapped in
`React.memo`, then observe whether it makes a meaningful difference.

**Learning focus:** Cached values versus cached function identities,
dependency arrays, referential equality, and avoiding premature
optimization.

## Milestone 7 --- `useTransition` and `useDeferredValue`

**Estimated time:** 3--4 hours\
**Files:** - `components/transactions/SearchInput.tsx` -
`components/transactions/TransactionFilters.tsx` -
`pages/AnalyticsPage.tsx` -
`components/transactions/TransactionList.tsx`

**Features:** 1. Generate around 5,000 sample transactions. 2. Search
transactions by title. 3. Filter by type, category, and date. 4. Use
`useDeferredValue` for the search value used by expensive filtering. 5.
Use `useTransition` for non-urgent view changes, such as switching
analytics views. 6. Display an appropriate pending indicator.

**Learning focus:** Urgent versus non-urgent updates, deferred values,
transition pending state, and keeping controlled inputs responsive.

**Completion test:** Explain why `useTransition` and `useDeferredValue`
are related but not interchangeable. Neither automatically makes
expensive calculations faster.

## Milestone 8 --- React 19 form hooks

**Estimated time:** 4--5 hours\
**Files:** - `components/transactions/TransactionForm.tsx` -
`components/budgets/BudgetForm.tsx` -
`components/common/SubmitButton.tsx` - `utils/mockApi.ts` -
`types/transaction.types.ts`

**Hooks:** - `useActionState` - `useFormStatus` - `useOptimistic`

**Features:** 1. Validate transaction title, amount, type, category, and
date. 2. Submit the form through an action. 3. Return field errors and
success/error messages. 4. Show a pending state during the simulated API
request. 5. Extract the submit button into a child component using
`useFormStatus`. 6. Optimistically show a transaction while the save
request is pending. 7. Handle failed requests and reconcile optimistic
UI with actual state.

**Learning focus:** Form Actions, `FormData`, asynchronous actions,
pending state, and optimistic updates.

**Completion test:** You can explain which hook manages the action
result, which reads the parent form's pending state, and which displays
a temporary optimistic state.

## Milestone 9 --- Analytics and final integration

**Estimated time:** 3--4 hours\
**Files:** - `pages/AnalyticsPage.tsx` -
`components/dashboard/SpendingChart.tsx` -
`utils/financeCalculations.ts` - `app/App.tsx`

**Features:** - Income versus expenses chart. - Monthly spending
chart. - Spending by category. - Budget utilization. - Monthly savings
calculation. - Empty states when no data exists. - Responsive charts and
dashboard. - Consistent loading, success, and error states.

Use Recharts for charts. Keep calculations in utility functions or
memoized selectors rather than burying all calculations inside chart
components.

------------------------------------------------------------------------

# 6. Suggested study schedule

  Milestone                                       Estimated hours
  -------------------------------------------- ------------------
  1\. Dashboard UI                                           3--4
  2\. React Router DOM v6                                    4--5
  3\. `useRef` and `useLayoutEffect`                            3
  4\. `useReducer` and `useContext`                             4
  5\. Custom hooks and generics                              4--5
  6\. `useMemo` and `useCallback`                               3
  7\. `useTransition` and `useDeferredValue`                 3--4
  8\. React 19 form hooks                                    4--5
  9\. Analytics and integration                              3--4
  **Total**                                      **31--37 hours**

Allow extra time for debugging, styling, and reviewing concepts. A
realistic overall target is approximately 38--45 hours.

# 7. Final completion checklist

-   [ ] Dashboard displays balance, income, expenses, and savings.
-   [ ] Create, edit, and delete transactions.
-   [ ] Organize transactions into categories.
-   [ ] Create and manage monthly budgets.
-   [ ] Search and filter transaction history.
-   [ ] Transaction details use dynamic routes.
-   [ ] Filters are reflected in URL search parameters.
-   [ ] Shared layouts use nested routes and `Outlet`.
-   [ ] Protected routes redirect correctly.
-   [ ] Data persists across refreshes.
-   [ ] Currency formatting works.
-   [ ] Analytics charts display correct calculations.
-   [ ] Forms validate and show pending states.
-   [ ] Optimistic updates handle failures.
-   [ ] Application works on mobile and desktop.

# 8. Rules for working through the project

1.  Try to implement each feature yourself before looking up a solution.
2.  Write the TypeScript types before implementing complex logic.
3.  Understand the problem before deciding which hook to use.
4.  Do not use a hook merely because it appears in the roadmap.
5.  Test loading, empty, invalid, and failure states---not only the
    happy path.
6.  At the end of each milestone, explain what you built and why you
    chose that approach.
7.  Keep the first version frontend-only with sample data and mock API
    calls.

## 9. Optional backend extension

After the frontend is complete, connect it to a NestJS + Prisma backend.

Possible backend modules: - Authentication - Transactions - Categories -
Budgets - Financial summaries

Use backend authorization for protected data and operations. A frontend
route guard improves navigation but does not secure API endpoints.

------------------------------------------------------------------------

**Recommended starting point:** Complete Milestone 1, then move to React
Router DOM v6. Do not start with the reducer or context. First build the
pages and understand how the application is structured.
