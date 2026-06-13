# Data Engineering Practical Assessment (PySpark)

## Description

This repository contains the solution to a practical Data Engineering assessment using PySpark in a Google Colab environment.

The goal of this exercise is to process a dataset of educational centers in Madrid, perform DataFrame transformations, statistical calculations, ranking, and export results in different formats.

## Data Processing Steps

- Loading a JSON dataset
- Converting data types (coordinates to double)
- Handling missing values
- Computing group averages by `centro_titularidad`
- Calculating Euclidean distance from group averages
- Ranking records by proximity to the group mean
- Selecting the most representative record per group

## Generated Outputs

The final results were exported in three formats:

- Parquet: `/tmp/resultado_centros.parquet`
- JSON: `/tmp/resultado_centros.json`
- CSV (pipe-separated `|`): `/tmp/resultado_centros.csv`

## Repository Structure

- `notebook.ipynb` → Full PySpark solution notebook
- `resultado_centros.parquet/` → Spark Parquet output (columnar format)
- `resultado_centros.json/` → JSON output
- `resultado_centros.csv/` → CSV output

## Tools Used

- Python 3
- Apache Spark (PySpark)
- Google Colab
- Spark SQL functions

## Technical Note

Parquet was chosen as the most efficient format for large-scale data processing due to its columnar storage, compression, and fast query performance.

JSON and CSV were used as alternative export formats for interoperability and data visualization.

## Author

Data Engineering Practical Assessment
