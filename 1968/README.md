# 1968 Corvette main wiring diagram: color redraw

A color redraw of a two-page black-and-white reproduction of the 1968 Chevrolet Corvette main wiring diagram, with the wire list it was built from.

## Files

| File | What it is |
|---|---|
| `1968-wiring-diagram-color.pdf` | Full sheet, vector, searchable text. Page 1 (rear and interior) on the left, page 2 (front and engine bay) on the right. |
| `circuits/` | 17 PDFs named `1968-circuit-NN-name.pdf`, one circuit per file, other circuits shown faint. |
| `index.html` | Interactive tracer. Open it in a browser and click a wire to light up its whole trace. |
| `1968-wiring-diagram-color.svg` | Source of the full sheet. |
| `data/1968-netlist.csv` | 290 rows, one per wire segment or connector pair, with color, both ends and a confidence level. |
| `data/1968-cross-page-joins.csv` | The 40 conductors that cross from page 1 to page 2. |
| `data/1968-components.csv`, `data/1968-terminals.csv`, `data/1968-color-legend.csv` | Inventory of the original sheet. |
| `docs/1968-review-notes.md` | Unclear and Inferred rows, suspected errors in the reproduction, wires with no color label. |
| `docs/1968-verification-report.md` | How the drawing was checked against the netlist, and what was not checked. |

## Read before relying on it

- Wire routes and colors were checked by program against the netlist (250 rows verified, 1 known mismatch: spark plug lead 3).
- The drawing was not compared tile by tile against the original scan.
- Component symbols are simplified outlines, not the original artwork.
- The grouping into 17 circuits is a proposal, not something printed on the original.
- Rows marked Inferred or Unclear carry an orange "?" on the drawing. Check them against the car or a factory manual before acting on them.
