# 🎬 DATA 225 Lab 1: Relational Database for The Movies Dataset

Group 11 lab for **DATA 225: Database Systems for Analytics** at San José State University (SJSU).

The lab takes the Kaggle **The Movies Dataset** (movie metadata, cast, crew, keywords, ratings), cleans and normalizes it into separate tables, and migrates it into **MySQL**. It then demonstrates SQL queries, stored procedures and triggers on the result.

## 📂 Contents

| Path | Description |
|---|---|
| `preprocessed_*.csv` | Cleaned, normalized tables: movies metadata, crew, genre, keywords, links, production companies/countries, spoken languages, ratings |
| `SQL migration/migration.py` | Infers column types from a CSV and creates the matching MySQL table |
| `SQL migration/Migrate data.py` | Loads the cleaned movies metadata into MySQL |
| `SQL migration/migration_metadata.py` | Generic CSV → MySQL row loader |
| `Query.sql` | Analytical and CRUD queries (top-revenue films, genre joins, counts, `CASE` classification, …) |
| `procedures.sql` | Stored procedures such as `add_movie`, `update_movie_revenue`, `delete_movie` |
| `trigger.sql` | Triggers for audit logging, rating-change logging, and blocking deletion of released movies |
| `Report.pdf` | Full lab report |

## 🛠️ Tech stack

Python · pandas · PyMySQL · MySQL

## 🚀 Running it

1. Create a MySQL database called `The_Movies_Dataset`.
2. Update the connection settings (`host`, `user`, `password`) in the scripts under `SQL migration/`.
3. Create the tables, then load the data:
   ```bash
   pip install pymysql
   python "SQL migration/migration.py"
   python "SQL migration/Migrate data.py"
   ```
4. Run `procedures.sql`, `trigger.sql` and `Query.sql` in MySQL Workbench or the `mysql` CLI.

## 📊 Dataset

[The Movies Dataset on Kaggle](https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset): metadata for about 45,000 films, plus a ratings subset.
