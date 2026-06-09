# Expert Finding

Code for the master's thesis *"Expert Finding"* (Linköping University, 2026).

Implements and evaluates four expert finding methods on academic citation networks: a semantic vector retrieval baseline using SPECTER2 embeddings, plus three graph-augmented variants (co-authorship, citation, combined).

## Repository Structure

```
notebooks/
├── preprocessing/       # Data preprocessing (from raw downloads to processed parquets)
├── prediction/
│   ├── dblp11f/
│   │   ├── sensitivity_analysis/   # Phase 1: hyperparameter sweeps
│   │   ├── loocv/                  # Phase 2a: leave-one-out cross-validation
│   │   ├── topic_as_query/         # Phase 2b: predictions (Deng queries)
│   │   └── title_as_query/         # Phase 2b: predictions (title-as-query)
│   └── dblp_v18/
│       └── title_as_query/         # Phase 2b: predictions on DBLP V18
├── evaluation/          # Multi-Signal Evaluation (LLM-as-a-Judge, AuthorRank, CiteRank)
└── plots/               # Figure generation
data/                    # Raw and processed dataset files (see data/README.md)
results/                 # Output CSVs from prediction notebooks
```

## Setup

### 1. Clone and install dependencies

```bash
git clone <repo-url>
cd expert-finder-open-source
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Download raw data

The raw data must be obtained from external sources before running the preprocessing pipeline. See [`data/README.md`](data/README.md) for download instructions and required files.

### 3. Run notebooks

Run in this order:

1. **Preprocessing** — `notebooks/preprocessing/` (generates processed parquets and query embeddings from raw data)
2. **Prediction** — `notebooks/prediction/` (generates result CSVs)
3. **Evaluation** — `notebooks/evaluation/` (computes metrics, requires LLM API)
4. **Plots** — `notebooks/plots/` (generates figures)

## LLM-as-a-Judge (Evaluation Notebooks)

The evaluation notebooks use an OpenAI-compatible API for the LLM-as-a-Judge component. Set the following environment variables before running:

```bash
export LLM_BASE_URL="https://api.openai.com/v1"   # or any compatible endpoint
export LLM_API_KEY="your-api-key"
```

The code uses the `openai` Python package as a generic client, we used an internal Ericsson endpoint. The model used in the thesis for LLM-as-a-Judge was DeepSeek-V3.2.

## Datasets

Two datasets derived from AMiner DBLP Citation Networks:

- **DBLP11f** (687,027 documents) — subset of DBLP V5 filtered by Azimi et al., enriched with citations and SPECTER2 embeddings
- **DBLP V18** (401,160 documents) — filtered subset of DBLP V18 with complete citation network and SPECTER2 embeddings

## License

MIT, see [LICENSE](LICENSE) for details.
