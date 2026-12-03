# 1968 Corvette wiring diagram: Stage 1 and 2 review notes

Netlist (revision 2): 290 rows (145 on page 1, 145 on page 2). 201 Certain, 79 Inferred, 10 Unclear.

Coordinates in the Notes column are scan pixels at 300 dpi on that page (x from the left, y from the top), so each end can be found on the original.

## Changes in revision 2 (owner review)

- Fuse block identity confirmed. The 12 rows that were Unclear only for that reason are now Certain.
- Bulkhead blocks pair as mirror images. Added 12 mating rows for BH-1 / BH-2 and 11 for BH-3 / BH-4 (B063 and B124 to B145). In 17 of the 23 pairs the color is the same on both sides, allowing for spelling.
- The BH-3 / BH-4 pair BRN-DK.BL.-WHT. to BRN-WHT (B145) is the one pair whose positions do not mirror exactly. Please check it.
- Added the 8 rear body connector pairs and 2 dome connector pairs on page 1 (A136 to A145), same mirror reading.
- The BROWN run does not connect to the BRAKE FAILURE WARNING SWITCH. That row is gone; the switch has one TAN wire and grounds through its body.
- Two-tracer wires will be drawn in the first color with two thin dashed stripes side by side, one per tracer color, in the printed order.
- No existing wire ID changed, except B063 (the old brake switch row), which now holds a mating row. Revision 1 of these notes cited three IDs wrongly; they are corrected here.

## How the netlist was built

- Straight wire runs, corners, tees and splice dots were traced from the scan by program. Crossings without a dot were not joined.
- Star splices, diagonal jogs and connector pins were then joined by hand from 3x to 8x zooms.
- Each color label was tied to the wire its leader mark points at, then read by eye.
- Component names were read from the zooms.

## Not verified

- No second pass was run on the finished table against the scan, row by row. The 188 Certain rows are first-pass readings.
- Where a net has several ends on a star or a long run (PINK gauge feed, GRAY lamps, BLACK grounds), the table lists each end to the splice. Which ends share a leg before reaching the splice was not resolved.
- The fuse block is confirmed; its terminals are still named by position because none are printed.
- Bulkhead cavity pairs follow the mirror-image rule. Rows and columns were matched from wire end positions, not from printed cavity numbers.
- Wiring drawn inside components (regulator, alternator, horn relay, starter, distributor) is treated as part of the symbol and is not in the netlist.
- The dashed link between NEUTRAL SAFETY SW. and BACKUP LT. SW. is not in the netlist.
- The color-legend counts come from the label finder plus six labels added by eye. Expect them to be a few short.

## Suspected errors and oddities in the reproduction

- J38: the wire is unlabeled at the page-1 edge and traces to the BLACK ground splice S12, but the page-2 side is labeled BLK-WHT and runs to the wiper door relay plug.
- J21: unlabeled on both pages. On page 1 it is on the BLACK ground net; on page 2 it ends on the W. WIPER SOLENOID.
- J14: unlabeled on both pages (direction signal connector to FLASHER).
- A072: a BLACK wire enters page 1 at J06 and leaves at J37 without touching anything on page 1.
- A025, A026: the REAR COMPT. LT. (CONVT. ONLY) connector has nothing drawn on its other side.
- A058: the WHITE at the ignition switch is printed beside the wire with no leader mark.
- B085 to B089: one conductor from BH-4 to the starter solenoid carries the labels BLACK (fusible link), ORANGE, RED and BROWN (fusible link) in turn.
- B047 to B050: the two wires into the junction block left terminal are labeled BLK-WHITE then ORANGE, and RED then BLACK.
- Color changes across the bulkhead as printed: PINK to PINK-BLACK, BROWN to BROWN-WHITE, BLACK to LT. GRN., PINK to ORANGE, PINK to WHITE-RED-BLACK.
- Unused positions as drawn: ignition switch right stud, light switch cavity 4, heater switch cavity 5.
- The temperature gauge wire is printed GRN. at the gauge and DK. GRN at the page edge.

## Wires with no color label anywhere

