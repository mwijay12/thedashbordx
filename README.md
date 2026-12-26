# thedashbordx — Fernly project dashboard

A Vite + React + TypeScript + Tailwind CSS v4 app wired up in the **shadcn/ui project
structure**, containing the **Fernly** project-management dashboard (Kanban board,
calendar, settings, analytics/team/help previews).

![stack](https://img.shields.io/badge/React%2019-Vite%208-Tailwind%20v4-1d7347?style=flat-square)

## Getting started

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # type-check + production build
npm run preview
```

| Script            | What it does                          |
| ----------------- | ------------------------------------- |
| `npm run dev`     | Vite dev server on `0.0.0.0:5173`     |
| `npm run build`   | `tsc --noEmit` then `vite build`      |
| `npm run preview` | Serve the production build            |
| `npm run typecheck` | Type-check only                     |

## Project structure

```
.
├── components.json                 # shadcn/ui config (CLI reads this)
├── index.html                      # entry HTML + Plus Jakarta Sans font
├── src/
│   ├── index.css                   # Tailwind v4 entry + design tokens (@theme inline)
│   ├── main.tsx                    # React root
│   ├── App.tsx                     # renders the demo
│   ├── lib/
│   │   └── utils.ts                # cn() — clsx + tailwind-merge
│   └── components/
│       ├── fernly-demo.tsx         # demo wrapper (page-level dark-mode sync)
│       └── ui/
│           └── fernly-project-dashboard.tsx   # ← the component
├── tsconfig.json                   # strict TS, "@/*" → "./src/*"
└── vite.config.ts                  # react + @tailwindcss/vite, "@" alias
```

### Why `src/components/ui`?

`src/components/ui` is the shadcn default (`aliases.ui` in `components.json`). Keeping it
matters because the CLI resolves `aliases.ui` when you run `npx shadcn@latest add <name>`
— a different folder means every generated component lands somewhere unexpected, and
imports like `@/components/ui/button` break. Custom/composed components (like
`fernly-demo.tsx`) live one level up in `src/components`.

`src` + the `@` alias is the Vite convention; Next.js apps use the repo root
(`components/ui`) instead. Either way the `ui` folder name and alias must agree with
`components.json`.

## Using the component

```tsx
import FernlyDashboard from "@/components/ui/fernly-project-dashboard";

export default function Page() {
  return <FernlyDashboard accent="#1d7347" workspaceName="Fernly" userName="Noah Castell" theme="light" />;
}
```

| Prop            | Type               | Default          | Description                                                                 |
| --------------- | ------------------ | ---------------- | --------------------------------------------------------------------------- |
| `accent`        | `string` (hex)     | `"#1d7347"`      | Starting accent; every shade is mixed from it. Settings → Appearance can retint live. |
| `workspaceName` | `string`           | `"Fernly"`       | Sidebar wordmark and the signed-in email domain.                            |
| `userName`      | `string`           | `"Noah Castell"` | Top-bar identity and owner of “My tasks”.                                   |
| `theme`         | `"light" \| "dark"`| `"light"`        | Starting theme; the header toggle and Settings own it afterwards. A later prop change still re-applies. |
| `className`     | `string`           | `""`             | Extra classes on the root node.                                             |

The component is **self-contained**: it carries its own data (tasks, projects, team,
events, notifications), local state, and its CSS custom properties are scoped to
`.fy-root`, so it needs no providers, no global store, and no images. Everything it
renders is SVG/CSS + `lucide-react` icons.

Pages inside it: **Dashboard**, **Tasks** (drag-and-drop Kanban with keyboard-accessible
menus), **Calendar** (month grid, agenda, coming up), **Settings** (profile validation,
notification switches, theme/accent/week-start), plus locked previews of Analytics, Team
and Help from the full template.

## Dependencies

Runtime:

- `react`, `react-dom` (19)
- `motion` (imported as `motion/react`) — layout/enter animations, drag ghost, counters
- `lucide-react` — all icons
- `clsx`, `tailwind-merge`, `class-variance-authority` — shadcn utilities

Dev: `vite`, `@vitejs/plugin-react`, `@tailwindcss/vite`, `tailwindcss` (v4),
`tw-animate-css`, `typescript`, `@types/*`.

```bash
npm i motion lucide-react
npm i -D tailwindcss @tailwindcss/vite
```

## Design tokens

`src/index.css` defines the shadcn token set (`--background`, `--card`, `--muted`,
`--border`, `--ring`, …) for light and `.dark`, then maps them through
`@theme inline { --color-card: var(--card); … }`. That is what lets `bg-card`,
`text-muted-foreground` and friends work inside the component: Fernly re-declares the same
variables on `.fy-root` and `.fy-root.fy-dark`, so the utilities retint themselves with no
`dark:` variants.

The dashboard's own look (hatched bars, swirl cards, pills, gradients) is a single
`<style>` block injected by the component, scoped under `.fy-root`.

## Adding more shadcn components

`components.json` is already present, so the CLI works as-is:

```bash
npx shadcn@latest add button dialog input
```

If you ever need to bootstrap a project like this from scratch:

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app && npm i -D tailwindcss @tailwindcss/vite
# add @tailwindcss/vite to vite.config.ts plugins, then:
npx shadcn@latest init      # writes components.json + src/index.css tokens + @ alias
npx shadcn@latest add button
```

## Notes

- `vite.config.ts` binds `0.0.0.0:5173` and allows any preview host so the Arena live
  preview can proxy it.
- Dark mode: the component manages its own `fy-dark` class; `fernly-demo.tsx` additionally
  mirrors a page-level `dark` class on `<html>` (typical shadcn setup) into the `theme`
  prop.
- Accessibility: the component ships landmarks, `aria-current`, roving-tabindex menus,
  focus traps for dialogs, `aria-live` announcements for drag/toasts, and honours
  `prefers-reduced-motion`.
