<div align="center">

# 🗽 NYC 311 Service Requests — Data Pipeline

### An end-to-end data project: gathering → cleaning → EDA → visualization

![Status](https://img.shields.io/badge/status-in%20progress-yellow)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![DuckDB](https://img.shields.io/badge/engine-DuckDB-FFF000?logo=duckdb&logoColor=black)
![Data Source](https://img.shields.io/badge/data-NYC%20Open%20Data-orange)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

</div>

---

## 📖 Overview

This project builds a complete analytics pipeline on **NYC's 311 Service Requests** dataset — the public system New Yorkers use to report non-emergency issues (noise complaints, potholes, broken heating, illegal parking, and more).

The dataset is large, real-world, and genuinely messy: **~21.7 million rows, 41 columns**, collected over years by different agencies entering data in inconsistent ways. That makes it a solid end-to-end case study for the full data lifecycle — not just a toy CSV.

```
Data Gathering  →  Data Cleaning  →  EDA  →  Data Visualization
   ✅ Done          ✅ Done         ⏳ Next    ⏳ Next
```

---

## 🧭 Pipeline Architecture

```mermaid
flowchart LR
    A[📥 NYC Open Data<br/>311 CSV Export] --> B[📦 Convert to Parquet]
    B --> C[🔎 Data Assessment<br/>DESCRIBE / SUMMARIZE]
    C --> D[🧼 Data Cleaning<br/>DuckDB]
    D --> E[📊 EDA<br/>planned]
    E --> F[📈 Visualization<br/>planned]

    D --> D1[🕳️ Incompleteness]
    D --> D2[✅ Validity]
    D --> D3[🎯 Accuracy]
    D --> D4[🔤 Consistency]

    style A fill:#e8f5ff,stroke:#2c5364
    style B fill:#e8f5ff,stroke:#2c5364
    style C fill:#eafaf1,stroke:#11998e
    style D fill:#eafaf1,stroke:#11998e
    style E fill:#fff4e0,stroke:#e0a800,stroke-dasharray: 4 4
    style F fill:#fff4e0,stroke:#e0a800,stroke-dasharray: 4 4
```

---

## 📊 Dataset

| | |
|---|---|
| **Source** | [NYC Open Data — 311 Service Requests](https://opendata.cityofnewyork.us/) |
| **Coverage** | 2020 → present *(2010–2019 is a separate historical file)* |
| **Volume** | ~21.7 million rows · 41 columns |
| **Format** | Raw CSV → converted to Parquet for fast columnar querying |
| **License** | Public domain (NYC Open Data) |

The data is collected by NYC's 311 phone/online service and published daily. Because it's entered by different agencies over many years, it carries the usual real-world scars: missing values, inconsistent casing, placeholder text (`'N/A'`, `'Unspecified'`), and implausible dates.

---

## 🛠️ Tech Stack

| Stage | Tools |
|---|---|
| Gathering | NYC Open Data (CSV export) |
| Storage | Parquet (columnar, compressed) |
| Processing / Cleaning | **DuckDB** (SQL, in-process OLAP engine) |
| Language | Python (pandas, DuckDB Python API) |
| EDA *(planned)* | pandas, DuckDB SQL |
| Visualization *(planned)* | Streamlit / Plotly |

---

## 🧼 Data Cleaning — What Was Done

Cleaning was organized around four data-quality dimensions, each handled column-by-column following a consistent **Find → Fix → Verify** rhythm:

| Dimension | Emoji | What it covers | Examples fixed |
|---|---|---|---|
| **Incompleteness** | 🕳️ | Missing / null values | `Closed Date`, `Incident Zip`, `BBL`, `Council District`, Lat/Long |
| **Validity** | ✅ | Values that don't conform to expected rules | Literal `'N/A'` text, junk agency code `'3-1-1'` |
| **Accuracy** | 🎯 | Values that are valid in format but factually wrong | `Closed Date` earlier than `Created Date`, dates from the 1890s / far future |
| **Consistency** | 🔤 | Same value represented differently | Mixed casing across address/location fields, `"Precinct 5"` vs `5` |

Key techniques used:
- **Median-based date imputation** with explicit `is_*_estimated` flag columns, so imputed values are always traceable
- **Sentinel dates** (`9999-12-31`) for genuinely open/unresolved cases, instead of leaving nulls that break downstream tooling
- **Mode imputation** for categorical/geographic codes (`Incident Zip`, `Council District`, `BBL`)
- **Borough-level average imputation** for coordinates — a same-borough estimate beats a citywide one
- **Column drops** for fields that were >99% missing, rather than fabricating data for them
- **String normalization** (title-casing) applied across free-text address/location fields in a single pass

📓 Full cleaning notebook: [`NYC_311_Data_Cleaning.ipynb`](./NYC_311_Data_Cleaning.ipynb)

---

## 🚧 Project Status

- [x] **Data Gathering** — raw CSV pulled from NYC Open Data
- [x] **Data Cleaning** — incompleteness, validity, accuracy, and consistency issues resolved in DuckDB; cleaned dataset exported to Parquet
- [ ] **Exploratory Data Analysis (EDA)** — *in progress next*: complaint trends over time, borough/agency breakdowns, resolution-time analysis
- [ ] **Data Visualization** — *planned*: interactive dashboard (borough heatmaps, complaint-type trends, agency performance)

> This README will be updated as EDA and visualization work lands.

---

## 📁 Project Structure

```
nyc-311-data-pipeline/
├── data/
│   ├── raw/                              # original CSV from NYC Open Data
│   ├── 311_data_file.parquet             # raw data converted to Parquet
│   └── NYC_311_Cleaned_Dataset.parquet   # cleaned output
├── notebooks/
│   └── NYC_311_Data_Cleaning.ipynb       # data gathering → cleaning pipeline
├── eda/                                  # ⏳ coming next
├── dashboard/                            # ⏳ coming next
└── README.md
```

---

## ▶️ Getting Started

```bash
# clone the repo
git clone <your-repo-url>
cd nyc-311-data-pipeline

# install dependencies
pip install duckdb pandas numpy jupyter

# launch the cleaning notebook
jupyter notebook notebooks/NYC_311_Data_Cleaning.ipynb
```

The notebook converts the raw CSV into Parquet, profiles it with DuckDB's `DESCRIBE`/`SUMMARIZE`, and runs the full cleaning pipeline against a persistent `nyc_clean` table — leaving the original raw file untouched.

---

## 🗺️ Roadmap

1. ✅ Gather raw data from NYC Open Data
2. ✅ Clean and standardize the dataset (DuckDB)
3. ⏳ Exploratory Data Analysis — trends, distributions, correlations
4. ⏳ Build an interactive visualization layer
5. ⏳ (Stretch) Publish a public dashboard

---

## 📄 License

This project uses public data from [NYC Open Data](https://opendata.cityofnewyork.us/), which is released under NYC's open data terms. Project code is released under the [MIT License](LICENSE).

---

<div align="center">

**Built as a full-cycle data pipeline project** — from raw government data to (eventually) an interactive dashboard.

</div>