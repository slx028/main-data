# nodes85+edges(p1-p4) — historical social network dataset (v1.1.0)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25792594.svg)](https://doi.org/10.5281/zenodo.25792594)

Dataset underlying the quantitative sections of *Chengguan's Huayan Indra-net
Hermeneutics: Doctrine and Framework* (Chapters 1, 2 and 9).

**v1.1.0** — 85 nodes (46 monks, 30 officials, 9 emperors), 746 directed
relation records, 352 deduplicated undirected edges, four periods (P1–P4),
plus node geographies, status codes, and CBETA search exports / per-scripture
counts.

## Repository contents

| File | Description |
|---|---|
| `01_dataset_v1.1.0.zip` | Dataset package (276,005 bytes): `nodes85+edges(p1-p4).xlsx`, `节点属性矩阵.csv`, `cbeta/` (7 files), `数据字典与版本说明.md` |
| `02_software_v1.0.0.zip` | Reproduction code package (2,162,008 bytes, MIT): `R_models_ch09/`, `Python_ch01_ch02/`, `verification/`, README, CITATION.cff, `requirements.txt`, `sessionInfo.txt` |
| `nodes85+edges(p1-p4).xlsx` | Workbook extracted from the v1.1.0 dataset package (12 sheets) |
| `数据字典与版本说明.md` | Data dictionary: field definitions, counting conventions, version disambiguation — **read this first** |
| `CITATION.cff`, `LICENSE`, `.zenodo.json` | Citation metadata, license, Zenodo deposit metadata |

## Workbook contents (`nodes85+edges(p1-p4).xlsx`, 12 sheets)

| Sheet | Data rows | Description |
|---|---|---|
| `nodes_total` | 85 | Nodes with 15 attributes: `id` (`EM` emperor / `MA` official / `MO` monk), `Label`, `id_CB_HSNA`, 身份, `birth_year`, `death_year`, `Time`, `specialty`, `place_of_origin`, `place_of_burial`, `sect`, 曾任最高官职, 官职归类, 官职核心特征 |
| `nodes_坐标` | 85 | Geographic attributes for the ten-circuit (十道) system: 出生地, 主要活动地, 出生地经度/纬度, 所属道, 所属道_经度/纬度 |
| `edges_746` | 746 | **Official edge table.** Directed relation records; deduplicated to 352 undirected pairs |
| `edges_352` | 352 | Deduplicated undirected edge table |
| `P1_nodes` / `P1_edges` | 23 / 45 | Period 1 sub-network |
| `P2_nodes` / `P2_edges` | 65 / 219 | Period 2 sub-network |
| `P3_nodes` / `P3_edges` | 57 / 253 | Period 3 sub-network |
| `P4_nodes` / `P4_edges` | 44 / 229 | Period 4 sub-network |

Edge tables share the columns `source`, `target`, `label_s`, `label_t`,
`relationship_type`, `relationship_dir`, `period`. Period node tables contain
`id`, `label`, `occupation`, `birth_year`, `death_year`.

### Important usage notes

- The official edge table is **`edges_746`** (746 records). `edges_352` is the
  deduplicated table; the two must not be interchanged when replicating results.
- `period` can be multi-valued (e.g. `P2,P3`), meaning the relation spans both
  periods. Subset by containment (e.g. `grepl("P2", period)`), not exact match.
- Merge parallel edges before computing statistics; see `数据字典与版本说明.md`.

## License

- **Dataset** (`01_dataset_v1.1.0.zip`, `nodes85+edges(p1-p4).xlsx` and the
  extracted files, except `cbeta/`): [CC BY 4.0](LICENSE).
- **`cbeta/` subset** (CBETA search exports, locations only, no canonical
  text; and the per-scripture count tables): **CC BY-NC-SA 4.0**, per CBETA's
  original licensing. Attribute CBETA (https://cbeta.org) when reusing.
- **Software package** (`02_software_v1.0.0.zip`): **MIT** (see the LICENSE
  inside the package).

## Citation

**Concept DOI (all versions):** [10.5281/zenodo.25792594](https://doi.org/10.5281/zenodo.25792594)  
**Version 1.1.0 DOI:** [10.5281/zenodo.25817875](https://doi.org/10.5281/zenodo.25817875) — [Zenodo record](https://zenodo.org/records/25817875)  
**Version 1.0.0 DOI:** [10.5281/zenodo.25792595](https://doi.org/10.5281/zenodo.25792595)

> Shi, C. H. (2026). *nodes85+edges(p1-p4): 85-node, four-period historical
> social network dataset for Chapters 1–2* (Version 1.1.0) [Data set]. Zenodo.
> https://doi.org/10.5281/zenodo.25792594
