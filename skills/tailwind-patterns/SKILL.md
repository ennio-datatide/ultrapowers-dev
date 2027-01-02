---
name: Tailwind Patterns
description: "Use when building UIs with Tailwind CSS. Covers utility-first approach, design tokens, responsive patterns, custom themes, plugin system, and component extraction."
---

# Tailwind Patterns

Compose small, single-purpose utility classes instead of writing custom CSS. Stay within the design system scale and your UI stays consistent.

## Utility-First Approach

- **Compose in markup.** `className="flex items-center gap-4 rounded-lg bg-white p-6 shadow-md"` replaces a custom `.card` class.
- **Avoid premature abstraction.** Repeat utility strings before extracting a component.
- **Use `@apply` sparingly** -- only in base styles or third-party component overrides.

## Design Tokens & Theme

- **Tailwind 4 keeps the theme in CSS.** Define colors, fonts and breakpoints with `@theme`; each becomes a utility and a CSS variable.
  ```css
  @import "tailwindcss";
  @theme {
    --color-brand-500: #3b82f6;
    --font-sans: "Inter", sans-serif;
  }
  ```
- **A project with `tailwind.config.ts`** is on version 3, or loads the file with `@config`. Follow what the project has; there, add values under `theme.extend`.
- **Semantic color names** (`brand`, `surface`, `muted`) over raw values (`blue-500`) for maintainability.

## Responsive Patterns

- **Mobile-first.** Unprefixed utilities apply to all sizes; `md:`, `lg:` add overrides at larger breakpoints.
- **Common pattern:** `className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"`.
- **Container queries** (v3.2+): `@container` and `@lg:` for component-level responsiveness independent of viewport.

## Component Extraction

- **Extract to React/Vue/Svelte components** -- not CSS classes. The component is the abstraction boundary.
- **`clsx` or `tailwind-merge`** for conditional class composition without conflicts.
- **`cva` (class-variance-authority)** for type-safe variant APIs across multiple props.

## Plugin System

- **Official plugins:** `@tailwindcss/typography` (prose), `@tailwindcss/forms` (resets), `@tailwindcss/container-queries`.
- **Custom plugins** for project-specific utilities via `plugin(({ addUtilities }) => { ... })`.

## Dark Mode

- **`class` strategy** (default in v3.4+): toggle via `.dark` class on `<html>`.
- **Pattern:** `className="bg-white dark:bg-gray-900 text-gray-900 dark:text-gray-100"`.

## Common Pitfalls

| Pitfall | Fix |
|---|---|
| Overusing `@apply` creating a shadow CSS system | Compose utilities in markup; extract components instead |
| String interpolation breaking PurgeCSS | Use complete class names (`bg-red-500`), never `bg-${color}-500` |
| Losing the default scale | Add to `@theme`; clear a namespace (`--color-*: initial`) only on purpose |
| Conflicting utilities (`p-4 p-6`) | Use `tailwind-merge` to resolve conflicts automatically |
| Giant className strings without organization | Group by concern: layout, spacing, typography, color, state |

## Attribution
**Original** -- Datatide, MIT licensed.
