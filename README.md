# The Open European BIPV Failure & Replacement Index (2026 Edition)

**Author:** Dr Martin Stephen (Stephen, Martin), Tabernair UG (haftungsbeschränkt), Erlangen, Germany  
**ORCID:** [0009-0001-2059-9597](https://orcid.org/0009-0001-2059-9597)  
**Zenodo DOI (this version):** [10.5281/zenodo.25623510](https://doi.org/10.5281/zenodo.25623510)  
**Concept DOI (all versions):** [10.5281/zenodo.25574566](https://doi.org/10.5281/zenodo.25574566)  
**Version:** 1.4  
**Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0)  

This repository mirrors the files deposited on Zenodo, byte for byte. The canonical record is [10.5281/zenodo.25623510](https://doi.org/10.5281/zenodo.25623510) (concept DOI [10.5281/zenodo.25574566](https://doi.org/10.5281/zenodo.25574566), all versions). If this mirror and the Zenodo record ever differ, the Zenodo record prevails.

## Description (as published on Zenodo)

The Open European BIPV Failure & Replacement Index (2026 Edition, CC BY 4.0) is an open parametric screening dataset and interactive engineering atlas comparing sealed rear gap, open-chimney, and compartmentalised ventilated rainscreen Building-Integrated Photovoltaic (BIPV) facade configurations across 12 European metropolitan markets and 9 national building-code fire-height regimes (DE, CH, AT, SE, UK, FR, NL, IT, BE), authored by Dr Martin Stephen (Tabernair UG (haftungsbeschränkt), Erlangen, Germany).

Included Artifacts (5 files):

- bipv_index_2026_dataset.csv: 36-row open parametric dataset (12 European cities x 3 architecture modes) with explicit ASSUMPTION provenance tags for peak plane-of-array irradiance (740 to 920 W/m2) and service-life replacement horizons (7 to 10 yr SKU vs 30 to 50 yr envelope).

- index.html: Standalone, zero-cookie interactive HTML/SVG screening explorer with live building-height controls (6 to 100 m), evaluation against the height steps used in the Index, and direct CSV and PNG export.

- bipv_index_plate_1600x1000.png: High-resolution 1600x1000 engineering reference plate summarising the height steps used in the Index, thermal operating deltas, and replacement-cycle exposure across Europe.

- README_DATASET_HEIGHT_STEPS.md: explains the height-step columns t1_m and t2_m.

- CORRECTION_NOTE.md: correction note for all nine regimes.

Pre-Test Honesty and Methodology Notice: All thermal, convective, and fire-height screening outputs in this index reflect open pre-test coupled engineering modelling and the height steps used in the Index; no empirical failure rates are fabricated or claimed. Physical third-party fire and facade testing is planned and has not yet been completed for any Tabernair hardware system. Parametric irradiance and replacement-horizon inputs are illustrative screening assumptions and do not replace project-specific building authority approvals or accredited facade fire testing.

Correction note (from version 1.3)

The Index marks the height step used for each country in the table; in several countries facade fire requirements already apply below that step. The values t1_m and t2_m are the height steps used in the Index. They are not the first statutory facade fire trigger. This note replaces the version 1.2 note, which covered only the German cities and Amsterdam, and sets out how the height step relates to the facade fire rules in all nine regimes.

Germany (Munich, Frankfurt, Berlin, Hamburg): The exterior-wall cladding and rear-ventilated fire rules in MBO § 28(2), (3) and (4) sentence 1, and the corresponding state provisions (BayBO Art. 26(5), HBO § 31(5), BauO Bln § 28(5), HBauO § 28(5)), do not apply to building classes 1 to 3. They apply from building class 4, that is, where the floor level of the highest storey in which an occupied room is possible is more than 7 m above mean ground level. 13 m is the upper limit of building class 4 and the boundary to building class 5, not the first cladding trigger. 22 m is the high-rise (Hochhaus) threshold, more than 22 m on the same floor-level datum.

Switzerland (Zurich): VKF fire-protection rules classify buildings by Gesamthöhe: low height up to 11 m, medium height up to 30 m, high-rise above 30 m. 11 m is the boundary at which the additional facade measures for medium-height buildings apply; it should not be described as the first fire requirement without checking the requirements for low-height buildings.

Austria (Vienna): OIB Guideline 2 (May 2023), section 3.5, applies the facade fire requirements to building classes 4 and 5. 11 m Fluchtniveau is the upper limit of building class 4, not the first facade trigger. Building class 3 is limited to not more than three above-ground storeys and a Fluchtniveau of not more than 7.00 m.

Sweden (Stockholm): For new cases from 1 July 2026, Boverket's fire rules are BFS 2024:7 as amended by BFS 2025:10, not BBR. The stricter facade requirement (non-combustible facade parts, 5 kap. 48 §) applies to building class 1, defined as buildings of three to twenty storeys above ground, with stated exceptions. Building classes 2 and 3 still require facade cladding of at least D-s2,d2 (5 kap. 49 §). The Index value '~8 m' is not a statutory metre threshold.

United Kingdom (London): Approved Document B Table 10.1 requires class A2-s1, d0 for the external surface of residential buildings (purpose groups 1 and 2) more than 11 m in height, measured to the floor surface of the storey above the lowest ground level adjoining the building; at 11 m or less the requirement is lower or absent depending on boundary distance. Paragraph 10.4 asks for consideration of external-wall materials at any height. 18 m is a later step: regulation 7(2) applies to relevant buildings with a storey at least 18 m above ground level, and a higher-risk building under the Building Safety Act 2022 is at least 18 m high or has at least 7 storeys.

France (Paris): In France, 28 m is the high-rise (IGH) threshold only for buildings other than residential: more than 28 m from the underside of the floor of the last level to the highest ground level usable by fire and rescue vehicles (CCH art. R146-3). Residential buildings are IGH only above 50 m. Residential facade fire rules start well below 28 m: the arrêté of 31 January 1986 requires external facings of at least D-s3, d0 for the first and second families (art. 12), and applies facade-system requirements (art. 13) and the C+D rule (art. 14) to the third family, which extends up to 28 m, and to the fourth family, up to 50 m. 28 m is therefore not the first facade fire trigger.

Netherlands (Amsterdam): Under Bbl art. 4.44, exterior surfaces must meet the fire class in table 4.42 (paragraph 1), and the lowest 2.5 m must be class B where a floor intended for persons is at least 5 m above meetniveau (paragraph 3). The part of an exterior surface higher than 13 m must be class B (paragraph 2). Meetniveau is the level of the adjoining terrain at the building entrance. 13 m is a stricter step, not the first facade requirement. 70 m is the threshold for the high-building regime (art. 4.88).

Italy (Milan): DM 30 March 2022, RTV V.13, classifies building enclosures by the elevation of all floors, occupancy and risk profile. Class SA (no reaction-to-fire requirement) covers buildings whose floors are all at -1 m < h <= 12 m with occupancy of 300 or fewer and no D1/D2 compartments, and single-storey buildings. SB covers floors at h <= 24 m without D1/D2. A building below 12 m can still be SB, for example with more than 300 occupants.

Belgium (Brussels): The royal decree of 7 July 1994 classifies buildings by height h, measured from the finished floor of the highest level to the lowest level of the roads around the building usable by fire-service vehicles: low below 10 m, medium from 10 m to 25 m, high above 25 m. Annex 5/1 Table V sets facade reaction-to-fire classes for low buildings as well, so 10 m is where the facade requirements become stricter, not where they start.

The dataset values are unchanged from version 1.2. This version corrects how the height steps are described in the description, in index.html, in the plate and in the CSV header comments.

## Files

| File | Size (bytes) | Zenodo MD5 |
|---|---|---|
| `index.html` | 81430 | `674c26ed5a3a0b0039dbbbad1a76beed` |
| `README_DATASET_HEIGHT_STEPS.md` | 2342 | `5fa495e3ee54f6b4c5684ee6d1fd36b2` |
| `CORRECTION_NOTE.md` | 5384 | `5a5f83f933b70e82106ab36086e7c076` |
| `bipv_index_2026_dataset.csv` | 7894 | `5fdbcada4d253cbf6e48073e6be19d88` |
| `bipv_index_plate_1600x1000.png` | 293131 | `0e8e1de6729eecb46f01ee1c52be5a99` |

## Citation

Please cite the Zenodo DOI above. Citation metadata is in `CITATION.cff`.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0), as on the Zenodo record.
