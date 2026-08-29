# Industrialist DAG — Agent Guide

## Project Overview
Factory production calculator/simulator for the game "Industrialist". Single-page vanilla JS app with two DAG views: Text Tree and Graphic DAG (dagre layout).

## Run / Develop
- **No build step**. Open `index.html` directly in a browser.
- Requires internet for `dagre` CDN (`https://cdnjs.cloudflare.com/ajax/libs/dagre/0.8.5/dagre.min.js`).
- Data persists in `localStorage` key `factoryRecipes`.

## Key Entry Points (script.js)
- `calculateAll(rerollColors)` — main simulation entry (called from "Run Simulation" button)
- `runLogic(target, qty, time)` — core solver, returns `{treeData, flowTotals, totalPwr, totalCost, sharedItems, byproductSupplied, byproductSource}`
- `renderGraphDAG(container, graphData, isAdvanced)` — Graphic DAG renderer (orthogonal routing, corridor lanes)
- `renderNode(...)` — Text Tree recursive renderer
- `displayRecipes()` — sidebar recipe list render
- `addRecipe() / editRecipe(id) / toggleRecipeDisabled(id) / deleteRecipe(id)` — recipe CRUD

## Architecture Notes
- **Two views**: Text Tree (`#machineList`) and Graphic DAG (`#machineGraph` via SVG). Toggle via `setDagView('text'|'graphic')`.
- **Graph layout**: dagre (rankdir=LR). Nodes assigned fixed ranks via topological depth (BFS from roots).
- **Edge routing**: Custom orthogonal (H-V-H) with three separation layers:
  1. Per-target connection index (distributes arrow entry points on left face)
  2. Horizontal corridor lanes by (sourceRank, targetRank) — separates mid-segments
  3. Vertical corridor lanes by X-band — separates long vertical segments
  4. Long-span edges (>2 ranks) get extra horizontal spread
- **Back navigation**: Click recycled-item links (♻) to jump to source machine; back arrows (↶) return. History in `navigationHistory[]`, breadcrumb in `#navBreadcrumb`. Escape key pops history.
- **Recipes**: `{id, name, inputs, outputs, origTime, power, cost, rawIn, rawOut, isVariableTime, disabled}`. Inputs/outputs are rate maps (per-second).

## Data Format (Import/Export)
- Native: `{ recipes: [...] }`
- Flat "Recipes.json" format (auto-detected): array of `{ "<output>": { "<rate>": { Machine, Inputs, InputAmounts, Outputs, OutputAmounts, Time, MF } } }`. Duplicates per output merged on import.

## Common Tasks
- **Add recipe**: Fill sidebar form → "Save Recipe"
- **Edit recipe**: Click ✏️ on recipe row → form populates → "Update Machine"
- **Disable machine**: Click 🔌/⏻ on recipe row (excluded from solver)
- **Run sim**: Set Target Item, Quantity, Over Time → "Run Simulation"
- **Advanced view**: Toggle checkbox → shows rates (items/sec) instead of names
- **Export/Import**: Buttons in sidebar footer (JSON)
- **Zoom/pan Graphic DAG**: Mouse drag to pan, scroll to zoom, +/-/Fit buttons

## CSS Variables (style.css)
```
--bg: #1f2222        --card: #282828        --card-dark: #202020
--text: #ede4bd      --grey: #ede4bd2f      --accent: #b16f09
--success: #698114   --danger: #b93220      --edit: #5286b9
--secondary: #986073 --sidebar-width: 340px
```

## Gotchas
- No offline dagre — graphic view fails without network (shows error message, use Text Tree).
- Variable-time recipes (`origTime === -1` or `isVariableTime`) have zero rates until edited with a real time.
- Shared items (consumed by 2+ parents) get color-coded badges (⑂) and corridor grouping.
- Back arrows render in a dedicated layer 30px above topmost node — zero overlap with main edges.