---
name: beautiful-mermaid
description: "Generate beautiful Mermaid diagrams as SVG or ASCII/Unicode art using the beautiful-mermaid library. Use when: (1) creating or rendering flowcharts, sequence diagrams, class diagrams, ER diagrams, state diagrams, or XY charts, (2) visualizing code architecture, data flows, database schemas, or system design, (3) code imports or works with 'beautiful-mermaid', (4) user wants terminal-friendly ASCII/Unicode diagram output, (5) user needs themed or styled Mermaid diagrams (light/dark/custom colors), (6) rendering Mermaid syntax programmatically in Node.js, browser, Electron, or worker environments."
---

# Beautiful Mermaid

Renders Mermaid diagram syntax into beautiful, themed SVG strings or ASCII/Unicode terminal art. Zero DOM, pure TypeScript, synchronous, runs anywhere (Node, browser, Electron, workers).

## Quick Start

```bash
npm install beautiful-mermaid
```

```typescript
import { renderMermaidSVG, renderMermaidASCII, THEMES } from 'beautiful-mermaid';

// SVG (for browser/HTML embedding)
const svg = renderMermaidSVG(`
  graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Done]
    B -->|No| D[Skip]
`);

// ASCII/Unicode (for terminal / plain-text contexts)
const art = renderMermaidASCII(`graph TD; A --> B`);

// With a built-in theme
const themedSvg = renderMermaidSVG(diagramText, THEMES['tokyo-night']);

// Two-color minimum — all other colors auto-derived via color-mix()
const darkSvg = renderMermaidSVG(diagramText, { bg: '#1e1e2e', fg: '#cdd6f4' });
```

## Choosing a Diagram Type

| Goal | Diagram Type | Syntax Prefix |
|------|-------------|---------------|
| Process flows, decision trees, DAGs | Flowchart | `graph TD` / `graph LR` |
| State machines, object lifecycles | State | `stateDiagram-v2` |
| Time-ordered message exchanges | Sequence | `sequenceDiagram` |
| OOP class hierarchies, relationships | Class | `classDiagram` |
| Database schemas, entity relationships | ER | `erDiagram` |
| Bar charts, line charts, data viz | XY Chart | `xychart-beta` |

See [diagram-syntax.md](references/diagram-syntax.md) for complete syntax examples per type.

## Output Mode Selection

**SVG** (`renderMermaidSVG` / `renderMermaidSVGAsync`):
- Self-contained SVG string with embedded `<style>` and CSS custom properties
- For browser display, HTML embedding, or export to image
- Supports live theme switching without re-rendering (see below)

**ASCII/Unicode** (`renderMermaidASCII`):
- Multi-line string using Unicode box-drawing chars (default) or `+`, `-`, `|` (ASCII mode)
- For terminal output, inline code comments, plain-text docs, README files
- Optional ANSI color codes for terminal color support

## Theming

```typescript
// Built-in theme (15 available)
const svg = renderMermaidSVG(text, THEMES['catppuccin-mocha']);

// Enriched: optional colors override auto-derived values
const svg = renderMermaidSVG(text, {
  bg: '#ffffff',
  fg: '#27272a',
  accent: '#6366f1',   // arrow heads, highlights
  muted: '#a1a1aa',    // edge labels, secondary text
  surface: '#f4f4f5',  // node fill tint
  border: '#d4d4d8',   // node/group strokes
  line: '#71717a',     // connector lines
});

// From a Shiki theme (VS Code themes)
import { fromShikiTheme } from 'beautiful-mermaid';
const colors = fromShikiTheme(shikiTheme);
const svg = renderMermaidSVG(text, colors);
```

See [themes.md](references/themes.md) for all 15 built-in theme names and their color values.

## Key Options

| Option | Type | Default | Purpose |
|--------|------|---------|---------|
| `bg` | string | `#FFFFFF` | Background color |
| `fg` | string | `#27272A` | Foreground/text color |
| `accent` | string? | — | Arrow heads, highlights |
| `muted` | string? | — | Edge labels, secondary text |
| `font` | string | `"Inter"` | Font family |
| `padding` | number | `40` | Canvas padding (px) |
| `nodeSpacing` | number | `28` | Horizontal spacing between siblings |
| `layerSpacing` | number | `48` | Vertical spacing between layers |
| `transparent` | boolean | `false` | Transparent SVG background |
| `interactive` | boolean | `false` | Hover tooltips (XY charts only) |

For `AsciiRenderOptions` and the full interface, see [api-reference.md](references/api-reference.md).

## Live Theme Switching (Browser)

SVG output uses CSS custom properties on the root `<svg>` element — change theme without re-rendering:

```typescript
const svgEl = document.querySelector('svg');
svgEl.style.setProperty('--bg', '#1e1e2e');
svgEl.style.setProperty('--fg', '#cdd6f4');
```

## Obsidian Integration

**Primary approach — Beautiful Mermaid plugin:**
Install the Beautiful Mermaid Obsidian plugin. It intercepts all ` ```mermaid ` blocks automatically, rendering them with beautiful-mermaid. In auto mode it maps Obsidian's CSS variables to diagram colors so the output follows your vault theme live. No script or manual step required — just write Mermaid syntax as normal.

**Secondary approach — SVG file embedding (no plugin):**
Generate SVG files from a Node.js script and embed them in notes:

```typescript
import { writeFileSync } from 'fs';
import { renderMermaidSVG, THEMES } from 'beautiful-mermaid';

const svg = renderMermaidSVG(`
  graph TD
    A[Idea] --> B[Draft]
    B --> C{Review}
    C -->|Pass| D[Publish]
    C -->|Fail| B
`, THEMES['catppuccin-mocha']);

writeFileSync('vault/assets/my-diagram.svg', svg);
```

Then embed in your note:

```markdown
![[assets/my-diagram.svg]]
```

Use `transparent: true` to let the SVG inherit Obsidian's note background.

## Low-Level Parsing

```typescript
import { parseMermaid } from 'beautiful-mermaid';

// Returns MermaidGraph: { nodes, edges, subgraphs, classDefs, nodeStyles, classAssignments, linkStyles }
const graph = parseMermaid(`graph TD; A --> B`);
```
