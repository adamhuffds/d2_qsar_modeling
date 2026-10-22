# D2 Receptor Bioactivity Ingestion Pipeline

A data ingestion and exploratory analysis pipeline for human D2 dopamine receptor (CHEMBL217) bioactivity data sourced from the ChEMBL REST API. This project demonstrates multi-endpoint API integration, relational data modeling with idempotent loads, and exploratory analysis of pharmaceutical bioactivity data.

## Project Structure

    d2_receptor_pipeline/
    |
    ├── notebooks/
    │   ├── 01_eda.ipynb             # Exploratory data analysis
    │   └── 02_preprocessing.ipynb   # Filtering, deduplication, RDKit features (Phase 2, in progress)
    |
    ├── pipeline/
    │   ├── etl.py                   # ChEMBL data ingestion pipeline
    │   ├── schema.sql               # PostgreSQL schema definition
    │   └── test_api.py              # ChEMBL API connectivity check
    |
    ├── .env.example                 # Template for database credentials (copy to .env, which is gitignored)
    ├── .gitignore
    ├── requirements.txt             # Python dependencies
    └── readme.md

## Stack

- **Python**: core pipeline language
- **requests**: ChEMBL REST API calls
- **SQLAlchemy 2.0**: PostgreSQL connection and query layer
- **PostgreSQL**: relational storage for compounds, assays, and bioactivity
- **pandas**: data loading and analysis
- **matplotlib / seaborn**: visualization

## Data Sources

| Source | Endpoint | Data Retrieved |
|--------|----------|----------------|
| ChEMBL Activity API | `/activity` | IC50 values, assay metadata, standard relations |
| ChEMBL Molecule API | `/molecule` | Lipinski descriptors, SMILES, compound names |

ChEMBL REST API docs: https://www.ebi.ac.uk/chembl/api/data/docs

## Pipeline

### 1. Schema creation

```bash
psql -U your_user -d d2_qsar -f pipeline/schema.sql
```

Creates a `qsar` schema with three tables:
- `qsar.compounds`: unique compounds with Lipinski descriptors, keyed on ChEMBL molecule ID
- `qsar.assays`: assay metadata, keyed on ChEMBL assay ID
- `qsar.bioactivity`: IC50 measurements linking compounds and assays, keyed on ChEMBL activity ID

Each table stores ChEMBL's own identifier in a `UNIQUE` column alongside its internal primary key. This is what makes the load idempotent (see below).

### 2. Data ingestion

```bash
python pipeline/etl.py
```

The ETL pipeline:
1. Fetches all IC50 records for CHEMBL217 from the ChEMBL activity endpoint (paginated, 100 records/page)
2. Extracts unique compound IDs and batch-fetches Lipinski descriptors from the molecule endpoint
3. Upserts compounds, assays, and bioactivity records with `INSERT ... ON CONFLICT DO NOTHING` on each table's ChEMBL ID
4. Stores raw IC50 values, pIC50 (where provided by ChEMBL), and standard relation (`=`, `>`, `<`)

**Idempotent by design:** re-running the pipeline never duplicates rows. Records already in the database are skipped, and only records newly added to ChEMBL are inserted. The run log reports inserted, already-present, and skipped counts for bioactivity.

### 3. Exploratory analysis

Open `notebooks/01_eda.ipynb` in Jupyter. It reads directly from PostgreSQL, so no intermediate files are needed.

## Setup

```bash
# Clone and set up environment
git clone https://github.com/adamhuffds/d2_receptor_pipeline
cd d2_receptor_pipeline
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Configure database credentials
cp .env.example .env
# edit .env with your PostgreSQL credentials

# Create the database and schema, then run the ETL
createdb -U your_user d2_qsar
psql -U your_user -d d2_qsar -f pipeline/schema.sql
python pipeline/etl.py

# Launch notebook
jupyter notebook
```

## Dataset Summary

Figures below are from the snapshot analyzed in `01_eda.ipynb` (loaded May 18, 2026). ChEMBL keeps growing, so a fresh run pulls slightly more: 1,585 records, 1,281 compounds and 204 assays as of October 2026.

| Metric | Value |
|--------|-------|
| Total IC50 records | 1,580 |
| Unique compounds | 1,279 |
| Unique assays | 201 |
| Records with pIC50 | 1,091 |
| pIC50 mean | 6.81 |
| pIC50 std | 1.22 |

## Key EDA Findings

- pIC50 is approximately normally distributed (mean 6.81, std 1.22), well suited for regression modeling
- Lipinski descriptors are consistent with CNS drug-like compounds: low PSA (mean 54.5 Å²) and low HBD (mean 1.04) support blood-brain barrier penetration
- Individual descriptor correlations with pIC50 are near zero, so structural features (Morgan fingerprints) and nonlinear models are worth testing
- ~31% of records lack pIC50 due to censored measurements (`>`, `<`) or implausible values; these are documented for preprocessing
- The data mixes binding (920), functional (534), and ADMET (126) assays. ADMET records are not potency measurements and will be excluded

## Status

**Phase 1 complete:** ChEMBL ingestion pipeline (idempotent) and exploratory data analysis.

**Phase 2 in progress:** preprocessing (filtering, deduplication, RDKit Morgan fingerprints) is drafted in `02_preprocessing.ipynb`. QSAR modeling is next.

## Author

Adam Huff — [github.com/adamhuffds](https://github.com/adamhuffds)
