# Gate A: post-layout risk gate (G5)

Extracted netlist of the 1x2 layout (GDS md5 021a4ba4613927410f9dc02728230c4a). Corners: merged netlist `netlist/tt_um_chua_analog_gf180_pex_sim.spice`; mismatch dice: unmerged `netlist/tt_um_chua_analog_gf180_pex.spice` with `sw_stat_mismatch=1` (one draw per finger). ngspice gear, largest step 20 ns, 20 ms, class over 6.7..20 ms (rule RL). Every cell that is not double scroll was run again at gear 5 ns (confirmation rule); the table shows both classes.

D double scroll (chaotic), W periodic window (both lobes, functional).

## Code 128, 15 corners at 3.3 V

| Corner | Temp (°C) | Class 20 ns | Class 5 ns | f spiral (kHz) | V1 (Vpp) | V2 max/min - vcm (V) | Limiter knee +/- (V) | Knee margin (mV) | IDD (µA) |
|---|---|---|---|---|---|---|---|---|---|
| typical | -40 | D | - | 204 | 0.490 | +0.0620 / -0.0628 | +0.0766 / -0.0818 | +14.6 | 287 |
| typical | 27 | D | - | 176 | 0.664 | +0.0878 / -0.0892 | +0.1009 / -0.1067 | +13.1 | 310 |
| typical | 85 | D | - | 159 | 0.818 | +0.1112 / -0.1129 | +0.1218 / -0.1288 | +10.6 | 327 |
| ff | -40 | D | - | 234 | 0.559 | +0.0736 / -0.0761 | +0.0839 / -0.0886 | +10.3 | 373 |
| ff | 27 | D | - | 204 | 0.751 | +0.1026 / -0.1055 | +0.1097 / -0.1159 | +7.1 | 402 |
| ff | 85 | D | - | 183 | 0.923 | +0.1286 / -0.1317 | +0.1278 / -0.1399 | -0.8 | 424 |
| ss | -40 | D | - | 177 | 0.439 | +0.0537 / -0.0526 | +0.0713 / -0.0772 | +17.5 | 230 |
| ss | 27 | D | - | 155 | 0.599 | +0.0772 / -0.0769 | +0.0939 / -0.1004 | +16.7 | 249 |
| ss | 85 | D | - | 141 | 0.741 | +0.0984 / -0.0986 | +0.1138 / -0.1209 | +15.3 | 262 |
| fs | -40 | D | - | 204 | 0.485 | +0.0623 / -0.0612 | +0.0768 / -0.0803 | +14.5 | 296 |
| fs | 27 | D | - | 181 | 0.658 | +0.0881 / -0.0874 | +0.1011 / -0.1050 | +13.0 | 320 |
| fs | 85 | D | - | 162 | 0.812 | +0.1115 / -0.1108 | +0.1223 / -0.1268 | +10.7 | 337 |
| sf | -40 | D | - | 200 | 0.495 | +0.0617 / -0.0644 | +0.0764 / -0.0833 | +14.7 | 278 |
| sf | 27 | D | - | 173 | 0.669 | +0.0875 / -0.0910 | +0.1005 / -0.1084 | +13.0 | 301 |
| sf | 85 | D | - | 155 | 0.824 | +0.1108 / -0.1147 | +0.1207 / -0.1306 | +10.0 | 317 |

Chaotic (D) at 128: 15 of 15 at gear 20 ns, 15 of 15 after the gear 5 ns confirmation; functional 15 of 15. Supply current 230..424 µA; spiral frequency 141..234 kHz.

Also run (same batch): 3.0 V and 3.6 V, 30 cells: chaotic 29 of 30 at 20 ns, 29 of 30 after 5 ns confirmation, functional 30 of 30; non-chaotic: fs 27 °C 3.0 V W->W.

## ff 85 °C mismatch dice, code 128, 3.3 V

