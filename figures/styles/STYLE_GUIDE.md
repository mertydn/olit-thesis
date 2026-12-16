# Thesis Diagram Style Guide

This guide documents the visual conventions used for the SVG diagrams in `figures/` so that whenever a Mermaid source in `figures/mermaid/` is updated, a human or AI agent can regenerate a matching SVG consistently.

## Source-to-SVG Mapping

| Figure | Mermaid Source | Rendered SVG |
| :--- | :--- | :--- |
| Figure 3.1 | `figures/mermaid/arch_ecosystem.mmd` | `figures/arch_ecosystem.svg` |
| Figure 3.2 | `figures/mermaid/olit_browser_runtime.mmd` | `figures/olit_browser_runtime.svg` |
| Figure 3.4 | `figures/mermaid/session_lifecycle.mmd` | `figures/session_lifecycle.svg` |
| Figure 3.3 | *(Geometry-native triangle)* | `figures/viz_structure_spectrum.svg` |

## Reusable CSS Tokens

The exact colors, typography, radii, and stroke widths are defined in [`diagram-theme.css`](diagram-theme.css). Because standalone SVGs rendered in GitHub Markdown cannot reliably load external `.css` files via `<link>`, inline the needed classes from `diagram-theme.css` inside each SVG's `<defs><style>` block.

## Visual & Layout Rules

1. **Canvas & Header**
   - Solid white background (`#ffffff`, `rx="10"`).
   - Centered title (`22px`, bold, `#0f172a`) and one-line muted subtitle (`13px`, `#64748b`).
   - Generous outer margins (`44px` left/right, `24–30px` bottom).

2. **Color Semantics**
   - **Deep Navy (`#163354`):** Primary anchor components (`Galaxy Server`, `Orbit Agent Core`, `Agent Engine`, `Tier 1`).
   - **Slate Blue (`#285882`):** Platform & core service layers (`Galaxy Visualizations`, `@galaxyproject/galaxy-ops`, `save_visualization`, `Tier 2`).
   - **Medium Blue (`#468fb3`):** Supporting / browser-side modules (`vega_dataset`, `Pyodide Wasm`, `OPFS SQLite`, `Skills Router`, `Tier 3`).
   - **Teal (`#2d7a78` on `#eef6f6` surface):** Active runtime environments (`Orbit Runtime`, `Olit Runtime`, decision-positive branch).
   - **Neutral Slate (`#334155` / `#64748b` on `#f8fafc` surface):** Supporting ecosystems (`Skills`, `Evaluation Harness`).

3. **Clean Layered Routing**
   - Arrange architecture diagrams in clear horizontal layers (top-to-bottom) rather than dense meshes.
   - Use strictly orthogonal (`90°`) paths routed through open gutters between layers.
   - Never route connectors behind or through unrelated node cards; check SVG paint order (z-order) so foreground arrows are never occluded by layer backgrounds.
   - Place short edge labels on white pill backgrounds (`fill="#ffffff"`, `rx="4"`) centered over the connector.

4. **Arrowheads & Compatibility**
   - Draw explicit `<polygon>` triangles for arrowheads instead of relying on `<marker orient="auto">`, which renders inconsistently across SVG rasterizers (`rsvg-convert`, browsers, PDF exporters).
   - Avoid HTML tags inside SVG `<text>` elements; use separate `<text>` lines for multi-line labels.

5. **Verification Workflow**
   - After editing a `.mmd` source and regenerating its `.svg`, render a quick preview (e.g., `rsvg-convert -w 1600 figure.svg -o /tmp/preview.png`) and visually check for text clipping, label overlap, or occluded arrows before committing.
