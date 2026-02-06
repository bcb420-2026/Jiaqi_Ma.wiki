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
&nbsp;&nbsp;&nbsp;&nbsp; Hangs too long (15 + min). So change query within gse_gsm instead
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
&nbsp;&nbsp;&nbsp;&nbsp; However, the code above returned 10 entry instead of 8 entry I expect based on [GEOmetadb tutorial 5.5](https://bcb420-2026.github.io/Exercise_Finding_Expression_data/finding-datasets-of-interest.html#require-a-minimum-number-of-samples-per-series)
```
> subset(series_counts, sample_count > 6)
         gse sample_count
1  GSE201337           48
2  GSE202601           16
3  GSE207094           45
4  GSE212702           84
5  GSE222982           10
7  GSE227276           30
8  GSE231560           15
9  GSE235755           11
10 GSE252379           10
```
&nbsp;&nbsp;&nbsp;&nbsp; After searching, I found [This webpage](https://www.r-bloggers.com/2010/01/samples-per-seriesdataset-in-the-ncbi-geo-database/) noting the `series_id` of `gsm` table will be in form of `GSE99998,GSE99999` if it's attributed to two study, thus the script on [GEOmetadb tutorial 5.5](https://bcb420-2026.github.io/Exercise_Finding_Expression_data/finding-datasets-of-interest.html#require-a-minimum-number-of-samples-per-series) will loss `gsm`s which attributed to multiple study.

### 4. Link to work script

***
[Link](https://github.com/bcb420-2026/Jiaqi_Ma/tree/main/Week3)