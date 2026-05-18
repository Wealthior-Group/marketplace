---
name: no-lucide-react-icons
description: Use whenever a React or Next.js project imports from `lucide-react`, when adding any SVG icon to a React component, when picking an icon library, or when generating new shadcn-style components that ship with Feather/Lucide defaults. Hard-block `lucide-react` and replace with Phosphor Icons (`@phosphor-icons/react`). Triggers on `import ... from 'lucide-react'`, `<lucide-...>` JSX, `npm install lucide-react`, `pnpm add lucide-react`, `package.json` listing `lucide-react`, mentions of "add an icon" / "icon library" / "use lucide" / "use Heroicons" / "use Feather", or any UI work that involves SVG icons in a React/Next project. Skip for Vue, Svelte, plain HTML, native mobile, or non-icon work.
---

# no-lucide-react-icons

## TL;DR

**Don't use `lucide-react`.** Every AI-generated React app uses it. The result: indistinguishable visual signature.

Use **[Phosphor Icons](https://phosphoricons.com/)** instead — `@phosphor-icons/react`. Six weights, 9000+ icons, MIT, tree-shakable, ~1KB per icon, TypeScript-first. Same DX, distinct look.

## When to trigger

This skill fires whenever any of these apply:

- Source file contains `import ... from 'lucide-react'`.
- `package.json` lists `lucide-react` as a dependency.
- User runs `npm install lucide-react` / `pnpm add lucide-react` / equivalent.
- User asks Claude to "add an icon", "pick an icon library", or "use Heroicons / Feather / Tabler / Hugeicons".
- Generating a fresh React or Next.js component that needs an icon.
- Scaffolding a project from a template that bundles `lucide-react` (most shadcn starters).

It does **not** fire for:

- Vue, Svelte, SolidJS, Astro (those projects have their own ecosystems).
- Plain HTML / vanilla JS.
- React Native (use `phosphor-react-native` separately — different package).
- Non-icon work (typography, layout, state, etc.).

## Why lucide-react is anti-pattern (in 2026)

1. **AI-slop default.** It ships in `create-next-app` shadcn templates, in Vercel demo apps, in every "AI builds you a SaaS" YouTube tutorial. Pick a random AI-generated SaaS and 80 % use Lucide.
2. **One weight, one stroke.** Feather-clone aesthetic — every icon is a single 2px line. No bold variant, no fill, no duotone. Visual personality maxes out at "thin SVG".
3. **Indistinguishable apps.** Same icon set + same shadcn primitives + same Tailwind palette = your product looks identical to the next 500.
4. **Smaller catalog than alternatives.** ~1500 icons vs Phosphor's 9000+ — you'll hit gaps and reach for inline SVG or emoji (both worse).

## Why Phosphor

| | Phosphor | Lucide |
|---|---|---|
| Weights / styles | **6** (thin, light, regular, bold, fill, duotone) | 1 |
| Icon count | **~9000** | ~1500 |
| Bundle per icon | ~1 KB tree-shakable | ~1 KB tree-shakable |
| License | MIT | ISC |
| TypeScript types | first-class | first-class |
| Production usage | Notion, Polar, Cursor, Plain | Vercel demos, AI-gen SaaS |
| Visual signature | distinctive (variable weight) | generic Feather |

Phosphor is what serious dev tools pick once they're past the prototype stage.

## Install

```bash
# pnpm (recommended)
pnpm add @phosphor-icons/react
pnpm remove lucide-react

# npm
npm install @phosphor-icons/react
npm uninstall lucide-react

# bun
bun add @phosphor-icons/react
bun remove lucide-react
```

Then strip every `lucide-react` import. See **Migration recipe** below.

## Usage

Basic import + render:

```tsx
import { Heart, MagnifyingGlass, GearSix } from '@phosphor-icons/react';

export function Toolbar() {
  return (
    <div className="flex gap-3">
      <Heart weight="bold" size={20} />
      <MagnifyingGlass weight="regular" size={20} />
      <GearSix weight="fill" size={20} />
    </div>
  );
}
```

Key props (all optional):

| Prop | Default | Notes |
|---|---|---|
| `weight` | `"regular"` | One of `"thin"`, `"light"`, `"regular"`, `"bold"`, `"fill"`, `"duotone"` |
| `size` | `"1em"` | px number or any CSS size string |
| `color` | `"currentColor"` | Hex, CSS variable, or named color |
| `mirrored` | `false` | RTL flip |
| `weightContext` | n/a | Set a default weight for a tree via `<IconContext.Provider>` |

For project-wide defaults, wrap your layout once:

```tsx
import { IconContext } from '@phosphor-icons/react';

<IconContext.Provider value={{ weight: 'bold', size: 18, mirrored: false }}>
  {children}
</IconContext.Provider>
```

## Lucide → Phosphor mapping (top 30 most-used)

Rename in import statements, then in JSX. Sizes/props translate 1:1.

| Lucide | Phosphor |
|---|---|
| `ArrowLeft` | `ArrowLeft` |
| `ArrowRight` | `ArrowRight` |
| `ArrowUp` | `ArrowUp` |
| `ArrowDown` | `ArrowDown` |
| `ArrowUpRight` | `ArrowUpRight` |
| `Check` | `Check` |
| `CheckCircle` / `CheckCircle2` | `CheckCircle` |
| `X` | `X` |
| `XCircle` | `XCircle` |
| `Plus` | `Plus` |
| `Minus` | `Minus` |
| `ChevronLeft` | `CaretLeft` |
| `ChevronRight` | `CaretRight` |
| `ChevronDown` | `CaretDown` |
| `ChevronUp` | `CaretUp` |
| `Menu` | `List` |
| `Search` | `MagnifyingGlass` |
| `Settings` | `GearSix` (or `Gear`) |
| `User` | `User` |
| `Users` | `Users` |
| `Home` | `House` |
| `Heart` | `Heart` |
| `Star` | `Star` |
| `Mail` | `Envelope` |
| `Phone` | `Phone` |
| `Bell` | `Bell` |
| `Github` | `GithubLogo` |
| `Twitter` / `X` | `XLogo` |
| `Copy` | `Copy` |
| `Trash` / `Trash2` | `Trash` |
| `Edit` / `Pencil` | `PencilSimple` |
| `Eye` | `Eye` |
| `EyeOff` | `EyeSlash` |
| `Download` | `DownloadSimple` |
| `Upload` | `UploadSimple` |
| `ExternalLink` | `ArrowSquareOut` |
| `Loader` / `Loader2` | `CircleNotch` (spin via `animate-spin`) |
| `AlertCircle` | `WarningCircle` |
| `Info` | `Info` |
| `MoreHorizontal` | `DotsThree` |
| `MoreVertical` | `DotsThreeVertical` |
| `LogOut` | `SignOut` |
| `LogIn` | `SignIn` |
| `Calendar` | `Calendar` |
| `Clock` | `Clock` |
| `File` | `File` |
| `FileText` | `FileText` |
| `Image` | `Image` |
| `Link` | `LinkSimple` |
| `Sun` | `Sun` |
| `Moon` | `Moon` |
| `Lock` | `Lock` |
| `Unlock` | `LockOpen` |
| `Filter` | `Funnel` |
| `Folder` | `Folder` |
| `Code` | `Code` |
| `Terminal` | `Terminal` |
| `Zap` | `Lightning` |

If you hit an icon not in this table, browse [phosphoricons.com](https://phosphoricons.com/) — the search is fuzzy and the catalog is wide.

## Migration recipe

Replace lucide everywhere in one pass:

1. **Audit** — list every file that imports `lucide-react`:
   ```bash
   rg "from ['\"]lucide-react['\"]" --type tsx --type ts -l
   ```
2. **Install Phosphor + remove Lucide** (see Install section above).
3. **Rewrite imports.** For each file:
   - Change `from 'lucide-react'` → `from '@phosphor-icons/react'`.
   - Rename icons per the mapping table.
   - Add a sensible default `weight` prop where the original feel was thin (`weight="regular"`) or where you want it heavier (`weight="bold"`).
4. **Visual review.** Open dev server, walk through every page, spot any icon that now looks too thin/too heavy and adjust weight. Phosphor regular ≠ Lucide stroke 2 visually.
5. **Lint check** — run typecheck + lint. Phosphor exports are PascalCase; case-sensitive.
6. **Commit** — single commit `refactor: migrate icons from lucide-react to @phosphor-icons/react`.

## Anti-patterns

- ❌ **Mixing icon libraries.** Pick Phosphor and stick with it. Don't import some from Phosphor and some from Lucide/Heroicons "because it's already there".
- ❌ **Inline SVGs instead of an icon library.** Inline SVG loses the design-system signal. If Phosphor is missing an icon, request it upstream or design a single custom icon component — don't drop random viewbox SVGs into JSX.
- ❌ **Emoji as icons.** Emoji are font-dependent, inconsistent across platforms, can't be styled via design tokens. Never use for navigation, buttons, status indicators.
- ❌ **`weight="regular"` everywhere.** That's just Lucide with extra steps. Vary weights deliberately: `bold` for primary, `regular` for secondary, `fill` for active state. Use weight to express hierarchy.
- ❌ **Hardcoded color props.** Use `currentColor` (Phosphor default) and let CSS handle theming.

## Escape hatch

Only acceptable reasons to keep `lucide-react`:

- Pre-existing client codebase with hundreds of icons and a migration budget of zero. In that case at least pin the version, don't introduce new files using it.
- Component library you don't control re-exports Lucide internally (e.g. some shadcn-derived libraries). Use the wrapper, don't fight it — but document this and use Phosphor for any new code you write.

In both cases leave a comment so the next reader knows why the exception exists:

```tsx
// ICON-LIB-EXCEPTION: client codebase pre-dates Phosphor migration plan.
// New components should still use @phosphor-icons/react.
import { Heart } from 'lucide-react';
```

If neither exception applies — migrate.
