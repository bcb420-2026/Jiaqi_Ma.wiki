# Import Assignment #1 result
There are two resulting object, post-quality control & normalization `Seurat Objecct` and `DEG list`, from assignment #1 needed for conduct analysis in Assignment #2. I can think of two ways to import this two object. First, manually run assignment #1's `.Rmd` and save this two object to directory using `saveRDS()` and call `readRDS()` in assignment #2. Second, as suggest by assignment #2 instruction, include assignmet #1 as a child section of assignment #2 (https://yihui.org/knitr/demo/child/). However, though the second way is more elegant and reproducable, the limited RAM issue with scRNA-seq will inherited by assignment #2 since it re-run whole assignment #1. Thus I will use approach 1, manually save and read needed object.

```
# At the end of `A1_JiaqiMa.Rmd`
# Set the working directory to the parent directory of A1 and A2
setwd("~/projects/Jiaqi_Ma")

# Create a new directory storing the resulting object of A1
dir.create("a1_result", showWarnings = FALSE)

# Save resulting object
saveRDS(combined_seurat_filtered, file = "a1_result/a1_seurat_result.rds")
saveRDS(Condition_DE_list, file = "a1_result/a1_de_result.rds")
```

# Introduction to Assignment #1