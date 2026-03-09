# Import Assignment #1 result
There are two resulting object, post-quality control & normalization `Seurat Objecct` and `DEG list`, from assignment #1 needed for conduct analysis in Assignment #2. I can think of two ways to import this two object. First, run assignment #1's `.Rmd` and save this two object to directory using `saveRDS()` and call `readRDS()` in assignment #2. Second, as suggest by assignment #2 instruction, include assignmet #1 as a child section of assignment #2 (https://yihui.org/knitr/demo/child/). However, though the second way is more elegant and reproducable, the limited RAM issue with scRNA-seq will inherited by assignment #2 since it re-run whole assignment #1. Thus I will use approach 1, only save and read needed object.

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

Just realize for `.Rmd` to compile on another machine, A1's result need to be accessable via internet. And only ranked `DEGs` list is needed for A2. Thus I pushed `a1_de_result.rds` to my [repo](https://github.com/bcb420-2026/Jiaqi_Ma/blob/main/a1_result/a1_de_result.rds) and fetch it via github rather than on disk in A2 script.

# Modify DEGs ranking

multiple genes have `p_val_adj` of 0. Thus the ranking score introduced in lecture will creact tied ranking. I will use the ranking score `p_FC = (1 - p_val_adj) * avg_log2FC` I used in previous project to solve this tie.

# Thresholded over-representation analysis

Just realize I applide Thresholding in A1 when identifing DEGs, I need to modify my A1 script and result.

The origional paper, [Garze et al, 2023](https://doi.org/10.1016/j.celrep.2023.113395), didn't specify which GO category they used for annotation. But their `Figure 2c` indicate `GO:BP`. So I will also use `GO:BP`.

# Non-thresholded over-representation analysis

Barder lab's tutorial on [Run GSEA from within R](https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html) state that GSEA don't have an official R package to run it, and the enviroment set up of GSEA java seems to tedious. I will just use GSEA desktop JAVA and manually pipe data.

I'm trying to load the latest .gmt file from [barder's lab](https://download.baderlab.org/EM_Genesets/current_release/Human/symbol/Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_02_2026_symbol.gmt), but it seemingly bugged.

```
<Error Details>



---- Full Error Message ----

There were errors: ERROR(S) #:1

Parsing trouble

java.lang.RuntimeException: There were errors: ERROR(S) #:6102 ...



---- Stack Trace ----

# of exceptions: 1

------There were errors: ERROR(S) #:6102

GeneSets should have unique names. The lookup is case INsensitive. Found duplicate name: Human_GOBP_AllPathways_no_iea_March_2026.gmt#HALLMARK_P53_PATHWAY%MSIGDBHALLMARK%HALLMARK_P53_PATHWAY

...

GeneSets should have unique names. The lookup is case INsensitive. Found duplicate name: Human_GOBP_AllPathways_no_iea_March_2026.gmt#CLEAR CELL RENAL CELL CARCINOMA PATHWAYS%WIKIPATHWAYS_20260211%WP4018%HOMO SAPIENS



at org.gsea_msigdb.gsea/edu.mit.broad.genome.Errors.barfIfNotEmptyRuntime(Errors.java:77)

at org.gsea_msigdb.gsea/edu.mit.broad.genome.Errors.barfIfNotEmptyRuntime(Errors.java:63)

at org.gsea_msigdb.gsea/edu.mit.broad.genome.objects.AbstractGeneSetMatrix.initMatrix(AbstractGeneSetMatrix.java:56)

at org.gsea_msigdb.gsea/edu.mit.broad.genome.objects.DefaultGeneSetMatrix.<init>(DefaultGeneSetMatrix.java:38)

at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.GmtParser.parse(GmtParser.java:122)

at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserFactory.readGeneSetMatrixT(ParserFactory.java:716)

at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserFactory.read(ParserFactory.java:774)

at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserFactory.read(ParserFactory.java:736)

at org.gsea_msigdb.gsea/edu.mit.broad.genome.parsers.ParserWorker.doInBackground(ParserWorker.java:53)

at java.desktop/javax.swing.SwingWorker$1.call(Unknown Source)

at java.base/java.util.concurrent.FutureTask.run(Unknown Source)

at java.desktop/javax.swing.SwingWorker.run(Unknown Source)

at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(Unknown Source)

at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(Unknown Source)

at java.base/java.lang.Thread.run(Unknown Source)
```
I will use the second latest, also the one I used for GSEA assignment.