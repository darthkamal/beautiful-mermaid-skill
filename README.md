# Beautiful Mermaid — Claude Skill

A Claude skill that enables generating beautiful Mermaid diagrams as themed SVG output or ASCII/Unicode terminal art using the [beautiful-mermaid](https://github.com/lukilabs/beautiful-mermaid) library.

---

## What It Does

This skill gives Claude deep knowledge of the beautiful-mermaid API, diagram syntax, theming system, and integration patterns. When active, Claude can:

- Generate flowcharts, state diagrams, sequence diagrams, class diagrams, ER diagrams, and XY charts
- Apply any of 15 curated themes (dark and light) or custom colors
- Produce ASCII/Unicode terminal art for plain-text contexts
- Render diagrams to SVG files for Obsidian vault embedding
- Extract colors from Shiki/VS Code themes to match code highlighting
- Advise on live theme switching using CSS custom properties

### Trigger examples

- *"Create a flowchart showing the user authentication flow"*
- *"Generate a state diagram for an order lifecycle"*
- *"Render this Mermaid diagram with the Catppuccin Mocha theme"*
- *"Show me an ER diagram for a blog schema"*
- *"Make a sequence diagram as ASCII art for my README"*
- *"How do I use beautiful-mermaid with Shiki in my Next.js app?"*

---

## Installation

### Method 1 — Install the `.skill` file (recommended)

If your Claude environment supports `.skill` file installation:

1. Download `beautiful-mermaid.skill`
2. Install it through your Claude skill manager

### Method 2 — Copy the directory

Clone or download this repository and copy the `skill/` directory (containing `SKILL.md` and `references/`) into your Claude skills directory:

```
your-skills-directory/
└── beautiful-mermaid/
    ├── SKILL.md
    └── references/
        ├── api-reference.md
        ├── diagram-syntax.md
        └── themes.md
```

The exact skills directory location depends on your Claude environment. In Claude Code, skills are typically stored at `~/.claude/plugins/marketplaces/anthropic-agent-skills/skills/`.

### Method 3 — Claude Code (CLI)

```bash
# Copy to your Claude Code skills directory
cp -r skill/ ~/.claude/plugins/marketplaces/anthropic-agent-skills/skills/beautiful-mermaid/
```

---

## File Structure

```
skill/
├── SKILL.md                      ← Skill definition and quick-start guide
├── beautiful-mermaid.skill       ← Packaged .skill file for distribution
└── references/
    ├── api-reference.md          ← Complete API: RenderOptions, AsciiRenderOptions, DiagramColors
    ├── diagram-syntax.md         ← Full syntax examples for all 6 diagram types
    └── themes.md                 ← All 15 built-in themes with color values and usage
```

`SKILL.md` is the entry point. The reference files are loaded on demand as Claude determines they are needed — only relevant documentation enters context for a given task.

---

## Customization

The skill source files are plain Markdown — edit them to add your own:
- Custom color palettes to `references/themes.md`
- Project-specific diagram patterns to `references/diagram-syntax.md`
- Additional API notes to `references/api-reference.md`

After editing, repackage with the skill creator tooling if you need a new `.skill` distribution file.

---

## Requirements

- [beautiful-mermaid](https://www.npmjs.com/package/beautiful-mermaid) v1.x installed in your project (`npm install beautiful-mermaid`)
- A Claude environment that supports skills (Claude Code, or any environment with skill loading)

---

## Credits

Skill built on top of [beautiful-mermaid](https://github.com/lukilabs/beautiful-mermaid) by Craft Docs.
