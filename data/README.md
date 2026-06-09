# Data

This folder holds both raw input files and preprocessed outputs. Raw data must be downloaded manually from external sources, then the preprocessing notebooks generate the processed files.

## Raw data sources

| Source | Files needed | Download |
|--------|-------------|----------|
| AMiner DBLP Citation Network V5 | `DBLP-citation-Feb21.txt` | [AMiner Open Academic Data](https://open.aminer.cn/open/article?id=655db2202ab17a072284bc0c) |
| AMiner DBLP Citation Network V18 | `DBLP-Citation-network-V18.jsonl` | [AMiner Open Academic Data](https://open.aminer.cn/open/article?id=655db2202ab17a072284bc0c) |
| Azimi et al. (DBLP11f dataset + queries) | `DBLP11f.txt`, `title_as_query_titles.tsv`, `deng_queries.tsv`, `deng_queries_author_judgements.txt` | [GitHub](https://github.com/azimi-marjan/Expert-Finding-Reproducibility) — access must be requested from the authors |

> **Note:** The Azimi et al. data is hosted in a linked Drive folder from their GitHub repository. You must request access from the authors to download the files.

## Expected layout

After downloading raw files and running the preprocessing notebooks:

```
data/
├── raw/                                    # Raw downloads (place here)
│   ├── DBLP-citation-Feb21.txt            # AMiner DBLP V5
│   ├── DBLP-Citation-network-V18.jsonl    # AMiner DBLP V18
│   └── DBLP11f.txt                        # Azimi et al. filtered dataset
├── dblp11f/
│   ├── title_as_query_titles.tsv          # [INPUT] Place here from Azimi et al.
│   ├── deng_queries.tsv                   # [INPUT] Place here from Azimi et al.
│   ├── deng_queries_author_judgements.txt # [INPUT] Place here from Azimi et al.
│   ├── dblp11f_documents.parquet          # [GENERATED] by preprocessing
│   ├── dblp11f_authors.parquet            # [GENERATED] by preprocessing
│   ├── deng_queries_embedded.tsv          # [GENERATED] by preprocessing
│   └── title_as_query_titles_embedded.tsv # [GENERATED] by preprocessing
└── dblp_v18/
    ├── dblp_v18_documents.parquet         # [GENERATED] by preprocessing
    └── dblp_v18_authors.parquet           # [GENERATED] by preprocessing
```

## File descriptions

### DBLP11f (687,027 documents), originally from AMiner DBLP-Citation-network V5

| File | Description |
|------|-------------|
| `dblp11f/dblp11f_documents.parquet` | Documents with metadata, author IDs, references (from DBLP V5), and 768-dim SPECTER2 proximity embeddings |
| `dblp11f/dblp11f_authors.parquet` | Author-level data including precomputed AuthorRank scores |
| `dblp11f/deng_queries_author_judgements.txt` | Ground truth relevance judgments for 17 Deng queries (TREC format) |
| `dblp11f/deng_queries_embedded.tsv` | 17 topic queries embedded with SPECTER2 ad-hoc adapter |
| `dblp11f/title_as_query_titles_embedded.tsv` | Title-as-Query queries embedded with SPECTER2 ad-hoc adapter |

### DBLP V18 (401,160 documents)

| File | Description |
|------|-------------|
| `dblp_v18/dblp_v18_documents.parquet` | Filtered documents with metadata, references, and 768-dim SPECTER2 proximity embeddings |
| `dblp_v18/dblp_v18_authors.parquet` | Author-level data including precomputed AuthorRank scores |

## Preprocessing pipeline

Run the preprocessing notebooks in the following order:

### DBLP11f

1. `notebooks/preprocessing/dblp11f/embedding.ipynb` — parses `DBLP11f.txt` and generates SPECTER2 embeddings
2. `notebooks/preprocessing/dblp11f/citation_merging.ipynb` — merges citation references from DBLP V5
3. `notebooks/preprocessing/dblp11f/citerank.ipynb` — computes CiteRank scores
4. `notebooks/preprocessing/dblp11f/authorrank.ipynb` — computes AuthorRank scores
5. `notebooks/preprocessing/dblp11f/title_as_query_embeddings.ipynb` — embeds title-as-query queries
6. `notebooks/preprocessing/dblp11f/deng_query_embeddings.ipynb` — embeds Deng topic queries

### DBLP V18

1. `notebooks/preprocessing/dblp_v18/filtering_and_embedding.ipynb` — filters raw V18 and generates SPECTER2 embeddings
2. `notebooks/preprocessing/dblp_v18/citerank.ipynb` — computes CiteRank scores
3. `notebooks/preprocessing/dblp_v18/authorrank.ipynb` — computes AuthorRank scores

## Source data references

- [AMiner DBLP Citation Networks](https://open.aminer.cn/open/article?id=655db2202ab17a072284bc0c)
- [Azimi et al. (2025) — Expert-Finding-Reproducibility](https://github.com/azimi-marjan/Expert-Finding-Reproducibility)
