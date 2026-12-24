# Data

Three families: Wikipedia category graphs, microbiome co-occurrence networks and Forsage referral
graphs. Every graph comes with its ground-truth hierarchy. The main results of the paper use 20
graphs per family; `manifests/<family>_train.json` and `manifests/<family>_test.json` hold their
split into 10 + 10. The sizes in the table are those of these 20 graphs.

```
data/<family>/<graph_id>/G.edgelist     the graph
data/<family>/<graph_id>/T.edgelist     its ground-truth tree (parent -> child edges, directed)
```

| Family | Graphs (all) | G | Vertices | Edges | T |
|---|---|---|---|---|---|
| `wiki` | 111 | directed article link graph induced by a category (graph ID = category name) | 1,987 - 10,135 | 18,453 - 105,827 | the category tree, built by breadth-first search from the root category down to sub-categories and articles |
| `microbiome_with_added_edges` | 182 | undirected microbial co-occurrence network of 65 people from one study | 206 - 455 | 1,617 - 3,597 | the taxonomy of the species, from the root Bacteria |
| `forsage` | 263 (20, and 243 more in `forsage_extra`) | directed graph of the events between wallets, other than registrations | 314 - 1,975 | 795 - 5,588 | the referral tree stored by the contract |

Vertex IDs are integers. The original Wikipedia titles are not included. The taxonomy label of every
microbiome vertex is in `microbiome_with_added_edges/taxonomy_maps/`.

## File format

An edge list: one `source target` pair per line.

```
# undirected
# vertices 0 1 2 3 4
0 1
0 2
...
```

- The first line says `# directed` or `# undirected`. Without it a reader must be told which.
- The optional `# vertices ...` line lists the vertices in their original order and names isolated
  vertices. The files here include it so that graphs reload exactly as they were stored (vertex and
  edge order can affect tie-breaking).
- Ground-truth trees are always directed, parent first.

`python -m helm.cli convert` builds these files from plain `source,target` CSVs.

## The families in more detail

### Microbiome (`microbiome_with_added_edges`, `microbiome_public`)

Both directories hold the same 182 graphs, `M000..M181`, with the same vertices, trees and splits. They
are built from curatedMetagenomicData 3.14 (MetaPhlAn 3 profiles, 48 studies), 65 people per graph with
one stool sample each. `microbiome_public/README.md` describes the construction and the manifests.

- `microbiome_public`: the co-occurrence graphs as built. On average 62% of the tree edges are in G.
- `microbiome_with_added_edges`: the same graphs, with every tree edge that was missing from G added to
  it. These are the graphs of the main results, and what `--dataset microbiome` runs.
  `oracle_added_edges.csv` lists how many edges were added to each graph;
  `graphs_summary_original.csv` describes the graphs before the addition.

`configs/xgb_microbiome.json` is the tuned configuration of `microbiome_with_added_edges`, and the
default for the collection `microbiome`. For `microbiome_public` pass
`--hyperparams configs/xgb_microbiome_public.json`.

### Forsage (`forsage`, `forsage_extra`)

Referral trees of the Forsage pyramid scheme (Ethereum smart contract).

- `data/forsage/F00..F19`: the 20 graphs of the paper. `manifests/forsage_train.json` = F00-F09,
  `manifests/forsage_test.json` = F10-F19. `data/forsage/build_info.json` lists the root wallet,
  |V|, |E| and split of each graph.
- `data/forsage_extra/A000..A252`: all 253 graphs other than the test graphs, built the same way, with roots disjoint from the
  test roots. `manifests/forsage_extra_train.json` lists them (collection `forsage`) for use as a
  large training set.
- G is the observed graph, T the referral tree (parent -> child). Both directed.
- The eigenvector centrality of `A118` does not converge, so its features cannot be computed. Remove it
  from `forsage_extra_train.json` before training on the extra graphs (252 remain).
- `forsage_extra` also contains the 10 training graphs, with other vertex labels: F00-F09 are A188, A206,
  A020, A125, A251, A239, A198, A147, A235 and A174. Do not pool the two directories without removing them.
- `configs/xgb_forsage.json`: XGBoost hyperparameters (Optuna best, seed 42), used by default.
- `scripts/forsage_build/`: download (Etherscan / Blockscout logs) and build scripts. The download
  scripts read the API key from the `ETHERSCAN_API_KEY` environment variable.

```
scripts/run_helm.sh --dataset forsage --output-dir runs/forsage
```

### More Wikipedia graphs (in `wiki`)

`data/wiki/` also holds 91 more category graphs (Physics, Chemistry, Statistics, ...), built the
same way and disjoint from the `wiki` test categories, for 111 in all.
`manifests/wiki_train_all.json` is the 10 graphs of `wiki_train.json` plus these 91 (101 graphs), a
larger training set for `manifests/wiki_test.json`. `wiki_train.json` and `wiki_test.json` are
unchanged.

## Sources and terms

The data keeps the terms of its sources, which differ from the GPL that covers the code.

- **Wikipedia**: link and category structure from Wikipedia, whose text is under CC BY-SA 4.0. The
  bundled files contain no article text. Please credit Wikipedia if you redistribute them.
- **Forsage**: public Ethereum event logs of the Forsage contract (via Etherscan / Blockscout).
- **Microbiome**: derived from curatedMetagenomicData 3.14, E. Pasolli et al., "Accessible, curated
  metagenomic data through ExperimentHub", Nature Methods 14, 1023-1024 (2017). Please cite that paper.
  The study behind each graph is in the `study` column of `microbiome_public/graphs_summary.csv`.
