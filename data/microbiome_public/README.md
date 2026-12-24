# Microbiome (public, curatedMetagenomicData 3.14) - HELM format

182 graphs, built from 65 people each (one sample per person), from 48 public studies (MetaPhlAn 3 profiles).

## Layout
- `data/microbiome_public/M###/G.edgelist`, `T.edgelist`
  - First line: `# undirected` (G) or `# directed` (T, parent → child). Second line: `# vertices ...`. Then one `u v` edge per line.
- `manifests/*.json`: `{graph_id, collection: "microbiome", G_path, T_path}`. Paths are relative to the HELM root.
  - `train` (LGTG, 10 graphs) and `test` (TG, 10 graphs): each graph from a different study; no study appears on both sides.
  - `extra`: the other 162 graphs.
  - `lc_test` (40 graphs) and `lc_pool` (141 graphs): the learning-curve split.
  - `all`: all 182 graphs.
- `../microbiome_with_added_edges/taxonomy_maps/M###.json`: vertex id → full taxonomic lineage. Vertex ids are random per graph.
- `graphs_summary.csv`: per-graph statistics (study, |V|, edges, T_in_G, ...).
- `configs/xgb_microbiome_public.json`: tuned XGBoost parameters, for `--hyperparams`.

## Construction
- **Vertices:** species with prevalence ≥ 10% in the 65 samples, plus all their ancestors (up to `k__Bacteria`, the root).
  - The abundance of an internal vertex is the sum of its descendants.
- **T:** the taxonomy (parent → child).
- **G:** CLR transform, then Spearman correlation between vertices.
  - A kNN backbone (the smallest k in 3..7 that makes G connected), then the strongest |ρ| pairs up to an average degree of 15.
  - G was built without using T. On average, 62% of the T edges are in G.

## Usage
From the repository root:

    scripts/run_helm.sh --train manifests/microbiome_public_train.json --apply manifests/microbiome_public_test.json \
      --output-dir runs/microbiome_public --hyperparams configs/xgb_microbiome_public.json
