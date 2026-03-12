# CLAUDE.md — The Open Brand

## Project Overview

The Open Brand is a framework for clearly and properly defining a brand. It helps open source projects, companies, and people develop brand definitions that can be used properly, developed quickly, and referenced consistently. This is a **documentation and asset repository** — not a software project.

For a real-world example, see [The Markdown Mark](http://github.com/dcurtis/markdown-mark).

## Repository Structure

```
open-brand/
├── CLAUDE.md        # This file — AI assistant guidance
├── README.md        # Main project documentation and brand template
├── LICENSE          # License file (template — choose appropriate license)
├── png/             # Pixel-fitted PNG images at standard sizes
│   └── README.md    # PNG format conventions
├── psd/             # Photoshop vector source files
│   └── README.md    # PSD format conventions
├── spec/            # Brand specification documents
│   └── README.md    # Specification conventions
└── svg/             # SVG vector definitions
    └── README.md    # SVG format conventions
```

## Asset Directories

### `spec/` — Brand Specifications
- Contains a single vectorized specification image defining visual requirements
- Uses a base unit **X** (the most important visual anchor's size) to define all relationships
- Color coding for measurements:
  - Green (`#84c82c`) — distances equal to X
  - Red (`#e66666`) — distances less than X
  - Brown (`#c8802c`) — distances more than X
- All typography must be converted to shapes (no raw software-controlled type)

### `png/` — Usable PNG Images
- Pixel-fitted PNGs at standard widths: 30px, 40px, 50px, 65px, 200px, 1664px
- Multiple color variants as needed
- Prevents improper resizing by non-designers

### `psd/` — Photoshop Source
- Single PSD document with vector shapes for every PNG size
- Includes a vector shape matching the specification document
- Primary source format for broad compatibility

### `svg/` — SVG Vector Definitions
- SVG files with default size ~200px width (matching PNG size E)
- Open, universal vector format for source control compatibility

## Key Conventions

- **Directory naming**: Lowercase, short, plural nouns (`png`, `psd`, `spec`, `svg`)
- **Each directory has its own README.md** explaining format requirements
- **README.md (root)** serves as both project documentation and a fill-in-the-blank brand template with bracketed placeholders like `[ description ]`
- **No build system, dependencies, tests, CI/CD, or linting** — this is a pure documentation/asset repo
- **Markdown** is used for all documentation

## Development Workflow

There is no build or test process. Changes typically involve:

1. Editing Markdown documentation (README files)
2. Adding or updating brand assets (PNG, PSD, SVG, spec images)
3. Committing with clear, descriptive messages

## When Making Changes

- Preserve the template structure in README.md — bracketed placeholders are intentional
- Keep documentation concise and accessible to non-designers
- Follow existing color coding conventions for specification documents
- Ensure PNG sizes follow the standard set (30, 40, 50, 65, 200, 1664 px wide)
- SVG default width should be ~200px
- Do not add unnecessary tooling or infrastructure — simplicity is a feature
