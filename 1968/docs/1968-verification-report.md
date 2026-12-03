# 1968 Corvette color redraw: Stage 4 verification report

Drawing: one 48 x 30 in vector sheet, page 1 on the left and page 2 on the right. Netlist: revision 2, 290 rows.

## 1. Netlist rows against the drawing

A program took both ends of each netlist row, found the drawn wire at each end, and checked that the two ends are on the same drawn wire and that the drawn color matches the row.

| Result | Rows |
|---|---|
| Verified (both ends on one drawn wire, color and base stripe color match) | 246 |
| Connector mating rows (no wire is drawn across a connector, same as the original) | 33 |
| Battery cable rows, drawn by hand from the row (A135, B045) | 2 |
| Not checkable by program, one end has no position (A022, A025, A026, B023, B082, B109, B110, B111) | 8 |
| Mismatch | 1 |

So 246 of 257 wire rows verified, 248 counting the battery cable.

**The one mismatch:** B118, distributor cap tower 3 to spark plug 3. The lead is drawn in two pieces with a gap where it crosses the BREAKER outline. It was already an Unclear row.

**The 8 unchecked rows** are drawn; the program just had no coordinate for one end. I did not check them by eye.

## 2. Cross-page joins

All 39 numbered joins are drawn as continuous lines and each is tagged J01 to J39 at the seam.

- 37 have the same color on both sides.
- J21: BLACK on the page 1 side, "no label" (gray dashed) on the page 2 side, as recorded in the netlist.
- J38: BLACK on the page 1 side, BLK-WHT (white tracer) on the page 2 side, as recorded in the netlist.
- J14: gray dashed on both sides (no label on either page).
- J40, the battery cable, is drawn as a heavy gray dashed line.

## 3. Drawing against the original scans

This comparison was NOT done tile by tile. I looked at one overview and one enlarged quarter of the sheet. Known differences from the original:

- **Symbols are simplified.** Lamps are circles, grounds are the bar symbol, and switches, gauges, connectors, the fuse block, relay, regulator, alternator, distributor, coil and starter are plain outlines at the original positions. The original's detailed symbol artwork is not reproduced.
- **Some lamp circles on the left edge of page 1 sit a little off their wire rows.**
- **Component names** are the names from the component list, placed near each component, not at the exact original text position. A few overlap wires or each other (for example BEAM SEL. SW. and the rear body connector names).
- **Color labels:** every label found on the original is placed at its original position in bold. Small gray repeat labels are added along long runs. They are not guaranteed at both ends of every short wire.
- **Short label-leader stubs** from the tracing remain on a few wires as tiny spurs.
- **Harness trunks:** the original shows wires as separate parallel lines, so no gray trunk bands were drawn.
- **Wire IDs** are placed at each row's first listed end. Where several rows share a splice the IDs stack. One row could not be placed and is listed in the legend panel.
- **Fine diagonal lead-ins** at connectors and splices are drawn as straight links between the traced ends, so their angle differs from the original.

## 4. File checks

- PDF page size 3456 x 2160 pt (48 x 30 in), one page.
- Embedded raster images: 0.
- Text is real text: searching the PDF text finds "TAN" and "HORN RELAY".
