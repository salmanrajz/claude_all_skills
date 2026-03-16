# Claude Skills Collection

The official collection of skills for [Claude](https://claude.ai) by Anthropic. Skills are structured instruction sets that enhance Claude's capabilities for specific tasks — from generating art to building MCP servers to crafting polished documents.

## What Are Skills?

Skills are modular packages containing instructions, templates, scripts, and reference materials that Claude can use to perform specialized tasks at a higher level of quality. Each skill lives in its own directory with a `SKILL.md` file that defines when and how it should be used.

## Skills

### 🎨 Creative & Design

| Skill | Description |
|-------|-------------|
| [algorithmic-art](./algorithmic-art) | Generative art using p5.js with seeded randomness, interactive parameter exploration, and algorithmic philosophies expressed through code |
| [canvas-design](./canvas-design) | Museum-quality static visual art in PNG/PDF using design philosophy — posters, artwork, and visual compositions with bundled fonts |
| [frontend-design](./frontend-design) | Production-grade frontend interfaces with distinctive aesthetics that avoid generic AI look-and-feel |
| [slack-gif-creator](./slack-gif-creator) | Animated GIFs optimized for Slack with PIL-based drawing, easing functions, and validation utilities |

### 📄 Documents & Office

| Skill | Description |
|-------|-------------|
| [docx](./docx) | Create, read, edit, and manipulate Word documents (.docx) with tracked changes, comments, and professional formatting |
| [pdf](./pdf) | Full PDF processing — read, merge, split, rotate, watermark, create, fill forms, encrypt, OCR scanned documents |
| [pptx](./pptx) | PowerPoint creation and editing with design-forward slide decks, visual QA pipeline, and template support |
| [xlsx](./xlsx) | Spreadsheet operations — create, edit, analyze Excel files with formulas, formatting, charts, and financial modeling standards |

### 🎨 Styling & Branding

| Skill | Description |
|-------|-------------|
| [brand-guidelines](./brand-guidelines) | Anthropic's official brand colors, typography (Poppins/Lora), and visual identity for consistent styling |
| [theme-factory](./theme-factory) | 10 curated professional themes (color palettes + font pairings) applicable to slides, docs, HTML, and more — or generate custom themes |

### 🛠 Developer Tools

| Skill | Description |
|-------|-------------|
| [mcp-builder](./mcp-builder) | End-to-end guide for building MCP (Model Context Protocol) servers in TypeScript or Python, including evaluation creation |
| [skill-creator](./skill-creator) | Meta-skill for creating, testing, benchmarking, and optimizing other skills with an iterative eval-driven workflow |
| [web-artifacts-builder](./web-artifacts-builder) | Build complex React + Tailwind + shadcn/ui artifacts that bundle into a single HTML file for claude.ai |

### ✍️ Writing & Communication

| Skill | Description |
|-------|-------------|
| [doc-coauthoring](./doc-coauthoring) | Structured 3-stage workflow for co-authoring documentation: context gathering → refinement → reader testing |
| [internal-comms](./internal-comms) | Templates and guidelines for internal communications — 3P updates, newsletters, FAQs, status reports, incident reports |

### 📚 Knowledge

| Skill | Description |
|-------|-------------|
| [product-self-knowledge](./product-self-knowledge) | Accurate, up-to-date information about Anthropic products (Claude API, Claude Code, Claude.ai) with proper doc routing |


## Getting Started

### Using Skills with Claude

Skills are designed to be used with Claude's skill system. Each skill directory can be installed and will automatically activate when Claude detects a relevant task.

### Directory Structure

Each skill follows this structure:

```
skill-name/
├── SKILL.md          # Core instructions and trigger conditions (required)
├── LICENSE.txt        # License terms
├── scripts/           # Executable helper scripts (optional)
├── references/        # Documentation loaded on demand (optional)
├── templates/         # Output templates and starting points (optional)
└── assets/            # Fonts, images, and other static files (optional)
```

## Licensing

Skills in this collection use different licenses. Check each skill's `LICENSE.txt` for complete terms:

- Most skills use the **Apache License 2.0**
- Some skills (docx, pdf, pptx, xlsx) use a **Proprietary** license

## Contributing

Contributions are welcome. When adding or modifying skills:

1. Follow the existing directory structure convention
2. Include a `SKILL.md` with proper YAML frontmatter (`name`, `description`, `license`)
3. Keep `SKILL.md` under 500 lines — use reference files for extended documentation
4. Include a `LICENSE.txt` in your skill directory
5. Test your skill with realistic prompts before submitting
