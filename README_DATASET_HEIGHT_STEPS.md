# Dataset note: height steps t1_m and t2_m

Applies to `bipv_index_2026_dataset.csv` of The Open European BIPV Failure & Replacement Index (2026 Edition), prepared for version 1.3.

The columns `t1_m` and `t2_m` hold the height steps used in the Index for each country. The Index marks the height step used for each country in the table; in several countries facade fire requirements already apply below that step. These values are not the first statutory facade fire trigger.

| Country (city) | t1_m / t2_m | How to read t1_m |
|---|---|---|
| Germany (Munich, Frankfurt, Berlin, Hamburg) | 13 / 22 m | 13 m is the building class 4/5 boundary. The exterior-wall requirements for rear-ventilated cladding start above 7 m (building class 4). |
| Switzerland (Zurich) | 11 / 30 m | 11 m is the boundary between low and medium height. Its role as a first fire requirement is unverified. |
| Austria (Vienna) | 11 / 22 m | 11 m is the building class 4/5 boundary. Facade rules apply to building classes 4 and 5. |
| Sweden (Stockholm) | 8 / 24 m | Not a statutory metre threshold. BFS 2024:7 as amended by BFS 2025:10 sets the rules by storeys. |
| United Kingdom (London) | 11 / 18 m | The residential external-surface step applies to buildings more than 11 m high. |
| France (Paris) | 28 / 50 m | 28 m is the high-rise (IGH) threshold for non-residential buildings only. Residential buildings are IGH only above 50 m, and residential facade rules start in the first and second families. |
| Netherlands (Amsterdam) | 13 / 70 m | 13 m is a stricter class B step. Facade class requirements already apply below 13 m. |
| Italy (Milan) | 12 / 24 m | The class also depends on occupancy and risk profile, not on height alone. |
| Belgium (Brussels) | 10 / 25 m | 10 m is where facade requirements become stricter. Facade classes also apply to low buildings below 10 m. |

The numeric data values are unchanged from version 1.2. In version 1.3 the label cells `SE BBR 5 Br1`, `BBR Br1 (8-24 m)`, `FR Below IGH (<=28 m)` and `NL Bbl Class B (13-70 m)` are replaced by `SE BFS 2024:7 / 2025:10`, `SE Index step 8 to 24 m (rules by storeys)`, `FR at or below 28 m (residential IGH only >50 m)` and `NL Bbl class B for the part of the exterior above 13 m (stricter step)`. The column names `statutory_code` and `active_statutory_regime` are unchanged.