- A113: DS connector - wire position 4 (y1879) to Page join J14 (page 1 right edge)
- A135: BATTERY - (+) post to Page join J40 (page 1 right edge)
- B019: Page join J14 (page 2 left edge) to FLASHER - terminal 1 (596,1961)
- B028: Page join J21 (page 2 left edge) to W. WIPER SOLENOID - terminal 2 (794,1714)
- B045: Page join J40 (page 2 left edge) to STARTER SOLENOID - battery stud
- B071: L. LOW BEAM headlamp connector - terminal at y657 to L. HIGH BEAM headlamp - terminal at y956
- B093: COIL - (-) terminal to BREAKER (distributor points)
- B094: COIL - center tower to DISTRIBUTOR CAP - center tower
- B099: WIPER / WASHER connector row - position 2 (1356,438) to "TO LIMIT SWITCH" arrow (1536,371)
- B116: DISTRIBUTOR CAP - tower 1 to spark plug terminal 1
- B117: DISTRIBUTOR CAP - tower 2 to spark plug terminal 2
- B118: DISTRIBUTOR CAP - tower 3 to spark plug terminal 3
- B119: DISTRIBUTOR CAP - tower 4 to spark plug terminal 4
- B120: DISTRIBUTOR CAP - tower 5 to spark plug terminal 5
- B121: DISTRIBUTOR CAP - tower 6 to spark plug terminal 6
- B122: DISTRIBUTOR CAP - tower 7 to spark plug terminal 7
- B123: DISTRIBUTOR CAP - tower 8 to spark plug terminal 8

## Labels that are not a single palette color

BLK-WHT / BLK-WHITE / BLACK-WHITE, PINK-BLACK / PINK-BLK., BRN-WHT / BROWN-WHITE, BRN-DK.BL.-WHT., WHITE-RED-BLACK. Every base color is in the palette, but the last two have two tracers and the drawing rule covers one.


## Unclear rows

- A113 (none): DS connector - wire position 4 (y1879) to Page join J14 (page 1 right edge) (no color label on either page)
- B019 (none): Page join J14 (page 2 left edge) to FLASHER - terminal 1 (596,1961) (no color label on either page)
- B028 (none): Page join J21 (page 2 left edge) to W. WIPER SOLENOID - terminal 2 (794,1714) (no label on page 2; page-1 side is on the BLACK ground net)
- B071 (none): L. LOW BEAM headlamp connector - terminal at y657 to L. HIGH BEAM headlamp - terminal at y956 (no label; probably the continuation of the BLACK ground lead)
- B093 (none): COIL - (-) terminal to BREAKER (distributor points) (no color label)
- B099 (none): WIPER / WASHER connector row - position 2 (1356,438) to "TO LIMIT SWITCH" arrow (1536,371) (no color label; line passes through position 2)
- B110 YELLOW: BH-3 bottom-row cavity (lead 762,997) to FB fuse block terminal (628,2889) (two YELLOW pieces meet at a small jog; fuse-block terminal by position only)
- B112 ORANGE: STOPLIGHT SWITCH - terminal 2 (940,1816) to FB fuse block terminals (556,2449) and (642,2449) (run ends on two fuse-block points; labels ORG and ORANGE)
- B114 PINK: FB fuse block terminal (726,2875) to BACKUP LT. SW. - terminal 2 (815,2235) (PINK run stops just left of the connector pin)
- B118 (none): DISTRIBUTOR CAP - tower 3 to spark plug terminal 3 (high-tension lead, no color label; path crosses the BREAKER drawing)

## Inferred rows

