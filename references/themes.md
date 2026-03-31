# beautiful-mermaid Themes Reference

## Table of Contents
- [Using Themes](#using-themes)
- [Built-in Themes](#built-in-themes)
- [Color System](#color-system)
- [Custom Colors](#custom-colors)
- [Shiki Integration](#shiki-integration)
- [Live Theme Switching](#live-theme-switching)

---

## Using Themes

```typescript
import { renderMermaidSVG, THEMES } from 'beautiful-mermaid';

// By theme name
const svg = renderMermaidSVG(text, THEMES['tokyo-night']);

// Inspect a theme's colors
console.log(THEMES['catppuccin-mocha']);
// { bg: '#1e1e2e', fg: '#cdd6f4', accent: '#cba6f7', ... }
```

---

## Built-in Themes

All 15 theme names (use as keys into `THEMES`):

### Dark Themes

| Name | bg | fg | Notes |
|------|----|----|-------|
| `zinc-dark` | `#18181B` | `#FAFAFA` | Clean neutral dark (Zinc) |
| `tokyo-night` | `#1a1b26` | `#a9b1d6` | Blue-purple; line/accent enriched |
| `tokyo-night-storm` | `#24283b` | `#a9b1d6` | Softer variant of Tokyo Night |
| `catppuccin-mocha` | `#1e1e2e` | `#cdd6f4` | Warm dark with pastel accents |
| `nord` | `#2e3440` | `#d8dee9` | Arctic blue-grey; accent enriched |
| `dracula` | `#282a36` | `#f8f8f2` | Classic purple-based dark |
| `one-dark` | `#282c34` | `#abb2bf` | Atom editor dark |
| `github-dark` | `#0d1117` | `#e6edf3` | GitHub dark mode |
| `solarized-dark` | `#002b36` | `#839496` | Warm teal dark |

### Light Themes

| Name | bg | fg | Notes |
|------|----|----|-------|
| `zinc-light` | `#FFFFFF` | `#27272A` | Clean neutral light (Zinc, default) |
| `tokyo-night-light` | `#d5d6db` | `#343b58` | Tokyo Night light variant |
| `catppuccin-latte` | `#eff1f5` | `#4c4f69` | Light Catppuccin |
| `nord-light` | `#eceff4` | `#2e3440` | Arctic blue-grey light |
| `github-light` | `#ffffff` | `#1f2328` | GitHub light mode |
| `solarized-light` | `#fdf6e3` | `#657b83` | Warm cream |

---

## Color System

beautiful-mermaid uses a **two-tier theming model**:

### Tier 1: Mono Mode (bg + fg only)

All other colors are automatically derived using CSS `color-mix()` at calibrated percentages. Guarantees visual hierarchy on any background.

```typescript
// Minimal — everything else auto-derived
renderMermaidSVG(text, { bg: '#1e1e2e', fg: '#cdd6f4' });
```

### Tier 2: Enriched Mode (bg + fg + optional overrides)

Add any combination of the 5 optional colors to override auto-derived values:

| Color | Role | When to override |
|-------|------|-----------------|
| `accent` | Arrow heads, highlights | Brand colors, vivid contrasts |
| `muted` | Edge labels, secondary text | Softer secondary text |
| `surface` | Node fill tint | Subtle background differentiation |
| `border` | Node/group strokes | Stronger visual separation |
| `line` | Edge/connector lines | Distinct from node text |

```typescript
// Partial enrichment — only override what you need
renderMermaidSVG(text, {
  bg: '#ffffff',
  fg: '#27272a',
  accent: '#6366f1',  // only override accent
});
```

---

## Custom Colors

Any CSS color value works: hex, rgb(), hsl(), named colors, or CSS variables.

```typescript
// CSS variables (useful for dynamic theming in browser)
renderMermaidSVG(text, {
  bg: 'var(--color-bg)',
  fg: 'var(--color-text)',
  accent: 'var(--color-primary)',
});

// HSL
renderMermaidSVG(text, {
  bg: 'hsl(220, 20%, 10%)',
  fg: 'hsl(220, 20%, 85%)',
});

// Transparent background
renderMermaidSVG(text, {
  fg: '#27272a',
  transparent: true,
});
```

---

## Shiki Integration

Extract colors directly from any Shiki/VS Code theme:

```typescript
import { fromShikiTheme, renderMermaidSVG } from 'beautiful-mermaid';
import { getSingletonHighlighter } from 'shiki';

const hl = await getSingletonHighlighter({ themes: ['github-dark', 'github-light'] });

// Match diagram theme to code highlighting theme
const colors = fromShikiTheme(hl.getTheme('github-dark'));
const svg = renderMermaidSVG(text, colors);
```

`fromShikiTheme` maps VS Code theme token colors to diagram color roles:
- Editor background → `bg`
- Editor foreground → `fg`
- String/keyword colors → `accent`
- Comments → `muted`

---

## Live Theme Switching

SVG output embeds colors as CSS custom properties on the `<svg>` root element. Update them without re-rendering:

```typescript
const svgEl = document.querySelector('svg');

function applyTheme(theme: DiagramColors) {
  svgEl.style.setProperty('--bg', theme.bg);
  svgEl.style.setProperty('--fg', theme.fg);
  if (theme.accent)  svgEl.style.setProperty('--accent',  theme.accent);
  if (theme.muted)   svgEl.style.setProperty('--muted',   theme.muted);
  if (theme.line)    svgEl.style.setProperty('--line',    theme.line);
  if (theme.surface) svgEl.style.setProperty('--surface', theme.surface);
  if (theme.border)  svgEl.style.setProperty('--border',  theme.border);
}

// Toggle between light/dark instantly
applyTheme(THEMES['github-dark']);
```

### CSS Variables on SVG Root

The rendered SVG uses these variables (set on the `<svg>` element):

| Variable | Description |
|----------|-------------|
| `--bg` | Background |
| `--fg` | Foreground text |
| `--accent` | Accent (or derived) |
| `--muted` | Muted (or derived) |
| `--surface` | Surface tint (or derived) |
| `--border` | Border/stroke (or derived) |
| `--line` | Line color (or derived) |
