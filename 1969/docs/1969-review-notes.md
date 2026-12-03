# 1969 Corvette wiring diagram, pages 1-2: Stage 1 and 2 review notes (revision 3)

Wire list: 293 rows covering 182 traced wires. 129 Certain, 137 Inferred, 27 Unclear.

Coordinates are scan pixels at 300 dpi on that page (x from the left, y from the top).

## Self-review done in revision 2

I looked at every label on the 14 wires that had conflicting colours (60 labels), with the wire each was tied to marked. Seven of the 14 are resolved:

- Labels misread by OCR and corrected by eye: two LT. GREEN read as DK GREEN, one BLACK read as TAN, one ORANGE read as TAN, one BLK-WHT read as WHT, one PINK-DK. BLUE-BLACK read as PINK.
- Labels tied to the wire above them instead of the wire their leader points at: the rule that allowed this is removed.
- False joints removed: a pink wire crossing a white one at (1365,1617) on page 1; a stack of label leader marks traced as a vertical at x=1118 on page 1; a tan vertical crossing a black wire at (2003,1014) on page 1; the yellow/black corner at (516,856) on page 2.
- The joint I asked you about at (852,618) on page 2 is not a connection. The vertical there turns into the PINK-DK BL-BLK wire only; the WHT-RED-BLK wire starts from a different pin.
- The fuse block interior is now treated as a component, as on the 1968, so wires end at its edge and are not joined through it.

## Use of the colour diagram in revision 3

The black-and-white sheet stays the source of truth. The 4-page colour diagram was used only to fill gaps and break ties, and every row it touched says so in its Notes.

- Colours filled in from it: the battery cable (BLACK, 2 gauge), the parking brake warning light feed across J06 (TAN), the heater switch to resistor wire across J40 (ORANGE), and the tail and license lamp feeds (BROWN). The last three BROWN rows were matched by function, not line for line.
- The three heavy feed wires that change colour are kept as printed. The colour diagram shows fusible links at the horn relay, which fits.
- One disagreement: the black-and-white trace joins the BLK-WHT ammeter wire to the ground star; the colour diagram shows them separate. Kept as traced and flagged.
- 14 unlabeled wires are spark plug leads or wiring inside the distributor, coil and starter drawings. Neither diagram labels them.
- Gauge is filled in only for the wires looked up above. I did not match every wire to the colour diagram.

## How this list differs from the 1968 one

- Wire ends are named by the nearest printed component name (OCR) or by a region for the connector blocks, fuse block, light switch and wiper motor connector. They are not named terminal by terminal.
- Most colour labels were read by OCR; about 60 were read or corrected by eye.
- The "Trace" column gives the traced wire each row belongs to. Rows sharing a trace are ends of one spliced wire.

## Not checked

- The sheet has not been gone over tile by tile. Joints the program did not flag were not looked at.
- Which bulkhead cavity mates with which. I am assuming the mirror-image rule from the 1968.
- Pages 3 to 6.

## Page join

43 wires cross from page 1 to page 2, every one paired, and no pair has different labels on its two sides.
- J01 (page 1 y305 / page 2 y300): page 1 "(none)", page 2 "(none)". No label read on either side.
- J06 (page 1 y437 / page 2 y434): page 1 "(none)", page 2 "(none)". No label read on either side.
- J12 (page 1 y671 / page 2 y670): page 1 "(none)", page 2 "RED-WHT". No label read on one or both sides.
- J33 (page 1 y2039 / page 2 y2039): page 1 "(none)", page 2 "PINK". No label read on one or both sides.
- J40 (page 1 y2433 / page 2 y2431): page 1 "(none)", page 2 "(none)". No label read on either side.

## Wires that still carry more than one colour label

- Trace p1:23 (9 ends, rows A012 to A020): BLACK x4, BLK-WHT x1. Black ground star joined to the BLK-WHT wire that leaves at the page edge, through a vertical at x=1839 (y962 to y1646). I could not tell whether that joint is real.
- Trace p1:39 (3 ends, rows A062 to A064): ORANGE x2, BLK-ORANGE x1. ORANGE wire joined to a BLK-ORANGE wire near the rear courtesy light at about (555,1375). The joint looks like a real splice on the scan, so this may be as printed.
- Trace p2:20 (14 ends, rows B010 to B023): BLACK x9, DK GREEN x1. Black ground star with nine BLACK labels and one DK GREEN. The DK GREEN label is probably tied to the wrong wire.
- Trace p2:44 (1 ends, rows B056 to B056): WHT-RED-BLK x1, WHT x1. The second label is a partly read "WHT-..." label, probably the same WHT-RED-BLK.

## Wires with no colour label read

