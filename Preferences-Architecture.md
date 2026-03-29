# Preferences Architecture

## How It Works

- `useSyncExternalStore` hook (`usePreferences.ts`) manages state outside React so CSS classes apply before first paint
- Toggling flips `.dark`, `.a11y`, or `.low-carbon` class on `<html>`
- All preferences persist to `localStorage` under the key `colorx-preferences`
- Motion animations disabled at the app level via `MotionConfig` wrapper in `App.tsx`
- System `prefers-color-scheme` respected on first visit when no stored preference exists

## State Shape

```typescript
interface Preferences {
  dark: boolean;
  a11y: boolean;
  lowCarbon: boolean;
}
```

## CSS Cascade

```
:root              -- light theme (default)
.dark              -- dark theme overrides
.a11y              -- enhanced contrast, larger text, focus rings, underlined links, no motion
.low-carbon        -- system fonts, no shadows, no motion, simplified cards
```

Classes are applied directly to `<html>` and cascade to all children. Multiple classes compose cleanly (e.g. `.dark.a11y.low-carbon` all active at once).

## Key Files

- `apps/web/src/hooks/usePreferences.ts` -- state management
- `apps/web/src/index.css` -- CSS overrides for `.a11y` and `.low-carbon`
- `apps/web/src/App.tsx` -- `MotionConfig` reads `motionDisabled` from preferences
- `apps/web/src/components/layout/Nav.tsx` -- toggle buttons with tooltips
