---
description: Mermaid syntax rules, error prevention, node types, arrow types, styling, and troubleshooting for beautiful-mermaid
---

# Mermaid Syntax Rules

## Table of Contents
1. [Critical Error Prevention](#critical-error-prevention)
2. [Node Syntax](#node-syntax)
3. [Subgraph Syntax](#subgraph-syntax)
4. [Arrow and Connection Types](#arrow-and-connection-types)
5. [Styling and Colors](#styling-and-colors)
6. [Layout and Direction](#layout-and-direction)
7. [Advanced Patterns](#advanced-patterns)
8. [Troubleshooting](#troubleshooting)

---

## Critical Error Prevention

### List Syntax Conflict (Most Common Error)

**Problem:** Mermaid parser interprets `number. space` as ordered list syntax.

**Error:** `Parse error: Unsupported markdown: list`

```
❌ [1. Perception]    → triggers parse error
✅ [1.Perception]     → remove space after period
✅ [① Perception]     → circled numbers: ① ② ③ ④ ⑤ ⑥ ⑦ ⑧ ⑨ ⑩
✅ [(1) Perception]   → parentheses
✅ [Step 1: Perception]
```

### Subgraph Naming

```
❌ subgraph AI Agent Core      → space in name without quotes
✅ subgraph agent["AI Agent Core"]
✅ subgraph agent              → simple ID, no spaces

# Reference by ID, never by display name
❌ Title --> AI Agent Core
✅ Title --> agent
```

### Special Characters in Node Text

```
✅ ["Text with spaces"]          → quote text with spaces
✅ Use 『』 instead of "quotes"
✅ Use 「」 instead of (parentheses)
✅ <br/> for line breaks in circle nodes only: ((Text<br/>Break))
```

### Node ID vs Display Text

Always reference nodes by ID, never by the display text inside brackets:

```
A[Display Text A]
B["Display Text B"]

✅ A --> B
❌ Display Text A --> Display Text B
```

---

## Node Syntax

```mermaid
A[Rectangle]          # default
B(Rounded)            # rounded corners
C([Stadium])          # stadium
D((Circle))           # circle
E>Right Arrow]        # asymmetric
F{Decision?}          # diamond / rhombus
G{{Hexagon}}
H[/Parallelogram/]
I[(Database)]
J[/Trapezoid\]
```

**Text rules:**
- Keep node text under 50 characters
- `<br/>` only works inside circle nodes `((...))`
- Hyphens and colons are generally safe

---

## Subgraph Syntax

```mermaid
graph TB
    subgraph id["Display Name"]
        direction TB
        A --> B
    end

    subgraph horiz["Horizontal"]
        direction LR
        C --> D
    end

    # Nested subgraphs: max 2 levels for readability
    subgraph outer["Outer"]
        subgraph inner["Inner"]
            E --> F
        end
    end
```

Connect subgraphs via their **nodes**, not the subgraph ID (use `g1 -.-> g2` only for layout hints):

```mermaid
A --> B   # preferred: connect individual nodes across subgraphs
g1 -.-> g2   # ok for layout, creates invisible link
```

---

## Arrow and Connection Types

```mermaid
A --> B          # solid arrow
A -.-> B         # dashed arrow (optional paths, async, weak links)
A ==> B          # thick arrow (emphasis)
A ~~~ B          # invisible link (layout only)
A <--> B         # bidirectional solid
A <-.-> B        # bidirectional dashed

# Labels
A -->|Label| B
A -.->|Optional| B

# Multi-target
A --> B & C & D
A & B --> C
A --> B --> C --> D   # chaining
```

---

## Styling and Colors

```mermaid
style NodeID fill:#color,stroke:#color,stroke-width:2px,color:#textcolor

# Multiple nodes same style
style A,B,C fill:#d3f9d8,stroke:#2f9e44,stroke-width:2px
```

### Semantic Color Palette

| Semantic Role | Fill | Stroke |
|---------------|------|--------|
| Start / input | `#d3f9d8` | `#2f9e44` |
| End / output | `#c5f6fa` | `#0c8599` |
| Decision | `#fff4e6` | `#e67700` |
| Process / action | `#e5dbff` | `#5f3dc4` |
| Storage / data | `#c5f6fa` | `#0c8599` |
| Warning / error | `#ffe3e3` | `#c92a2a` |
| External / optional | `#f8f9fa` | `#868e96` |
| Emphasis | `#ffe3e3` | `#c92a2a` (thicker stroke) |

---

## Layout and Direction

```mermaid
graph TB   # top → bottom (vertical, default)
graph BT   # bottom → top
graph LR   # left → right (horizontal)
graph RL   # right → left
graph TD   # same as TB
```

**Tips:**
- TB/BT: sequential processes, hierarchies
- LR/RL: timelines, wide displays
- Mix directions per subgraph with `direction LR` inside

---

## Advanced Patterns

### Swimlane (Grouping by Actor/Phase)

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
    A[Start] --> B[Process]
    B --> C[Output]
    C -.->|Feedback| A

    style A fill:#d3f9d8,stroke:#2f9e44,stroke-width:2px
    style B fill:#e5dbff,stroke:#5f3dc4,stroke-width:2px
    style C fill:#c5f6fa,stroke:#0c8599,stroke-width:2px
```

### Hub and Spoke

```mermaid
graph TB
    Hub[Central Hub]
    A[Spoke 1] --> Hub
    B[Spoke 2] --> Hub
    C[Spoke 3] --> Hub
    Hub --> Out[Output]
```

### Decision Tree

```mermaid
graph TB
    S[Start] --> D{Decision?}
    D -->|Option A| A[Path A]
    D -->|Option B| B[Path B]
    A --> End[End]
    B --> End

    style D fill:#fff4e6,stroke:#e67700,stroke-width:2px
```

### Comparison Layout

```mermaid
graph TB
    T[Comparison Title]
    subgraph left["System A"]
        A1[Feature 1]
        A2[Feature 2]
    end
    subgraph right["System B"]
        B1[Feature 1]
        B2[Feature 2]
    end
    T --> left
    T --> right
```

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `Unsupported markdown: list` | `number. space` in node text | Remove space or use ①, (1), Step 1: |
| `Expecting 'SEMI', 'NEWLINE', 'EOF'` | Subgraph with spaces not quoted, or display-text node reference | Use `subgraph id["Name"]`; reference by ID |
| `unexpected character` | Unescaped `"` or `()` in node text | Replace with `『』` or `「」` |
| Diagram renders wrong layout | Direction not set | Add `graph LR` / `graph TB` explicitly |
| Nodes referenced before definition | Defining nodes mid-flow | Define all nodes first, then connections |

### Platform Notes

| Platform | Notes |
|----------|-------|
| **beautiful-mermaid** | Uses bundled Mermaid parser; supports all standard syntax |
| **Obsidian** | Older bundled Mermaid; stricter parsing; `<br/>` only in `((...))` |
| **GitHub** | Good support; may differ slightly from Obsidian |
| **Mermaid Live Editor** | Most up-to-date; best for testing new syntax |

### Quick Reference

```
Safe numbering:    1.Text   ①Text   (1)Text   Step 1: Text
Safe subgraph:     subgraph id["Name"]
Safe node ref:     NodeID --> OtherID
Safe chars:        『』for quotes, 「」for parens
```
