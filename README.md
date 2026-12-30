# nodes85+edges(p1-p4) — Chapter 2 historical social network dataset

[![DOI](https://img.shields.io/badge/DOI-pending-lightgrey.svg)](#citation)

Network dataset for Chapter 2 of the dissertation: an 85-node historical social
network with four periods (P1–P4) and cumulative edge lists.

## File

`nodes85+edges(p1-p4).xlsx` (122,455 bytes) — a single Excel workbook with 13 sheets.

## Workbook contents

| Sheet | Rows (incl. header) | Description |
|---|---|---|
| `nodes_total` | 86 | 85 nodes with 15 attributes: `id`, `Label`, `id_CB_HSNA`, 身份, `birth_year`, `death_year`, `Time`, `specialty`, `place_of_origin`, `place_of_burial`, `sect`, 曾任最高官职, 官职归类, 官职核心特征 |
| `nodes_坐标` | 86 | Node geographic information: 出生地, 主要活动地, 出生地经度/纬度, 所属道, 所属道_经度/纬度 |
| `edges_746` | 747 | Cumulative edge list (746 edges) |
| `edges_607` | 607 | Cumulative edge list (607 edges) |
| `edges_352` | 353 | Cumulative edge list (352 edges) |
| `P1_nodes` / `P1_edges` | 24 / 46 | Period 1 sub-network: 23 nodes, 45 edges |
| `P2_nodes` / `P2_edges` | 66 / 220 | Period 2 sub-network: 65 nodes, 219 edges |
| `P3_nodes` / `P3_edges` | 58 / 254 | Period 3 sub-network: 57 nodes, 253 edges |
| `P4_nodes` / `P4_edges` | 45 / 230 | Period 4 sub-network: 44 nodes, 229 edges |

Edge tables share the columns `source`, `target`, `label_s`, `label_t`,
`relationship_type`, `relationship_dir`, `period`. Period node tables contain
`id`, `label`, `occupation`, `birth_year`, `death_year`.

## License

[CC BY 4.0](LICENSE) — see `LICENSE`.

## Citation

If you use this dataset, please cite it as described in
[`CITATION.cff`](CITATION.cff). The Zenodo DOI is added here once minted.
