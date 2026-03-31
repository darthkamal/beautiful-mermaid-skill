# beautiful-mermaid API Reference

## Table of Contents
- [Rendering Functions](#rendering-functions)
- [Parsing Functions](#parsing-functions)
- [Theming Utilities](#theming-utilities)
- [RenderOptions](#renderoptions)
- [AsciiRenderOptions](#ascirenderoptions)
- [DiagramColors](#diagramcolors)
- [Exported Constants](#exported-constants)

---

## Rendering Functions

### `renderMermaidSVG(text, options?)`

Synchronous SVG rendering. Returns a self-contained SVG string.

```typescript
function renderMermaidSVG(text: string, options?: RenderOptions): string
```

### `renderMermaidSVGAsync(text, options?)`

Async wrapper (same output as sync). Returns `Promise<string>`.

```typescript
function renderMermaidSVGAsync(text: string, options?: RenderOptions): Promise<string>
```

### `renderMermaidASCII(text, options?)`

Renders diagram to ASCII/Unicode multi-line string.

```typescript
function renderMermaidASCII(text: string, options?: AsciiRenderOptions): string
```

**Deprecated aliases** (still functional):
- `renderMermaidSync` → `renderMermaidSVG`
- `renderMermaid` → `renderMermaidSVGAsync`

---

## Parsing Functions

### `parseMermaid(text)`

Parses Mermaid flowchart/state text to a structured graph. Useful for custom processing.

```typescript
function parseMermaid(text: string): MermaidGraph
```

Returns a `MermaidGraph` with:
- `nodes: Map<string, MermaidNode>` — node id → node definition
- `edges: MermaidEdge[]` — list of all edges
- `subgraphs: MermaidSubgraph[]` — nested subgraph definitions
- `classDefs: Map<string, Record<string, string>>` — CSS-like class definitions
- `classAssignments: Map<string, string>` — node id → class name
- `nodeStyles: Map<string, Record<string, string>>` — inline node style overrides
- `linkStyles: Map<number | 'default', Record<string, string>>` — edge style overrides by index
- `direction: Direction` — layout direction (TD, TB, LR, BT, RL)

---

## Theming Utilities

### `fromShikiTheme(theme)`

Extracts diagram colors from a Shiki/VS Code theme object.

```typescript
function fromShikiTheme(theme: ShikiThemeLike): DiagramColors
```

Usage:
```typescript
import { fromShikiTheme } from 'beautiful-mermaid';
import { getSingletonHighlighter } from 'shiki';

const hl = await getSingletonHighlighter({ themes: ['github-dark'] });
const colors = fromShikiTheme(hl.getTheme('github-dark'));
const svg = renderMermaidSVG(text, colors);
```

---

## RenderOptions

All properties are optional.

```typescript
interface RenderOptions {
  // Colors (two-color minimum: bg + fg; others auto-derived)
  bg?: string;       // Background. Default: '#FFFFFF'
  fg?: string;       // Foreground text. Default: '#27272A'
  line?: string;     // Edge/connector color (overrides auto-derived)
  accent?: string;   // Arrow heads, highlights (overrides auto-derived)
  muted?: string;    // Secondary text, edge labels (overrides auto-derived)
  surface?: string;  // Node fill tint (overrides auto-derived)
  border?: string;   // Node/group stroke color (overrides auto-derived)

  // Typography
  font?: string;     // Font family. Default: 'Inter'

  // Spacing (px)
  padding?: number;           // Canvas padding. Default: 40
  nodeSpacing?: number;       // Horizontal spacing between siblings. Default: 28
  layerSpacing?: number;      // Vertical spacing between layers. Default: 48
  componentSpacing?: number;  // Spacing between disconnected components. Default: nodeSpacing

  // Rendering
  transparent?: boolean;  // Transparent background. Default: false
  interactive?: boolean;  // Hover tooltips (XY charts only). Default: false
}
```

### Color Auto-Derivation (when optional colors omitted)

When only `bg` and `fg` are provided, all other colors are derived via CSS `color-mix()`:

| Variable | Derivation | Role |
|----------|-----------|------|
| `--_text` | 100% fg | Primary text |
| `--_text-sec` | 60% fg in bg | Group headers, secondary text |
| `--_text-muted` | 40% fg in bg | Edge labels, notes |
| `--_text-faint` | 25% fg in bg | De-emphasized text |
| `--_line` | 50% fg in bg | Edge/connector lines |
| `--_arrow` | 85% fg in bg | Arrow heads |
| `--_node-fill` | 3% fg in bg | Node background tint |
| `--_node-stroke` | 20% fg in bg | Node borders |
| `--_group-fill` | var(--bg) | Subgraph background |
| `--_group-hdr` | 5% fg in bg | Subgraph header band |
| `--_inner-stroke` | 12% fg in bg | Inner dividers (class/ER) |
| `--_key-badge` | 10% fg in bg | PK/FK badge backgrounds (ER) |

---

## AsciiRenderOptions

```typescript
interface AsciiRenderOptions {
  useAscii?: boolean;        // Use ASCII chars (+,-,|,>) instead of Unicode (┌─┐│). Default: false
  paddingX?: number;         // Horizontal node spacing. Default: 5
  paddingY?: number;         // Vertical node spacing. Default: 5
  boxBorderPadding?: number; // Inner padding inside boxes. Default: 1
  colorMode?: ColorMode | 'auto';  // Color encoding for terminal. Default: 'auto' (auto-detects environment)
  theme?: Partial<AsciiTheme>; // Optional color overrides
}

type ColorMode = 'none' | 'ansi16' | 'ansi256' | 'truecolor' | 'html';
```

### ColorMode values

| Mode | Use case |
|------|----------|
| `'none'` | No color codes (plain text) |
| `'auto'` | Auto-detect terminal capabilities |
| `'ansi16'` | 16-color ANSI (widest compatibility) |
| `'ansi256'` | 256-color ANSI |
| `'truecolor'` | Full RGB (modern terminals) |
| `'html'` | HTML `<span style="color:...">` tags |

### ASCII examples

```typescript
// Plain ASCII (no Unicode, no color)
const art = renderMermaidASCII(text, { useAscii: true, colorMode: 'none' });

// Unicode with truecolor terminal output
const art = renderMermaidASCII(text, {
  colorMode: 'truecolor',
  theme: { nodeBg: '#1e1e2e', nodeFg: '#cdd6f4' }
});
```

---

## DiagramColors

```typescript
interface DiagramColors {
  bg: string;       // Required
  fg: string;       // Required
  line?: string;
  accent?: string;
  muted?: string;
  surface?: string;
  border?: string;
}
```

---

## Exported Constants

```typescript
// All 15 built-in themes
THEMES: Record<ThemeName, DiagramColors>

// Default color values
DEFAULTS: { bg: string; fg: string }
```

See [themes.md](themes.md) for all theme names and their color values.
