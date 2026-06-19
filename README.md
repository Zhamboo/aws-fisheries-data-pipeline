# AWS Data Engineering Capstone — Sea Around Us Fisheries Pipeline

A serverless data-engineering pipeline on AWS that ingests global fishery-catch data, converts it to an optimized columnar format, catalogs it for discovery, and serves it for SQL analytics. Built with Amazon S3, AWS Glue, and Amazon Athena, with Python/pandas used to harmonize mismatched schemas before loading.

This project was completed for the **Large-Scale Data Architectures** course (based on the AWS Academy Data Engineering capstone).

## Problem / Objective

Build infrastructure so that analysts can query a large fisheries dataset without managing servers. The dataset ([Sea Around Us](https://www.seaaroundus.org/)) contains **561,675 rows** of yearly catch records from **1950–2018**, recording which countries caught which fish, in what volume (tonnes), and at what value (in 2010 US dollars).

The pipeline was tested with three files of differing shape — all open-seas areas, a single Pacific high-seas area, and the Fiji Exclusive Economic Zone — to confirm the design generalizes to the full dataset.

## Methods & Tools

- **AWS Cloud9** — development environment (t2.micro).
- **Python (pandas + pyarrow)** — converting CSV to **Apache Parquet** and harmonizing a schema mismatch (the EEZ file used `fish_name` / `country`, which were renamed to the canonical `common_name` / `fishing_entity` before loading).
- **Amazon S3** — storage for source data and query results.
- **AWS Glue** — a crawler (`fishcrawler`) infers schema and populates the Glue Data Catalog database (`fishdb`).
- **Amazon Athena** — SQL querying and views over the cataloged data.

## Key Results

Beyond the guided lab queries, three original analyses were written and interpreted. All figures below are reproduced from the query outputs in [`results/`](results/).

**Economic — top fishing nations by total landed value, 2010–2018** (values in 2010 US dollars):

| Rank | Country | Total landed value |
|---|---|---|
| 1 | Indonesia | ~$471.3 billion |
| 2 | China | ~$208.3 billion |
| 3 | Japan | ~$131.6 billion |
| 4 | USA | ~$128.9 billion |
| 5 | Russian Federation | ~$104.0 billion |

Indonesia's landed value over this period is more than double that of the next-highest nation in the dataset.

**Operational — highest-volume gear types** (total tonnes, all years):

| Gear type | Total catch |
|---|---|
| Purse seine | ~1.63 billion tonnes |
| Bottom trawl | ~1.60 billion tonnes |
| Pelagic trawl | ~587 million tonnes |
| Small-scale gillnets | ~303 million tonnes |

The two largest industrial methods (purse seine + bottom trawl) together account for roughly **3.2 billion tonnes**, about 5× the volume of small-scale gillnets — illustrating the scale gap between industrial and small-scale fishing.

**Industrial — catch by sector** (tonnes, 2018):

| Sector | 2018 catch |
|---|---|
| Industrial | ~81.4 million tonnes |
| Artisanal | ~25.1 million tonnes |
| Subsistence | ~2.4 million tonnes |
| Recreational | ~1.0 million tonnes |

Across 2001–2018 the industrial sector consistently lands roughly **3–4× the volume** of the artisanal sector, confirming that global fishing pressure is driven overwhelmingly by large-scale industrial operations.

## Repository Contents

```
aws-fisheries-data-pipeline/
├── README.md
├── notebooks/
│   └── fisheries_pipeline_documentation.ipynb   # full write-up: goal, steps, code, interpretations
└── results/
    ├── economic_analysis.csv      # landed value by country, 2010–2018
    ├── operational_analysis.csv   # total tonnage by gear type
    └── industrial_analysis.csv    # catch by sector by year, 2001–2018
```

The raw Sea Around Us source files are **not** included (they are large and externally licensed); only the small aggregated query outputs are committed.

## How to Reproduce

This was built in an AWS Academy lab environment. To reproduce in your own AWS account:

1. Launch a Cloud9 IDE and create two S3 buckets (a data source and a query-results bucket).
2. Download the source CSVs from Sea Around Us and convert them to Parquet with pandas (`df.to_parquet(...)`); for the EEZ file, rename `fish_name → common_name` and `country → fishing_entity` first.
3. Upload the Parquet files to the source bucket.
4. Create a Glue database (`fishdb`) and crawler, point it at the bucket, and run it to populate the Data Catalog.
5. Query the cataloged table in Athena (set the query-results bucket as the output location first).

The exact commands, SQL, and interpretations are in the notebook.

## Data Attribution

Sea Around Us data are licensed under [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). © The University of British Columbia. Pauly D., Zeller D., Palomares M.L.D. (Editors), 2020. *Sea Around Us Concepts, Design and Data* (seaaroundus.org).
