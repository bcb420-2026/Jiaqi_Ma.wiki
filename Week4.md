### 1. Objective

***
1.1 follow and complete [Identifier Mapping tutorial](https://bcb420-2026.github.io/Example_Student/id_mapping/index.html)

### 2. Estimate duration

***
3 hours

### 3. Progress

***
3.1 Follow [Chapter 4](https://bcb420-2026.github.io/Example_Student/id_mapping/biomart-step-by-step.html) step by step\

3.2 When trying [Chapter 5](https://bcb420-2026.github.io/Example_Student/id_mapping/worked-examples-with-beforeafter-tables.html) example `GSE23397`, In step `5.1.1` the sctipt
```
fetch_geo_supp(gse = params$gse)
```
returned
```
Error: object 'params' not found
```
After some investigation, I found the object `params` is knitted at the top of this [file](https://github.com/bcb420-2026/Exercise_identifier_mapping/blob/main/05-worked-examples.Rmd) when knit the whole book  rather than created by r script. So I create the `param` object manually by:
```
params <- list(
  gse = "GSE233947", 
  file_grep = "\\.txt.gz$|\\.tsv.gz$|\\.csv.gz$"
)
```

### 4. Link to work script

***
[Link](https://github.com/bcb420-2026/Jiaqi_Ma/tree/main/Week4)