- A004 BLACK: G2 ground symbol (105,1048) to S1 "ALL BLACK" star splice (second lead drawn into G2; BLACK label arrow points at both leads)
- A014 BLACK: L. BACKUP LIGHT 2-pin connector - pin 2 to S1 "ALL BLACK" star splice (pin (183,1144); color from ALL BLACK note at star)
- A016 BLACK: GAS GAUGE (TANK UNIT) - terminal 2 to S1 "ALL BLACK" star splice (unit end (183,1311))
- A019 BLACK: S1 "ALL BLACK" star splice to S5 BLACK splice dot (596,1511)
- A022 LT. BLUE: L. DOOR AJAR WRNG. SW. - terminal 1 to S6 LT. BLUE splice (631,523) (unlabeled stub, continuation of the labeled LT. BLUE line)
- A027 ORANGE: GLOVE COMPT. LT. & SW. - terminal 1 (529,1701) to DM dome connector, upper half - pin L (669,1812) (ORANGE label arrow points at this lead)
- A029 WHITE: GLOVE COMPT. LT. & SW. - terminal 2 (564,1701) to DM dome connector, upper half - pin R (696,1812) (WHITE label arrow points at this lead)
- A035 BLACK: G4 ground symbol (117,2332) - upper lead to S1 "ALL BLACK" star splice (lead end (183,2300))
- A037 BLACK: R. BACKUP LIGHT 2-pin connector - pin 1 to S1 "ALL BLACK" star splice (pin (183,2495))
- A043 BLACK: R. MARKER LT. - terminal 1 to S1 "ALL BLACK" star splice (lamp end (183,3051))
- A058 WHITE: IGNITION SWITCH - lower-right terminal (1206,2143) to L. DOOR SWITCH - terminal 2 (1783,446) (WHITE is printed beside this wire without a leader mark)
- A078 GRAY: INSTRUMENT LIGHTS lamp (1166,1351) to S10 "ALL GRAY" star splice (no label on this lead)
- A079 GRAY: INSTRUMENT LIGHTS lamp (1166,1455) to S10 "ALL GRAY" star splice (label sits between two leads)
- A080 GRAY: INSTRUMENT LIGHTS lamp (1166,1510) to S10 "ALL GRAY" star splice (label sits between two leads)
- A083 GRAY: S10 "ALL GRAY" star splice to S11 GRAY star splice (1296,2508) (long vertical run x=1357; no label on the run itself)
- A090 GRAY: CONSOLE LIGHTS lamp 2 (1189,3031) to S11 GRAY star splice (no label on this lead)
- A096 BLACK: S12 BLACK star splice to G6 ground symbol (1858,2506) (no label on this short lead)
- A097 BLACK: S12 BLACK star splice to Page join J21 (page 1 right edge) (no label at the edge on either page)
- A099 BLACK: S12 BLACK star splice to Page join J38 (page 1 right edge) (no label at the page-1 edge; page 2 side reads BLK-WHT)
- A103 PINK: PKG. BRAKE WRNG. LT. - terminal 2 (1166,1589) to S13 PINK splice (1489,2800) (exact tap point on the PINK run not resolved)
- A104 PINK: DOOR AJAR LIGHT - terminal 2 (1166,2246) to S13 PINK splice (exact tap point on the PINK run not resolved)
- A105 PINK: GAS GAUGE (console) - terminal 2 (1166,2429) to S13 PINK splice (exact tap point on the PINK run not resolved)
- A135 (none): BATTERY - (+) post to Page join J40 (page 1 right edge) (heavy line, no color label)
- A136 LT. GREEN: RB-L cavity B1 (858,533) to RB-R cavity A1 (1052,531) (same color both halves)
- A137 LT. BLUE: RB-L cavity A1 (833,523) to RB-R cavity B1 (1081,523) (same color both halves)
- A138 DK. GREEN: RB-L cavity B3 (850,589) to RB-R cavity A3 (1066,589) (same color both halves)
- A139 BROWN: RB-L cavity A3 (835,590) to RB-R cavity B3 (1081,590) (same color both halves)
- A140 YELLOW: RB-L cavity B4 (851,620) to RB-R cavity A4 (1066,620) (same color both halves)
- A141 TAN: RB-L cavity A4 (837,621) to RB-R cavity B4 (1084,621) (same color both halves)
- A142 ORANGE: RB-L cavity A5 (838,654) to RB-R cavity B5 (1082,654) (same color both halves)
- A143 WHITE: RB-L cavity A6 (839,688) to RB-R cavity B6 (1083,688) (same color both halves)
- A144 ORANGE: DM dome connector, upper half - pin L to DM dome connector, lower half - pin L (halves drawn one above the other)
- A145 WHITE: DM dome connector, upper half - pin R to DM dome connector, lower half - pin R (halves drawn one above the other)
- B013 TAN: BH-1 cavity (792,590) to Page join J39 (page 2 left edge) (second TAN drawn into the same cavity by a short diagonal)
- B023 PURPLE: Page join J18 (page 2 left edge) to NEUTRAL SAFETY SW. - pin 2 (lead end 872,1985) (last part into the switch is drawn dashed)
- B045 (none): Page join J40 (page 2 left edge) to STARTER SOLENOID - battery stud (heavy line, no color label)
- B050 BLACK: FL-B fusible link point to JUNCTION BLOCK - left terminal (1457,1266) (BLACK is printed with an arrow at the bend (1539,1158))
- B056 LT. GREEN: R. LOW BEAM headlamp connector - terminal at y2767 to R. HIGH BEAM headlamp - terminal at y2535 (short link ends just short of the low-beam connector)
- B063 LT. BL / LT. BLUE: BH-1 cavity (768,577) to BH-2 cavity (1048,580) (BH-2 side has no label of its own)
- B066 LT. BLUE: BH-2 cavity (1048,580) to L. DIRECTION SIGNAL lamp - terminal at y1107 (label is on the lamp end only; small jog at (1700,817))
- B067 DK. BLUE: BH-2 cavity (1048,612) to R. DIRECTION SIGNAL lamp - terminal at y2335 (label is on the lamp end only; small jog at (1735,760))
- B069 BLACK: L. MARKER LT. - terminal 2 (y447) to S23 "ALL BLACK" star splice (1956,1725) (color from ALL BLACK note)
- B072 BLACK: L. PARKING / DIRECTION SIGNAL lamp - terminal at y1139 to S23 "ALL BLACK" star splice
- B073 BLACK: R. PARKING / DIRECTION SIGNAL lamp - terminal at y2302 to S23 "ALL BLACK" star splice
- B074 BLACK: R. LOW BEAM headlamp connector - terminal at y2701 to S23 "ALL BLACK" star splice
- B075 BLACK: R. LOW BEAM headlamp connector - terminal at y2701 to R. HIGH BEAM headlamp - terminal at y2470 (short link ends just short of the low-beam connector)
- B082 RED: tap on the heavy RED run (1287,1631) to ALTERNATOR REGULATOR connector - terminal 3 (short unlabeled stub)
- B094 (none): COIL - center tower to DISTRIBUTOR CAP - center tower (high-tension lead, no color label)
- B096 BLACK: WIPER / WASHER connector row - position 5 (1456,493) to BLOWER MOTOR - terminal 2 (913,2870) (one unbroken line on the scan; BLACK label near the top only)
- B111 PURPLE: BH-3 bottom-row cavity (lead 830,998) to NEUTRAL SAFETY SW. - pin 1 (lead end 872,1948) (last part into the switch is drawn dashed)
- B116 (none): DISTRIBUTOR CAP - tower 1 to spark plug terminal 1 (high-tension lead, no color label)
- B117 (none): DISTRIBUTOR CAP - tower 2 to spark plug terminal 2 (high-tension lead, no color label)
- B119 (none): DISTRIBUTOR CAP - tower 4 to spark plug terminal 4 (high-tension lead, no color label)
- B120 (none): DISTRIBUTOR CAP - tower 5 to spark plug terminal 5 (high-tension lead, no color label)
- B121 (none): DISTRIBUTOR CAP - tower 6 to spark plug terminal 6 (high-tension lead, no color label)
- B122 (none): DISTRIBUTOR CAP - tower 7 to spark plug terminal 7 (high-tension lead, no color label)
- B123 (none): DISTRIBUTOR CAP - tower 8 to spark plug terminal 8 (high-tension lead, no color label)
- B124 DK. BLUE: BH-1 cavity (768,609) to BH-2 cavity (1048,612)
- B125 BROWN / BROWN-WHITE: BH-1 cavity (768,642) to BH-2 cavity (1046,646)
- B126 RED: BH-1 cavity (767,675) to BH-2 cavity (1046,678)
- B127 TAN: BH-1 cavity (792,590) to BH-2 cavity (1024,591)
- B128 BROWN: BH-1 cavity (792,635) to BH-2 cavity (1023,638)
- B129 DK. GRN. / DK. GRN: BH-1 cavity (808,605) to BH-2 cavity (1009,605)
- B130 LT. GRN. / LT. GRN: BH-1 cavity (808,616) to BH-2 cavity (1007,621)
- B131 BLK-WHT / BLK-WHITE: BH-1 cavity (826,590) to BH-2 cavity (989,589)
- B132 PINK / PINK-BLACK: BH-1 cavity (827,638) to BH-2 cavity (990,638)
- B133 BLACK: BH-1 cavity (850,610) to BH-2 cavity (970,611)
- B134 TAN: BH-1 cavity (859,668) to BH-2 cavity (959,668)
- B135 RED: BH-3 cavity (771,889) to BH-4 cavity (1047,891)
- B136 LT. BLUE: BH-3 cavity (772,916) to BH-4 cavity (1045,917)
- B137 DK. BLUE: BH-3 cavity (768,943) to BH-4 cavity (1046,946)
- B138 BLACK / LT. GRN.: BH-3 cavity (767,968) to BH-4 cavity (1046,970) (color changes across the block as printed)
- B139 PINK / ORANGE: BH-3 cavity (792,927) to BH-4 cavity (1024,926) (color changes across the block as printed)
- B140 YELLOW: BH-3 bottom-row cavity (lead 762,997) to BH-4 cavity (1023,958) (row taken from the diagonal lead-in)
- B141 PINK / WHITE-RED-BLACK: BH-3 cavity (827,926) to BH-4 cavity (991,926) (color changes across the block as printed)
- B142 BROWN: BH-3 bottom-row cavity (lead 795,996) to BH-4 cavity (991,961) (row taken from the diagonal lead-in)
- B143 BLACK: BH-3 cavity (850,942) to BH-4 cavity (966,942) (BH-4 side is the fusible link)
- B144 PURPLE: BH-3 bottom-row cavity (lead 830,998) to BH-4 cavity (958,963) (row taken from the diagonal lead-in)
- B145 BRN-DK.BL.-WHT. / BRN-WHT: BH-3 cavity (842,946) to BH-4 cavity (1008,935) (both sit between columns and are the only cavities left unpaired; positions do not mirror exactly)
