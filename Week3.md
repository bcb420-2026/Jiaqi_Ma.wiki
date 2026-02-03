### 1. Objective

***
1.1 follow and complete [GEOmetadb tutorial](https://bcb420-2026.github.io/Exercise_Finding_Expression_data/)\
1.2 Explore potential dataset for BCB20

### 2. Estimate duration

***
3 hours

### 3. Progress

***
3.1 Understand GEO datatype\
3.2 setup GEOmetadb package\
3.3 First time encounder SQL/SQLite, learn about SQL basic following this [video](https://www.youtube.com/watch?v=7S_tz1z_5bA)\
3.4 Exploring Platforms (GPL)\
3.5 finding scRNA-seq & brain data\
&nbsp;&nbsp;&nbsp;&nbsp; Note: when running [GEOmetadb tutorial 5.5](https://bcb420-2026.github.io/Exercise_Finding_Expression_data/finding-datasets-of-interest.html#require-a-minimum-number-of-samples-per-series)
```
num_series <- dbGetQuery(con, paste(
  "select * from gsm where series_id in ('",
  paste(series_of_interest, collapse = "','"), "')", sep = ""))
```
&nbsp;&nbsp;&nbsp;&nbsp; Hangs too long (15 + min). So change query within gse_gsm instead by running
```
# 1. Construct the query using the lightweight 'gse_gsm' table
sql_fast <- paste0(
  "SELECT gse, count(*) as sample_count ", 
  "FROM gse_gsm ", 
  "WHERE gse IN ('", paste(series_of_interest, collapse = "','"), "') ", 
  "GROUP BY gse"
)

# 2. Run query
series_counts <- dbGetQuery(con, sql_fast)
```
