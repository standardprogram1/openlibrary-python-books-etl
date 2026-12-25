# Open Library Python Books Dataset Pipeline

Jupyter notebook (`pandas`, `requests`) that paginates the Open Library Search API (`q=python`, pages 1–67), cleans nested fields, and exports a **6,652 × 4** dataset (`openlibrary_python_books.csv`).

## Schema
- `title`: Book title
- `author_name`: Author list flattened to a comma-separated string (`""` if missing)
- `first_publish_year`: Integer publication year (`0` if missing)
- `edition_count`: Number of editions

## Dataset
Published on Kaggle - https://www.kaggle.com/datasets/omthorve/open-library-python-books-dataset

## Notes & Limitations
- Search results include non-English and loosely matched entries (e.g., `Filmgenres Komödie`), so downstream filtering is recommended before modeling.
- Missing `first_publish_year` values are imputed as `0` rather than `NaN` to preserve integer dtype.
