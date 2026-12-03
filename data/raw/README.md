# data/raw

The full raw extract (24 monthly Parquet files, 7,113,356 rows) is not committed because it is far larger than GitHub allows (files over 100 MB are blocked).

- **Full data:** NYC 311 Service Requests (ID `erm2-nwe9`): https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9
- **Re-create it:** run notebook Step 2.1. It downloads Jan 2024 – Dec 2025 month by month through the SODA API into this folder and skips months that already exist.
- **Sample:** running the notebook also writes `sample_raw_311_2024_2025.csv` here (seeded, 834 rows per month) so the raw format can be inspected without the full download.
