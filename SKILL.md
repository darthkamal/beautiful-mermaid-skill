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

| Goal | Diagram Type | Syntax Prefix | Use When |
|------|-------------|---------------|----------|
| Process flows, decision trees, DAGs | Flowchart | `graph TD` / `graph LR` | Content describes steps, stages, or sequences of actions |
| State machines, object lifecycles | State | `stateDiagram-v2` | Content describes states and transitions between them |
| Time-ordered message exchanges | Sequence | `sequenceDiagram` | Interactions between actors/systems over time |
| OOP class hierarchies, relationships | Class | `classDiagram` | Object-oriented design, inheritance, associations |
| Database schemas, entity relationships | ER | `erDiagram` | Database design, entity-relationship modeling |
| Bar charts, line charts, data viz | XY Chart | `xychart-beta` | Quantitative data, trends, comparisons |

**Layout direction:** Use `graph TB` (vertical) for hierarchies and sequential flows; `graph LR` (horizontal) for timelines and wide displays.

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
Install the Beautiful Mermaid Obsidian plugin (`darthkamal/obsidian-beautiful-mermaid`). It intercepts all ` ```mermaid ` blocks automatically in both **Reading Mode** and **Live Preview**, rendering them with beautiful-mermaid. In auto mode it maps Obsidian's CSS variables to diagram colors so the output follows your vault theme live. No script or manual step required — just write Mermaid syntax as normal.

Each rendered diagram includes a toolbar with:
- **Pan and zoom** — scroll, pinch, toolbar buttons, double-click to reset
- **SVG** — copies the raw SVG to clipboard
- **PNG** — copies a 2× resolution PNG to clipboard
- **Excalidraw** — converts the diagram to a fully editable `.excalidraw.md` file saved to the vault root and opened immediately in the Excalidraw plugin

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

---

## Diagram Design

**Diagrams should argue, not display.** A good diagram shows relationships, causality, and flow that words alone can't express.

**Isomorphism test:** If you removed all text, would the structure alone communicate the concept? If not, redesign.

**Depth assessment — choose one:**
- **Simple/conceptual:** Abstract labels, relationships (mental models, philosophies, quick overviews)
- **Technical/educational:** Real component names, concrete step labels, decision conditions shown explicitly

**Visual pattern selection:**

| If the concept... | Use this structure |
|-------------------|--------------------|
| Spawns multiple outputs | Fan-out (hub → spokes) |
| Combines inputs | Convergence (arrows merging) |
| Loops or improves | Cycle (arrow returning to start) |
| Transforms input to output | Assembly line (before → process → after) |
| Compares two things | Side-by-side subgraphs |
| Has phases | Swimlane subgraphs |
| Has hierarchy | Tree (top-down graph) |

Each major concept should use a **different** visual structure — avoid uniform boxes.

---

## Critical Syntax Rules

These four rules prevent the most common parse errors. See [syntax-rules.md](references/syntax-rules.md) for the full reference.

**Rule 1 — No `number. space` in node text:**
```
❌ [1. Perception]    → Parse error: Unsupported markdown: list
✅ [1.Perception]  ✅ [① Perception]  ✅ [Step 1: Perception]
```

**Rule 2 — Subgraph names with spaces need ID format:**
```
❌ subgraph AI Agent Core
✅ subgraph agent["AI Agent Core"]
✅ Title --> agent    (reference by ID, not display name)
```

**Rule 3 — Special characters in node text:**
```
✅ ["Text with spaces"]
✅ 『』 instead of "quotes"   ✅ 「」 instead of (parens)
✅ <br/> only inside ((Circle<br/>nodes))
```

**Rule 4 — Reference nodes by ID only:**
```
A[Display Text]
✅ A --> B       ❌ Display Text --> Other Text
```

---

## Mermaid Style Color Defaults

Use these semantic colors in `style` declarations for consistent, professional diagrams:

| Role | Fill | Stroke |
|------|------|--------|
| Start / input | `#d3f9d8` | `#2f9e44` |
| End / output / success | `#c5f6fa` | `#0c8599` |
| Decision / branch | `#fff4e6` | `#e67700` |
| Process / action | `#e5dbff` | `#5f3dc4` |
| Storage / data / memory | `#fff3bf` | `#e67700` |
| Warning / error | `#ffe3e3` | `#c92a2a` |
| External / optional / neutral | `#f8f9fa` | `#868e96` |

```mermaid
graph TD
    A[Start] --> D{Decision?}
    D -->|Yes| C[Do it]
    D -->|No| E[Skip]

    style A fill:#d3f9d8,stroke:#2f9e44,stroke-width:2px
    style D fill:#fff4e6,stroke:#e67700,stroke-width:2px
    style C fill:#c5f6fa,stroke:#0c8599,stroke-width:2px
    style E fill:#f8f9fa,stroke:#868e96,stroke-width:1px
```

---

## Common Patterns

### Swimlane
```mermaid
graph TB
    subgraph user["User"]
        A[Request] --> B[Wait]
    end
    subgraph system["System"]
        C[Process] --> D[Respond]
    end
    B --> C
```

### Feedback Loop
```mermaid
graph TB
    A[Input] --> B[Process]
    B --> C[Output]
    C -.->|Feedback| A
```

### Hub and Spoke
```mermaid
graph TB
    Hub[Central]
    A[Source 1] --> Hub
    B[Source 2] --> Hub
    Hub --> Out[Result]
```

### Comparison
```mermaid
graph TB
    T[Comparison]
    subgraph left["Option A"]
        A1[Feature 1]
        A2[Feature 2]
    end
    subgraph right["Option B"]
        B1[Feature 1]
        B2[Feature 2]
    end
    T --> left
    T --> right
```

---

## Quality Checklist

Before finalizing any diagram:

- [ ] No `number. space` patterns in node text
- [ ] All subgraphs with spaces use `id["Display Name"]` format
- [ ] All node references use IDs, not display text
- [ ] All arrows use valid syntax (`-->`, `-.->`, `==>`)
- [ ] Direction explicitly set (`graph TB` / `graph LR`)
- [ ] No unescaped `"` or `()` in node text
- [ ] Style declarations use valid hex colors
- [ ] No emoji in node text — use color coding or text labels instead
- [ ] Diagram argues/shows a relationship, not just labels boxes
