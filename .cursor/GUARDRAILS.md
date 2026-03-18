# Dashboard Widget Library Guardrails

## Product Guardrails
- Build a reusable React component library for internal admin dashboards.
- Prioritize developer ergonomics and reusability over flashy visuals.
- Support dark mode from the start.
- No backend in v1.
- No authentication in v1.
- No cloud dependency in v1.
- Use static sample data only.
- Every widget must be usable as a standalone component with typed props.
- Every widget must also be demonstrated on a local demo page.
- Focus on common dashboard needs: stats, tables, filters, simple charts.
- Avoid overbuilding niche widgets in v1.

## Design Guardrails
- Visual style should feel clean, modern, and admin-focused.
- Default to a restrained aesthetic, not a marketing-site aesthetic.
- Use spacing, typography, borders, and contrast for hierarchy.
- Support both dark mode and light mode through theme tokens.
- Avoid hardcoded colors inside components. Use CSS variables or theme tokens.
- Components should look good in dense internal-dashboard layouts.
- Prefer subtle hover states and restrained motion.
- Components must remain readable at smaller dashboard sizes.

## Engineering Guardrails
- Use React + TypeScript.
- Prefer functional components and typed props.
- Keep components presentational where possible.
- Separate UI primitives from composed widgets.
- Keep chart logic simple and understandable in v1.
- Avoid unnecessary dependencies.
- Do not introduce state management libraries in v1.
- Use local component state only where required.
- Sample data should live in a dedicated mock data folder.
- Keep components easy to copy into another app later.

## API Design Guardrails
- Every reusable widget should expose a minimal, well-named prop interface.
- Props should be explicit and typed.
- Avoid giant config objects unless they clearly improve reuse.
- Prefer composition over deeply nested abstraction.
- Sensible defaults are good, but avoid hidden behavior.

## Testing Guardrails
- Each prompt must end in a visible result that can be tested quickly.
- Prefer lightweight command-line checks and visual confirmation in the browser.
- Do not move to the next prompt until the current prompt works.

## Folder Guardrails
- `src/components/primitives` for reusable small building blocks
- `src/components/widgets` for dashboard widgets
- `src/theme` for tokens and theme logic
- `src/mock` for sample data
- `src/types` for shared TypeScript types
- `src/pages` for the demo dashboard page

## Non-Goals for V1
- No drag-and-drop layout builder
- No server-side rendering
- No persistence
- No real API integration
- No package publishing workflow yet
- No complex data grid features like virtualization or column pinning
- No advanced chart interactions beyond basic tooltip/legend if needed



Aim for the following file structure
dashboard-widget-library/
  src/
    components/
      primitives/
        Button.tsx
        Card.tsx
        Select.tsx
        Input.tsx
        Badge.tsx
      widgets/
        StatCard.tsx
        FilterBar.tsx
        DataTable.tsx
        LineChart.tsx
        BarChart.tsx
    mock/
      dashboardData.ts
    pages/
      DemoDashboard.tsx
    theme/
      tokens.css
      theme.ts
    types/
      dashboard.ts
    App.tsx
    main.tsx