- Trace p1:93: HEATER SWITCH (1766,2383) to unnamed end (1846,2572)
- Trace p1:103: MARKER LIGHT (159,2978) to DOOR AJAR SWITCH (419,2978)
- Trace p2:50: unnamed end (1627,705) to unnamed end (1627,862)
- Trace p2:81: LIMIT SWITCH (1387,1253) to LIMIT SWITCH (1474,1192)
- Trace p2:87: FUSE BLOCK (880,1302) to FUSE BLOCK (880,1464)
- Trace p2:94: FUSE BLOCK (612,1485) to BACKUP LIGHT WITCH (705,1929)
- Trace p2:102: CONDENSER (1195,2095) to TEMP GAUGE (1483,1803)
- Trace p2:103: TEMP GAUGE (1285,1804) to CONDENSER (1285,2010)
- Trace p2:104: CONDENSER (1322,2096) to BREAKER (1589,1808)
- Trace p2:106: TEMP GAUGE (1381,1835) to CONDENSER (1224,2016)
- Trace p2:110: CONDENSER (1199,2041) to CONDENSER (1376,2353)
- Trace p2:111: CONDENSER (1319,2042) to CONDENSER (1588,2355)
- Trace p2:112: BREAKER (1617,2046) to S32 splice | CONDENSER (1564,2125) to S32 splice ...
- Trace p2:117: CONDENSER (1210,2112) to COIL (1210,2478)
- Trace p2:119: CONDENSER (1257,2341) to CONDENSER (1305,2130)
- Trace p2:120: CONDENSER (1239,2141) to CONDENSER (1482,2352)
- Trace p2:121: COIL (1271,2407) to CONDENSER (1539,2180)
- Trace p2:122: HIGH BEAM (2005,2284) to HIGH BEAM (1996,2476)
- Trace p2:124: HIGH BEAM (2005,2356) to LOW BEAM (2005,2576)
- Trace p2:127: COIL (1157,2418) to STARTER SOLE NOID (1232,2861)
- Trace p2:129: COIL (1250,2520) to COIL (1178,2552)
- Trace p2:130: BLOWER MOTOR (778,2683) to STARTER (1519,2683)
- Trace p2:132: STARTER (1585,2819) to S34 splice | STARTER (1488,2871) to S34 splice ...

## Unclear rows

- A019 BLACK: unnamed end (1281,2678) to S03 splice (star at 1307,1652)
- A058 LT GREEN: unnamed end (1591,1197) to S07 splice
- A092 WHITE: FRONT DOOR SW. (1624,3041) to unnamed end (1391,617)
- A104 LT GREEN: unnamed end (2067,1202) to Page join J18 (page 1 right edge, y1202)
- A131 ORANGE: WARNING LIGHT CONSOLE LIGHT (1053,2327) to unnamed end (1551,2637)
- A135 (none): HEATER SWITCH (1766,2383) to unnamed end (1846,2572)
- A140 BLACK: CIGAR LIGHTER (1053,2617) to unnamed end (1253,2674)
- A143 (none): MARKER LIGHT (159,2978) to DOOR AJAR SWITCH (419,2978)
- B004 BROWN: unnamed end (876,589) to S16 splice
- B026 BLACK: unnamed end (1533,703) to S19 splice
- B027 BLACK: unnamed end (1533,773) to S19 splice
- B035 TAN: Bulkhead block, upper right (874,456) to unnamed end (1530,456)
- B040 DK BLUE: unnamed end (317,1198) to S21 splice
- B045 PINK-DK. BL-BLK: unnamed end (1618,848) to S22 splice
- B056 WHT-RED-BLK: unnamed end (850,618) to COIL (1251,2579)
- B057 TAN: Page join J11 (page 2 left edge, y642) to unnamed end (695,642)
- B064 (none): unnamed end (1627,705) to unnamed end (1627,862)
- B068 DK GREEN: unnamed end (1472,739) to S25 splice
- B069 DK GREEN: unnamed end (1619,739) to S25 splice
- B092 RED: WIPER RELAY (949,961) to unnamed end (1557,961)
- B101 (none): LIMIT SWITCH (1387,1253) to LIMIT SWITCH (1474,1192)
- B102 LT GREEN: Page join J18 (page 2 left edge, y1197) to unnamed end (144,1197)
- B105 (none): FUSE BLOCK (880,1302) to FUSE BLOCK (880,1464)
- B111 (none): FUSE BLOCK (612,1485) to BACKUP LIGHT WITCH (705,1929)
- B140 (none): HIGH BEAM (2005,2284) to HIGH BEAM (1996,2476)
- B142 (none): HIGH BEAM (2005,2356) to LOW BEAM (2005,2576)
- B147 (none): BLOWER MOTOR (778,2683) to STARTER (1519,2683)
