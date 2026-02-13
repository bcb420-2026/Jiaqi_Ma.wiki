# Data selection

I was initially want to investigate the dataset, [GSE121654](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/geo/query/acc.cgi?acc=GSE121654). I had come across it in a previous project, but at that time, I didn't have the opportunity to delve deeper into it. However, it's not a human dataset. So I then trying to find a human scRNA-seq dataset of similar context. I choose manually [google](https://www.google.com) instead of [GEOmetadb](https://www.bioconductor.org/packages/release/bioc/html/GEOmetadb.html), because it's easier for me to nevigate and read original publication.

My searching key words are:
* GEO
* Human
* scRNA-seq
* Brain
* Injury

Then use google tool feature to subset results within 10 years, and looking for papers published on well known press (e.g., Cell, Nature, Science, etc) for high-quality dataset. Further filter out non-human, single-condition, non-GEO, and restrict access dataset, I found two candidates:
* [GSE256493](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/geo/query/acc.cgi?acc=GSE256493) (Conditions: fetuses, adult, diseased)
* [GSE209552](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/geo/query/acc.cgi?acc=GSE209552) (Conditions: non-neurological deaths patient, traumatic brain injury)

Among them, both contain raw counts and sufficient amount of repeats. But [GSE256493](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/geo/query/acc.cgi?acc=GSE256493) seem to have too many detailed variable, including various age, location, and disease type of 118 samples that will be challenging to analyze in the scope of this assignment. Thus my final choice is [GSE209552](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/geo/query/acc.cgi?acc=GSE209552).

# Data download

I mainly reference [GEOmetadb Tutorial Chapter 3](https://bcb420-2026.github.io/Exercise_Finding_Expression_data/setting-up-geometadb.html) and [Identifier Mapping Tutorial](https://bcb420-2026.github.io/Example_Student/id_mapping/getting-data-from-geo.html) to complete datadownload. Some adjustments were made to the helper function of [Identifier Mapping Tutorial's helper function](https://github.com/bcb420-2026/Example_Student/blob/main/in_class_exercises/id_mapping/fetch_geo_supp.R) to avoid duplicated download by adding a if branch like below.

```
  # Check if directory exists AND contains files
  # if exist return invisible path
  # id not exist, carry on download
  if (dir.exists(target_path) && length(list.files(target_path)) > 0) {
    message(paste("Data found at", target_path, "- Skipping download."))
    return(invisible(target_path))
  }
```

Then I noticed [GSE209552](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/geo/query/acc.cgi?acc=GSE209552) contain samples of two different sequencing technique, scRNA-seq and bulk RNA-seq. Analyze them as a bulk without seperated treatment will likely cause significant batch effect. But since even scRNA-seq samples along contain sufficient amount of repeats (17), I decide to exclue all bulk RNA-seq samples and rely on novel higher through put scRNA-seq to take advantage of it high-resolution.

I was trying to manually record and define all GSMs that attributed to scRNA-seq, but for code elegancy and automation, I read the method section of [original paper](https://doi.org/10.1016/j.celrep.2023.113395) and noticed only scRNA-seq was conducted via `Illumina NextSeq6000` platform, [GPL24676](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/geo/query/acc.cgi?acc=GPL24676). Then I use this clue to exclude all bulk RNA-seq samples by query [GEOmetadb](https://www.bioconductor.org/packages/release/bioc/html/GEOmetadb.html).

`sc_gsm_list` object, storing all scRNA-seq GSM:
```
> sc_gsm_list
 [1] "GSM6376803" "GSM6376804" "GSM6376805" "GSM6376806" "GSM6376807" "GSM6376811" "GSM6376812" "GSM6376813"
 [9] "GSM6376814" "GSM6376815" "GSM6376816" "GSM6376817" "GSM6376818" "GSM6376819" "GSM6376820" "GSM6376821"
[17] "GSM6376822"
```

# Access data quality

* **Note:** All latter analysis is build on [Seurat](https://satijalab.org/seurat/) framework because it's currently the most prevalent comprehensive r package for scRNA-seq analysis and having good documentation. In addition, I'm refering [Heumos et al, 2023](https://doi.org/10.1038/s41576-023-00586-w) for high-level guidence on scRNA-seq analysis. [Heumos et al, 2023](https://doi.org/10.1038/s41576-023-00586-w) comes with a [notebook](https://www.sc-best-practices.org/preamble.html#references) thats is using [Python](https://www.python.org/) for implementation demonstration, but the high-level ideas were same across Python and R.

It's a nightmare trying to load downloaded data into R using [Seurat](https://satijalab.org/seurat/). [Seurat](https://satijalab.org/seurat/)'s standard `Read10X()` function for reading 10X genomics scRNA-seq data is expecting a strict [file format](https://www.10xgenomics.com/support/cn/software/cell-ranger/latest/analysis/outputs/cr-outputs-mex-matrices). But the author of [GSE256493](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/geo/query/acc.cgi?acc=GSE256493) just dump all expression data into `GSE209552_RAW.tar`, even include normalized and clustered data.

I first trying to extract all scRNA-seq data using the `sc_gsm_list` (pseudocode below, cause I don't remember the exact syntax I used):
```
#pesudocode
dest_dir <- "data/GSE209552/10x_organized"
for (gsm in sc_gsm_list) {
    initiate a new directory named gsm
    grep all file start with gsm
}
```
But it appears some GSM contains four files, and some contains five. After manual investigation, I suspect some files contain `TE` is a subset of raw count that only contain `Transposable Elements`, the interest of [original paper](https://doi.org/10.1016/j.celrep.2023.113395), counts. Then adding additional filter to only `grep` files end with `matrix`, `barcode`, and `features` (the standard 10X genomics format, also what seurat `Read10X()` function expected). Lastly successfully extract and reorganized 51 files (17 samples * 3 standard file per sample). I never thought I would spend so much time on this matter.

For metadata, it's not included in the downloaded file, thus, need to fetched from [GEOmetadb](https://www.bioconductor.org/packages/release/bioc/html/GEOmetadb.html)'s `GSM` table, `characteristics_ch1` column, extracted using code below.
```
metadata$Condition <- sub(".*condition:\\s*([^;]+).*", "\\1", metadata$characteristics_ch1, ignore.case = TRUE)
```

Lastly, insert metadata information into corresponding `Seurat object`'s metadata layer to finalize data loading.

Move to Access data quality, I didn't find a specific slides on [course quercus](https://q.utoronto.ca/courses/415975/modules) that tackle how to access a expression data's quality, so I'm going to refer [Seurat](https://satijalab.org/seurat/) workflow and [Heumos et al, 2023](https://doi.org/10.1038/s41576-023-00586-w).

The sequencing depth and coverage can be infered by the number of total amount of identifier and unique identifier. In seurat, this two into were packed into `nCount_RNA` and `nFeature_RNA` in `meta.data` layer when create `seurat object`, which is very convenience. In addition, report need to report the sample size, which is number of GSM and cells in this dataset.

So the final plot reflecting the data quality contains:
* Number of unique identifier (infer coverage)
* Number of total amount of identifier (infer depth)
* Number of samples
* Number of cells

For figure caption, I first trying to embed it into code chunk, but after knitting it, realize I can't adjust the style of font. I kind want the figure number to **Bolded**. So I swtich to in-text figure caption.

The over all statistics polt seems resonable, followed negative binomial distribution at a glance. But When I further plot the `mitochondrial transcript percentage`, one sample, `GSM637681` stand out to have significantly higher `mitochondrial transcript percentage`. My intuition is this sample is low-quality and maybe I should remove it as an outlier. But for safty, I plot the over all statistics again, pre sample this time.

Interestingly, `GSM637681` is still the sample of lowest depth and coverage. More than that, tbi group was observed to varied on depth and coverage more than control. I mean, the [original paper](https://doi.org/10.1016/j.celrep.2023.113395) is published on `Cell`, I will just assume there are no problem with their wet lab. And if this variance is due to biological difference, a hypothesis I have is the group, or term, `Traumatic Brain Injury (TBI)`, is too broad that cover different intensity and pathology just because they caused by external force. But to varify this hypothesis will be complecate, may be conduct a `differential gene expression analysis` among 12 tbi group? Oh, and the number of cells in each sample also varies.

Back to the page, my next step is to decide whether remove `GSM637681` as a outlier. I think i'm saft to do so, because the depth, coverage result aligned with `mitochondrial transcript percentage`. In addition, a potential benifit is this could slightly fix cell number imbalance between control and tbi group.

Yeah! The identifier is already `HUGO` symbol, no additional mapping needed. But some of the symbol have version nummber, I'm wondering should I trim it.
```
> head(rownames(combined_seurat))
[1] "MIR1302-2HG" "FAM138A"     "OR4F5"       "AL627309.1"  "AL627309.3"  "AL627309.2" 
```

For cleaning, I was thinking carefully about whether should I remove certain cells, inspired by [this](https://stats.stackexchange.com/questions/200534/is-it-ok-to-remove-outliers-from-data/200923) resource on quercus. I suspect `GSM637681` is contaminated but can't really verify. Then I check the [original paper](https://doi.org/10.1016/j.celrep.2023.113395) want to learn from them. What they did is remove cell of which have lower than three mean absolute deviation from the median number of reads and need to contain more than 1000 `nFeature_RNA`. This critera finally remove `9511/24621 = 38.6%` cells! Which from my perspective might be too much. 

Then I try to remove `GSM637681` and remove cells have more than `10%` mitochondrial transcript percentage, which removed `2887/24621 = 11.7%` cells, `~25%` less than [original paper](https://doi.org/10.1016/j.celrep.2023.113395)'s removal. So I guess it's safe to do so.

Update: After discuss with instructor about the difference between `scRNA-seq` and `snRNA-seq`, especially assess and interpert `Mitochondrial transcript percentage`, I felt I need a update. In short, because `snRNA-seq` only include nucleus, conceptually, the `Mitochondrial transcript percentage` should be `0%`. However, it's not the case in `GSE209552`. So I when to read their [original paper](https://doi.org/10.1016/j.celrep.2023.113395) again to see how they tackle this contradiction. But it turns out they didn't assess `Mitochondrial transcript percentage` at all, the only clue I found is in their `limitation` section they mentioned the tissue's quality is not ideal because the nature of tbi and sampled post-mortem.

# Normalization

So, [Lytal et al, 2020](https://doi.org/10.3389/fgene.2020.00041) discussed the problem with `TMM` and `RLE` normalization in `scRNA-seq`, basically is their assumption `most gene are not differentially expressed` is violated since `scRNA-seq` data is `zero-iniflated`. In addition, two normalization benchmark paper, [Ge et al, 2025](https://doi.org/10.1371/journal.pone.0335102), [Lytal et al, 2020](https://doi.org/10.3389/fgene.2020.00041) all used the simple library size normalization as baseline, and the [original paper](https://doi.org/10.1016/j.celrep.2023.113395) is also using library size normalization. So I will just stick with simple library size normalization. There are some advance distribution based normalization like `scnorm`, `sctransform`, `scran` developed specifially for `scRNA-seq`, but I'm too lazy to learn, and seurat's simple library size normalization is so eazy to use.

```
combined_seurat <- NormalizeData(combined_seurat, normalization.method = "LogNormalize", scale.factor = 10000)
```

Ok, now the visualization difference between `bulk RNA-seq` and `scRNA-seq` bothered me. For `bulk RNA-seq` simply plot the `GSMs` on X-axis and expression level, count or normalized count, on Y-axis. But for `scRNA-seq` should I plot `GSMs` on X-axis or randomlly select some cells to plot on X-axis. I think I sould randomlly select cells to plot on X-axis, since my normalization is divide the count of a gene my the sum of read of a cell and then log normalized it. In that case, a `GSMs` don't really have a expression level of a gene. I can't simply add up all normalized expression level of a gene cause `log(a) + log(b) = log(ab)`, it's not biologically meaningfull. Maybe I can use the `pseudobulk` idea, which is basicall average up all cells' count of a given GSMs and treat them as a bulk RNA-seq, then I can plot them same as `bulk RNA-seq`. But indeed, I think the best way is to plot `all` cells on X-axis, but my laptop will definitely crash.

Find out average log-transformed count don't make biologicall sense too, cause averaging them is just `(log(a) + log(b))/2` also involved `+` operation. I will just randomly pick one cell from each `GSM`.

Weird bug again
```
> # 2. Extract Pre-Normalization Data (Raw Counts)
> # Pull the raw counts matrix, convert to dense matrix, then dataframe
> raw_matrix <- as.matrix(GetAssayData(single_cell_seurat, layer = "counts"))
Error in (function (cond) :

error in evaluating the argument 'x' in selecting a method for function 'as.matrix': GetAssayData doesn't work for multiple layers in v5 assay.
```
This github issue (https://github.com/satijalab/seurat/issues/8304) has solved this problem, basiclly seurat's version conflict.

R crashed when trying to convert `dgCMatrix` to `data.frame`. I will just leave final result as `dgCMatrix`, they are basically same for repesent expression matrix.

Due to memory constrain, R frequently crashed. I will switch to my PC instead on on laptop.

To generate `MDS` plot, I need to run `seurat::RunPCA`, but this function crashed R **every time**. I'm not sure if it's still memory issue, I checked the task manager while running, the memory is not fully loaded. I will try load the resulting seurat object only.

Yes, it's memory issue, finally solved by only scale the top 2000 gene defined by `seurat::FindVariableFeatures()` fcuntion and only send those 2000 gene to PCA

# DE analysis 

I start to regret, `sc/snRNA-seq` is way differ from `bulk RNA-seq` than I expect, nearly every step need some adjustment. None of the resource I refer to talk about quasi-likelihood model and Biological Coefficient of Variance (BCV) plot in their DE analysis, but just calling some magic function yield a DE list. And the [DE tutorial](https://bcb420-2026.github.io/Example_Student/differential_expression/edger_dataset2.html) is using `edgeR`, I have totally no idea about how to integrate `seurat` with `edgeR`. I even doubt if they are integratable.