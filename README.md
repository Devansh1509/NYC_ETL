ETL Pipeline Notebook (Unity Catalog)
==================================

1. Create Catalog `main`, Schema `nyc_taxi`, and Volume `raw_data` in Databricks.
2. Upload CSVs to: /Volumes/main/nyc_taxi/raw_data/
3. Import this notebook into Databricks (Workspace -> Import -> File).
4. Attach to a cluster and run all cells.
5. Results: Unity Catalog tables created: 
   - main.nyc_taxi.dim_vendor
   - main.nyc_taxi.dim_date
   - main.nyc_taxi.dim_passenger
   - main.nyc_taxi.fact_trips

Post creating this prototype , next steps include using Devin to implement:
1. Incremental Load from github repo/Catalog(To be tested if it can be done via github repo).
2. SCD from scd 1 to scd 2
3. To be decided
