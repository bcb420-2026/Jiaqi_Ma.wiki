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

The result of GSEA is kinda odd, I don't know how to interpre them. The top 20 pathway of either regulation direction is shown below.
```
# Up-reg in control
<html>
1 | DETECTION OF STIMULUS INVOLVED IN SENSORY PERCEPTION%GOBP%GO:0050906 | Details ... | 46 | 0.63 | 2.13 | 0.000 | 0.009 | 0.021 | 2246 | tags=46%, list=15%, signal=53%
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
2 | DETECTION OF CHEMICAL STIMULUS INVOLVED IN SENSORY PERCEPTION%GOBP%GO:0050907 | Details ... | 20 | 0.75 | 2.09 | 0.000 | 0.013 | 0.061 | 2088 | tags=60%, list=14%, signal=69%
3 | EXPRESSION AND TRANSLOCATION OF OLFACTORY RECEPTORS%REACTOME%R-HSA-9752946.3 | Details ... | 22 | 0.73 | 2.06 | 0.000 | 0.014 | 0.097 | 2088 | tags=55%, list=14%, signal=63%
4 | SENSORY PERCEPTION OF SMELL%GOBP%GO:0007608 | Details ... | 24 | 0.71 | 2.05 | 0.000 | 0.012 | 0.109 | 3025 | tags=63%, list=20%, signal=78%
5 | CALCIUM-DEPENDENT CELL-CELL ADHESION VIA PLASMA MEMBRANE CELL ADHESION MOLECULES%GOBP%GO:0016339 | Details ... | 31 | 0.62 | 1.91 | 0.000 | 0.102 | 0.702 | 3605 | tags=71%, list=23%, signal=93%
6 | ASSEMBLY AND CELL SURFACE PRESENTATION OF NMDA RECEPTORS%REACTOME%R-HSA-9609736.5 | Details ... | 19 | 0.69 | 1.88 | 0.001 | 0.129 | 0.844 | 1745 | tags=42%, list=11%, signal=47%
7 | MOTILE CILIUM ASSEMBLY%GOBP%GO:0044458 | Details ... | 44 | 0.56 | 1.88 | 0.000 | 0.115 | 0.854 | 3089 | tags=48%, list=20%, signal=60%
8 | CARDIAC MUSCLE CELL ACTION POTENTIAL INVOLVED IN CONTRACTION%GOBP%GO:0086002 | Details ... | 31 | 0.60 | 1.86 | 0.002 | 0.132 | 0.917 | 2175 | tags=48%, list=14%, signal=56%
9 | DETECTION OF ABIOTIC STIMULUS%GOBP%GO:0009582 | Details ... | 58 | 0.53 | 1.86 | 0.000 | 0.121 | 0.924 | 2246 | tags=33%, list=15%, signal=38%
10 | GPCRS CLASS A RHODOPSIN LIKE%WIKIPATHWAYS_20250810%WP455%HOMO SAPIENS | Details ... | 78 | 0.50 | 1.84 | 0.000 | 0.126 | 0.947 | 2185 | tags=33%, list=14%, signal=39%
11 | DETECTION OF EXTERNAL STIMULUS%GOBP%GO:0009581 | Details ... | 54 | 0.53 | 1.84 | 0.002 | 0.116 | 0.950 | 2246 | tags=33%, list=15%, signal=39%
12 | CATECHOL-CONTAINING COMPOUND METABOLIC PROCESS%GOBP%GO:0009712 | Details ... | 15 | 0.70 | 1.84 | 0.005 | 0.115 | 0.957 | 3131 | tags=73%, list=20%, signal=92%
13 | OLFACTORY SIGNALING PATHWAY%REACTOME%R-HSA-381753.8 | Details ... | 27 | 0.61 | 1.82 | 0.002 | 0.130 | 0.982 | 2088 | tags=48%, list=14%, signal=56%
14 | CATECHOLAMINE METABOLIC PROCESS%GOBP%GO:0006584 | Details ... | 15 | 0.70 | 1.81 | 0.003 | 0.130 | 0.988 | 3131 | tags=73%, list=20%, signal=92%
15 | SPERM MOTILITY%GOBP%GO:0097722 | Details ... | 86 | 0.48 | 1.80 | 0.000 | 0.142 | 0.997 | 4451 | tags=55%, list=29%, signal=77%
16 | SPERM FLAGELLUM ASSEMBLY%GOBP%GO:0120316 | Details ... | 31 | 0.59 | 1.79 | 0.004 | 0.144 | 0.998 | 2798 | tags=52%, list=18%, signal=63%
17 | HEART CONTRACTION%GOBP%GO:0060047 | Details ... | 49 | 0.53 | 1.79 | 0.002 | 0.140 | 0.998 | 2175 | tags=43%, list=14%, signal=50%
18 | CILIUM MOVEMENT%GOBP%GO:0003341 | Details ... | 123 | 0.45 | 1.79 | 0.000 | 0.133 | 0.999 | 3640 | tags=46%, list=24%, signal=60%
19 | FLAGELLATED SPERM MOTILITY%GOBP%GO:0030317 | Details ... | 86 | 0.48 | 1.79 | 0.001 | 0.129 | 0.999 | 4451 | tags=55%, list=29%, signal=77%
20 | PHASE 0 - RAPID DEPOLARISATION%REACTOME%R-HSA-5576892.4 | Details ... | 25 | 0.61 | 1.78 | 0.004 | 0.131 | 0.999 | 2025 | tags=52%, list=13%, signal=60%
```
Why there are olfactory and sperm motility pathway envolved???
```
# Down-reg in control
<html>
1 | HALLMARK_TNFA_SIGNALING_VIA_NFKB%MSIGDBHALLMARK%HALLMARK_TNFA_SIGNALING_VIA_NFKB | Details ... | 119 | -0.70 | -2.82 | 0.000 | 0.000 | 0.000 | 1850 | tags=37%, list=12%, signal=42%
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
2 | PROTEIN SYNTHESIS: VALINE%PATHWHIZ%PW120528 | Details ... | 74 | -0.75 | -2.79 | 0.000 | 0.000 | 0.000 | 3133 | tags=49%, list=20%, signal=61%
3 | PROTEIN SYNTHESIS: LEUCINE%SMPDB%SMP0111873 | Details ... | 74 | -0.75 | -2.79 | 0.000 | 0.000 | 0.000 | 3133 | tags=49%, list=20%, signal=61%
4 | PROTEIN SYNTHESIS: CYSTEINE%PATHWHIZ%PW112918 | Details ... | 74 | -0.75 | -2.79 | 0.000 | 0.000 | 0.000 | 3133 | tags=49%, list=20%, signal=61%
5 | PROTEIN SYNTHESIS: TYROSINE%PATHWHIZ%PW120527 | Details ... | 74 | -0.75 | -2.79 | 0.000 | 0.000 | 0.000 | 3133 | tags=49%, list=20%, signal=61%
6 | PROTEIN SYNTHESIS: GLUTAMINE%SMPDB%SMP0111862 | Details ... | 73 | -0.75 | -2.78 | 0.000 | 0.000 | 0.000 | 3133 | tags=48%, list=20%, signal=60%
7 | PROTEIN SYNTHESIS: TRYPTOPHAN%PATHWHIZ%PW120526 | Details ... | 74 | -0.75 | -2.78 | 0.000 | 0.000 | 0.000 | 3133 | tags=47%, list=20%, signal=59%
8 | PROTEIN SYNTHESIS: HISTIDINE%PATHWHIZ%PW112929 | Details ... | 74 | -0.75 | -2.78 | 0.000 | 0.000 | 0.000 | 3139 | tags=49%, list=20%, signal=61%
9 | PROTEIN SYNTHESIS: SERINE%PATHWHIZ%PW120517 | Details ... | 73 | -0.75 | -2.77 | 0.000 | 0.000 | 0.000 | 3133 | tags=48%, list=20%, signal=60%
10 | PROTEIN SYNTHESIS: ALANINE%PATHWHIZ%PW101384 | Details ... | 74 | -0.75 | -2.77 | 0.000 | 0.000 | 0.000 | 3133 | tags=49%, list=20%, signal=61%
11 | PROTEIN SYNTHESIS: GLUTAMIC ACID%PATHWHIZ%PW112922 | Details ... | 74 | -0.74 | -2.77 | 0.000 | 0.000 | 0.000 | 3133 | tags=47%, list=20%, signal=59%
12 | PROTEIN SYNTHESIS: PROLINE%PATHWHIZ%PW113695 | Details ... | 74 | -0.74 | -2.77 | 0.000 | 0.000 | 0.000 | 3133 | tags=47%, list=20%, signal=59%
13 | PROTEIN SYNTHESIS: ASPARAGINE%SMPDB%SMP0111854 | Details ... | 74 | -0.73 | -2.76 | 0.000 | 0.000 | 0.000 | 3133 | tags=47%, list=20%, signal=59%
14 | EUKARYOTIC TRANSLATION ELONGATION%REACTOME%R-HSA-156842.4 | Details ... | 84 | -0.72 | -2.76 | 0.000 | 0.000 | 0.000 | 3176 | tags=46%, list=21%, signal=58%
15 | PROTEIN SYNTHESIS: GLYCINE%PATHWHIZ%PW112928 | Details ... | 74 | -0.74 | -2.76 | 0.000 | 0.000 | 0.000 | 3133 | tags=47%, list=20%, signal=59%
16 | CAP-DEPENDENT TRANSLATION INITIATION%REACTOME%R-HSA-72737.4 | Details ... | 107 | -0.69 | -2.75 | 0.000 | 0.000 | 0.000 | 3882 | tags=52%, list=25%, signal=70%
17 | PROTEIN SYNTHESIS: THREONINE%PATHWHIZ%PW120525 | Details ... | 74 | -0.73 | -2.75 | 0.000 | 0.000 | 0.000 | 3133 | tags=47%, list=20%, signal=59%
18 | PROTEIN SYNTHESIS: ASPARTIC ACID%SMPDB%SMP0111858 | Details ... | 74 | -0.74 | -2.74 | 0.000 | 0.000 | 0.000 | 3133 | tags=47%, list=20%, signal=59%
19 | PROTEIN SYNTHESIS: ARGININE%SMPDB%SMP0111853 | Details ... | 74 | -0.73 | -2.74 | 0.000 | 0.000 | 0.000 | 3133 | tags=47%, list=20%, signal=59%
20 | PROTEIN SYNTHESIS: ISOLEUCINE%SMPDB%SMP0111872 | Details ... | 74 | -0.74 | -2.74 | 0.000 | 0.000 | 0.000 | 3133 | tags=47%, list=20%, signal=59%
```
Why 18/20 of the top 20 pathway is protein synthesis???

