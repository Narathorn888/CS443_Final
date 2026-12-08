# Raw Data Sources — CS443 Cinema & Streaming Data Warehouse Project

**Download Date:** December 7, 2026 (2569 BE)

All primary datasets in this directory are real, publicly available datasets. No synthetic data is disguised as real data. Where an auxiliary table is generated in Python for Slowly Changing Dimension (SCD Type 2) demonstration (`movie_tier_history`), it is explicitly documented in the notebook and stored separately in the warehouse build process.

---

## 1. MovieLens Latest Small (`ml-latest-small`)
- **Files:** `ml-latest-small/ratings.csv` (100,836 rows), `ml-latest-small/movies.csv` (9,742 rows), `ml-latest-small/links.csv` (9,742 rows), `ml-latest-small/tags.csv` (3,683 rows)
- **Format:** CSV
- **Time Span:** March 29, 1996 – September 24, 2018
- **URL:** https://grouplens.org/datasets/movielens/ (Direct archive: https://files.grouplens.org/datasets/movielens/ml-latest-small.zip)
- **License:** GroupLens Research License (Free for non-commercial research and educational use; attribution required).
- **APA 7th Citation:**
  Harper, F. M., & Konstan, J. A. (2015). The MovieLens datasets: History and context. *ACM Transactions on Interactive Intelligent Systems (TiiS)*, 5(4), 1–19. https://doi.org/10.1145/2827872

## 2. TMDB 5000 Movie Dataset
- **Files:** `tmdb_5000_movies.csv` (4,803 rows)
- **Format:** CSV (with nested JSON-formatted metadata columns)
- **URL:** https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata (Mirror used for reproducible download: https://raw.githubusercontent.com/rengalv/Movies-Data-Analysis-Grab-a-Popcorn/master/tmdb_5000_movies.csv)
- **License:** CC0: Public Domain (Kaggle / The Movie Database metadata)
- **APA 7th Citation:**
  The Movie Database (TMDB). (2017). *TMDB 5000 movie dataset* [Data set]. Kaggle. https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata

## 3. Academy Awards / Oscar Nominations JSON
- **Files:** `oscar-nominations.json` (10,568 nomination records)
- **Format:** JSON
- **Time Span:** 1927/28 – Present
- **URL:** https://github.com/delventhalz/json-nominations
- **License:** Open Source (GitHub repository `delventhalz/json-nominations`)
- **APA 7th Citation:**
  Delventhal, Z. (2023). *JSON nominations: Academy Award nominations and winners* [Data set]. GitHub. https://github.com/delventhalz/json-nominations
