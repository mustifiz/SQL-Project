# Analyzing Students’ Mental Health (SQL notebook)

This repository contains a Jupyter notebook, `notebook.ipynb`, that explores a dataset of university students' mental health measures using SQL queries. The analysis focuses on differences between international and domestic students and investigates whether length of stay relates to depression, social connectedness, and acculturative stress.

## What’s included

- `notebook.ipynb` — the main exploratory notebook with SQL queries and recommendations.
- `notebook.html` — an HTML export of the notebook (if present).
- `anaconda_projects/db/` — placeholder for database or dataset files.

## Key columns in the `students` table

The notebook uses a `students` table with these columns (as described in the notebook):

- `inter_dom` — international or domestic (student type)
- `japanese_cate` — Japanese language proficiency
- `english_cate` — English language proficiency
- `academic` — undergraduate or graduate
- `age` — age of student
- `stay` — length of stay (years)
- `todep` — total depression score (PHQ-9)
- `tosc` — total social connectedness score (SCS)
- `toas` — total acculturative stress score (ASISS)

## Purpose

The notebook demonstrates how to use SQL to:

- Inspect and preview data
- Compute summary statistics (min, max, average) for diagnostic scores
- Compare international vs domestic students
- Investigate average scores by age and length of stay for international students

It closes with recommendations to improve the well-being of international students.

## Running the notebook locally

The notebook contains SQL cells. There are two typical ways to run it locally:

1) Run in Jupyter with a SQL kernel or `ipython-sql` magic (recommended for interactive use)

   - Create and activate a Python environment (example with conda):

     ```bash
     conda create -n student_mh python=3.10 -y
     conda activate student_mh
     pip install notebook ipython-sql sqlalchemy psycopg2-binary
     ```

   - Start Jupyter:

     ```bash
     jupyter notebook
     ```

   - Open `notebook.ipynb`. If the notebook uses plain SQL cells, add the following to a code cell at the top to enable SQL magic and connect to PostgreSQL (adjust the connection URI):

     ```python
     %load_ext sql
     # Example connection string for PostgreSQL:
     # %sql postgresql://username:password@localhost:5432/database_name
     ```

   - Alternatively, convert the SQL into Python queries using SQLAlchemy if you prefer programmatic access.

2) Run the SQL directly on your PostgreSQL database

   - If you have the dataset loaded into a PostgreSQL database, you can run the queries in `notebook.ipynb` using `psql` or any SQL client.

   - Example using psql (macOS / zsh):

     ```bash
     psql -h localhost -U <username> -d <database>
     \i path/to/queries.sql
     ```

## Dependencies

- Jupyter Notebook
- ipython-sql (if running SQL magic)
- SQL database (PostgreSQL recommended) or a way to execute the SQL queries from the notebook
- Python 3.8+

You can create a minimal `requirements.txt` with:

```
notebook
ipython-sql
sqlalchemy
psycopg2-binary
```

## Notes & assumptions

- The notebook cells contain SQL statements and appear to assume a `students` table already exists in the connected database. The README does not include the dataset itself.
- If you don't have PostgreSQL locally, consider using SQLite by adapting the connection string (and adjusting SQL where necessary).

## Suggested next steps

- Add a small `data/` folder with the original CSV or a script to load the data into the database.
- Add a `requirements.txt` or `environment.yml` to reproduce the Python environment.
- Add a short script `load_data.sql` or `load_data.py` that creates the `students` table and imports the CSV for reproducibility.
- Add a brief summary of the main findings from the notebook to this README (figures, notable stats) for quick reference.

## Contact

If you want, I can: create an `environment.yml`, add a `load_data.py` script, or extract the SQL queries into a separate `queries.sql` file. Tell me which you'd prefer and I will implement it.
