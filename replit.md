# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### Personal Finance Tracker (`artifacts/finance-tracker`)
- **Preview path**: `/`
- **Type**: React + Vite (frontend-only, no backend)
- **Storage**: localStorage only — no database required
- **Features**:
  - Daily deposit with editable default amount (R$ 138,00)
  - Total balance display (green/red based on value)
  - Monthly budget per category (Food, Electricity, Internet, Fuel, Other)
  - Expense tracking with category selection and optional description
  - Visual budget bars with warning states (near limit / exceeded)
  - Full transaction history with clear-all option
  - Monthly summary (deposited, spent, savings)
  - Reset month button to start fresh
  - Mobile-first layout with bottom navigation
- **Key files**:
  - `src/hooks/useFinanceStore.ts` — all state management + localStorage persistence
  - `src/pages/HomePage.tsx` — main layout with bottom tabs
  - `src/components/BalanceCard.tsx` — top balance display
  - `src/components/DepositSection.tsx` — daily deposit widget
  - `src/components/ExpenseSection.tsx` — add expense form
  - `src/components/BudgetSection.tsx` — category budget cards with progress bars
  - `src/components/TransactionHistory.tsx` — scrollable transaction list
  - `src/components/MonthlySummary.tsx` — totals summary card