Ok the olfactory pathway in up-regulated list is actually aligned with post-tbi olfactory dysfunction/impairment in literature ([Liu et al, 2023](https://doi-org.myaccess.library.utoronto.ca/10.1016/j.bbi.2023.08.004), [Luca et al, 2023](https://doi.org/10.3389/fneur.2023.1193406), [Xydakis et al, 2015](https://doi.org/10.1212/WNL.0000000000001475), [Langdon et al, 2018](https://doi.org/10.1089/neu.2017.5230)). For the sperm motility, I suspect may result from sample's sex bias. Recall that there exist and only exist two female sample in TBI group.

I further varified if the sperm motility pathway is due to sex biased sample by remove all female `GSM` in assignment #1's cleaning step and re-run whole analysis. The sperm motility pathway still stand out, confirm it's NOT due to sex bias. Surprisingly, there are many literature report cilia dysregulation and decrease of Cerebral Spinal Fluid flow post-tbi ([Xing et al, 2022](https://doi-org.myaccess.library.utoronto.ca/10.3389/fgene.2022.861428), [Xiong et al, 2014](https://doi-org.myaccess.library.utoronto.ca/10.1089/neu.2013.3110), [Gupta et al, 2024](https://doi.org/10.1101/2024.11.19.623875), [Nelles & Hazrati, 2023](https://doi.org/10.3389/fncel.2023.1216420)). Consider the similar morphology and function of sperm's cilia and ependynal cell's cilia, and some cilia assembly pathway identified in addition to sperm motility, it suggest sperm and ependymal may express similar set of gene for cilia's function, thus those sperm motility pathway is actually attributed to ependynal cell's cilia.

For the protein synthesis in down-regulated list, I'm still not sure. The point is this protein synthesis are not specific to any protein family, but globally. Maybe a conpensatory respons to metabolism failure and starving by globally enhance all protein's translation? 

# Cytoscape visualization