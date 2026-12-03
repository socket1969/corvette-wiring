# 1969 Corvette wiring diagram: clean redraw of the 4-page color diagram

A standalone set built only from the 4-page color diagram dated 22Apr2025. It is separate from the `1969` folder, which was built from the black-and-white factory-style sheet.

| File | What it is |
|---|---|
| `1969-color-diagram-redraw.pdf` / `.svg` | The four pages joined into one sheet and redrawn: wires, typed labels with gauge, simplified symbols. |
| `1969-color-diagram-Interactive tracer.html` | Download and open in a browser. Click a wire to light up its trace. |
| `circuits/` | 16 PDFs, one circuit per file. |
| `data/1969-color-diagram-netlist.csv` | 313 rows: gauge and color code, both ends, confidence. |

## Read before relying on it

- First-pass work. It has not been reviewed line by line and was not checked tile by tile against the source.
- Wire colors were read from the drawn line colors; gauge and code labels were read by OCR.
- Wire ends are named by the nearest printed text, so some end names are wrong or missing. 71 rows are Certain, 193 Inferred, 49 Unclear.
- Not drawn: diagonal leads, the dashed RPO option lines, short wires, and wiring inside components.
- The orange outline of the engine block in the source was picked up as orange wires around "DIST / ENG". Those are not wires.
- Component symbols are plain outlined boxes. Some source text was misread by OCR.
- The grouping into circuits is a proposal; 34 traces are not assigned.
