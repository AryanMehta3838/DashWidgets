# Dashboard Widget Library

A small, reusable React component library for internal admin dashboards. It provides primitives (buttons, inputs, cards, badges), composed widgets (stat cards, filter bar, data table, line and bar charts), and a theme system with dark/light mode—all without external UI or chart libraries.

## Purpose

- **Reusable widgets** for stats, tables, filters, and simple charts.
- **Theme tokens** (CSS variables) so components work in light and dark mode.
- **Typed APIs** (TypeScript) and minimal props for easy reuse.
- **Demo dashboard** to try all widgets in one place.

## Stack

- **React 18** – functional components, hooks
- **TypeScript** – strict mode, typed props and shared types
- **Vite** – dev server and production build
- **CSS only** – no UI or chart libraries; theme via `src/theme/tokens.css`

## Folder structure

```
src/
  components/
    primitives/     # Buttons, Card, Input, Select, Badge
    widgets/        # StatCard, FilterBar, DataTable, LineChart, BarChart
  mock/             # Mock data (stats, users, charts, filter options)
  pages/            # Demo dashboard page
  theme/            # tokens.css (light/dark CSS variables)
  types/            # Shared TS types (StatItem, TableColumn, UserRow, etc.)
  App.tsx           # Renders DemoDashboard
  main.tsx
  index.css         # Global styles + theme import
```

## Available widgets

### Primitives (`src/components/primitives`)

| Component | Description | Exported types |
|-----------|-------------|----------------|
| **Badge** | Status pill (neutral, success, warning, danger) | `BadgeProps`, `BadgeVariant` |
| **Button** | primary, secondary, ghost | `ButtonProps`, `ButtonVariant` |
| **Card** | Container with optional title | `CardProps` |
| **Input** | Text input with optional label | `InputProps` |
| **Select** | Native select with options + optional label | `SelectProps`, `SelectOption` |

### Widgets (`src/components/widgets`)

| Widget | Description | Exported types |
|--------|-------------|----------------|
| **StatCard** | Label, value, optional change % | `StatCardProps` |
| **FilterBar** | Search input + status select + optional reset | `FilterBarProps`, `FilterBarOption` |
| **DataTable** | Generic table with columns, optional `render` per column | `DataTableProps<T>` |
| **LineChart** | SVG line chart (data, xKey, yKey, title) | `LineChartProps<T>` |
| **BarChart** | SVG bar chart (data, xKey, yKey, title) | `BarChartProps<T>` |

Shared types (e.g. `TableColumn<T>`, `UserRow`, `StatItem`, `LineSeriesPoint`, `BarSeriesDatum`, `FilterOption`) live in `src/types` and are re-exported from `src/types/index.ts`.

## Run locally

1. **Install**
   ```bash
   npm install
   ```

2. **Dev**
   ```bash
   npm run dev
   ```
   Open the URL shown (e.g. `http://localhost:5173`). The demo dashboard is the only page.

3. **Build**
   ```bash
   npm run build
   ```
   Output is in `dist/`. Type-check runs as part of the build.

4. **Preview build**
   ```bash
   npm run preview
   ```

## Configuration

No environment variables are required. Optional config can be added later via `.env` and a `.env.example` placeholder.

## Development

- `npm run dev` – start Vite dev server  
- `npm run build` – TypeScript + Vite production build  
- `npm run preview` – serve `dist/` locally  

Lint/format/test are not configured; add as needed.

## Data and SQL

No database or SQL in this repo. All data is static mock in `src/mock/`.

## Troubleshooting

- **Build fails** – Run `npm install` and ensure Node supports the project’s engines.
- **Theme not switching** – The demo page sets `data-theme` on its root; ensure `src/theme/tokens.css` is imported (via `src/index.css`).
- **Charts or table empty** – Line/bar charts and DataTable show an empty state when there is no data; pass `emptyState` (or chart `emptyState`) for custom copy.
