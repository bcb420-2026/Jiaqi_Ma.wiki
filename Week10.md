# 1. Objective

1.1 Complete G:Profiler assignment

1.2 Complete GSEA assignment follow [barder lab's GSEA tutorial](https://baderlab.github.io/CBW_Pathways_2024/gsea-lab.html), but change the input Gene set from Pancreatic Ductal Adenocarcinoma samples to [mesenchymal vs immunoreactive ovarian cancer subtypes](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)

1.3 Complete Assignment #2

# 2. Estimate duration

5 days

# 3. Progress

## 3.1 G:Profiler

3.11 What is the top term returned in each data source?

-    GO:BP: Immune process (GO:002376)
-    Reactome: Immune system (REAC:R-HSA-109581)
-    Wiki pathway: TYROBP causal network in microglia (WP3945)

3.12 How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

-    GO:BP: 2817
-    Reactome: 2085
-    Wiki pathway: 60

3.13 How many genes from our query are found in the above genesets?

-    GO:BP: 291
-    Reactome: 217
-    Wiki pathway: 27

3.14 Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

-    Yes, the top terms changed form general immune response & process to more specific antigen processing and T-cell activation

3.15 Which of the 4 ovarian cancer expression subtypes do you think this list represents?

-    Immunoreactive

3.16 Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

-    GO:0050896
-    GO:0006950
-    GO:0051716
-    GO:0048518

## 3.2 GSEA

3.21 Explain the reasons for using each of the above parameters.

-    maximum geneset size of 200 is to avoid general enriched term (i.e., immune response)
-    minimum geneset size of 15 is to avoid low confidence term that contain small number of gene.

3.22 What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:

-    The top geneset for Mesenchymal is `HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION`
-    The top geneset for Immunoreactive is `HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE`

    3.221 What is its pvalue, ES, NES and FDR associated with it.

-    Mesenchymal: (0, 0.86283517, 2.5677896, 0)
-    Immunoreactive: (0, -0.8528943, -2.8893864, 0)

    3.222 How many genes in its leading edge?

-    Mesenchymal: 85
-    Immunoreactive: 58

    3.223 What is the top gene associated with this geneset.

-    Mesenchymal: FBN1
-    Immunoreactive: GBP4

## 3.3 Assignment #2

-    See [Assignment #2 wiki](https://github.com/bcb420-2026/Jiaqi_Ma/wiki/Assignment-%232)

# 4. Link to work script
None