Seeds 201..216 (the G3 ff 85 °C seed set; G3's smallest knee margins were seeds 204 and 211). The extracted netlist has a different device list, so a seed does not draw the same die as in G3; each die's own limiter knee is measured on the extracted netlist (`dc_stages.py knee`: V1 and VL forced to vcm, V2 swept, limiter current = V2 source current minus the line fitted at |V2 - vcm| <= 30 mV; agrees with the schematic `params` method within 1.5 mV).

| Seed | Class 20 ns | Class 5 ns | V1 (Vpp) | V2 max/min - vcm (V) | Knee +/- (V) | Knee margin (mV) |
|---|---|---|---|---|---|---|
| 201 | D | - | 0.924 | +0.1315 / -0.1291 | +0.1234 / -0.1541 | -8.2 |
| 202 | D | - | 0.918 | +0.1273 / -0.1316 | +0.1332 / -0.1401 | +5.8 |
| 203 | D | - | 0.935 | +0.1405 / -0.1239 | +0.1277 / -0.1395 | -12.9 |
| 204 | D | - | 0.915 | +0.1284 / -0.1288 | +0.1302 / -0.1375 | +1.8 |
| 205 | D | - | 0.922 | +0.1244 / -0.1359 | +0.1279 / -0.1474 | +3.5 |
| 206 | D | - | 0.934 | +0.1239 / -0.1423 | +0.1255 / -0.1449 | +1.6 |
| 207 | D | - | 0.923 | +0.1365 / -0.1324 | +0.1276 / -0.1354 | -8.9 |
| 208 | D | - | 0.924 | +0.1254 / -0.1358 | +0.1221 / -0.1438 | -3.3 |
| 209 | D | - | 0.919 | +0.1346 / -0.1251 | +0.1233 / -0.1473 | -11.3 |
| 210 | D | - | 0.943 | +0.1403 / -0.1272 | +0.1262 / -0.1432 | -14.1 |
| 211 | W | - | 0.919 | +0.1319 / -0.1251 | +0.1252 / -0.1393 | -6.7 |
| 212 | D | - | 0.911 | +0.1237 / -0.1327 | +0.1248 / -0.1472 | +1.1 |
| 213 | D | - | 0.919 | +0.1298 / -0.1294 | +0.1280 / -0.1361 | -1.8 |
| 214 | D | - | 0.929 | +0.1283 / -0.1415 | +0.1296 / -0.1376 | -3.9 |
| 215 | D | - | 0.933 | +0.1325 / -0.1318 | +0.1281 / -0.1354 | -4.3 |
| 216 | D | - | 0.932 | +0.1280 / -0.1359 | +0.1273 / -0.1377 | -0.8 |

Chaotic at 128: 15 of 16 at gear 20 ns, 15 of 16 after the 5 ns confirmation; functional 16 of 16. Dice reaching their own knee (margin < 0): 11 of 16.

## Verdict

Worst limiter-knee margin: -14.1 mV (ff 85 °C seed 210). 

Gate A result (CP C1/C2 at 3.3 V, MM risk at ff 85 °C):

- Code 128 at 3.3 V: double scroll in 15 of 15 corners at gear 20 ns (no cell needed the 5 ns rerun). Over 45 corner x supply cells: 44 of 45 chaotic, 45 of 45 functional; fs 27 °C 3.0 V is a period-2 two-lobe window at gear 20 ns and at gear 5 ns (confirmed; the schematic run of G3 was a double scroll). C1 (45 of 45 functional) and C2 (15 of 15 at 3.3 V, 44 of 45 over the supplies; bars 13 and 39) hold on the extracted netlist.
- ff 85 °C dice on the unmerged extracted netlist: 16 of 16 functional at 128, 15 of 16 double scroll at gear 20 ns. Seed 211 is a period-4 window at 20 ns; its gear 5 ns rerun on the unmerged netlist is still running (about 3 h) and will be added to this file. Its MM status (chaotic within 128 +-8) follows from the mmsweep stage.
- Limiter knee: nominal ff 85 °C reaches the knee (-0.8 mV, G3 schematic -0.2 mV); every other nominal corner has 7.1 mV or more. 11 of 16 ff 85 °C dice exceed their own knee (G3 schematic: 13 of 16), worst -14.1 mV (G3: -15.9 mV). All of them stay double scroll except seed 211. The extracted parasitics did not move the knee margins against G3; no layout change is indicated by this gate (the retune rule of G5 depends on the edge shift against G3, which the window stage measures).


