# 1. Objective

1.1 complete Annotation sources assignment

# 2. Estimate duration

3 hours

# 3. Progress

3.1 What sort of data is it? What sort of information does it offer us?

-    [Enrichr](https://doi.org/10.1186/1471-2105-14-128) offers a set of enrichmnent term of six categories: transcription, pathways, ontologies, diseases/drugs, cell types and miscellaneous; It offers mapping of query gene set to enrichment term set with corresponding statistics (e.g., p-value, q-value, rank, odds ratio), and various visualization.

3.2 When and where was it published? Was it published?

-    It's first published on BMC bioinformatics at 2013 ([Chen et al, 2013](https://doi.org/10.1186/1471-2105-14-128)). Then latter a update publication on Nucleic Acids Research at 2016 ([Kuleshov et al, 2016](https://doi-org.myaccess.library.utoronto.ca/10.1093/nar/gkw377))

3.3 Is this annotation set updated regularly or is it a static source?

-    Updated regularly. The latest update is at October 17, 2025, update multiple libraries and tools. The full update log can be found at [Enrichr web platform](https://maayanlab.cloud/Enrichr/#new)

3.4 Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

-    Web platform (https://maayanlab.cloud/Enrichr/)
-    Initial publication (https://doi.org/10.1186/1471-2105-14-128)
-    Update publication (https://doi-org.myaccess.library.utoronto.ca/10.1093/nar/gkw377)

3.5 How is the data formatted and released? Does it exist in some sort of standard file format?

-    On web platform, the returned result can be viewed on webpage interactively grouped into eight categories, Transcription, Pathway, Ontology, Dieases/Drug, Celltypes, Misc, legacy, and Crowd. Each category contain result by referencing differenct libraries. Each reference libraries' result is a 2D matrix, each row is one enrichment term, columes are associated statistics.

-    Enrichr also support [API](https://maayanlab.cloud/Enrichr/help#api) calling. Result are returned as `JSON` object of different struction.

3.6 What identifiers are associated with these annotations?

-    There are many different identifiers depend on different category and libraries. For example, `WIKI pathway`, `Virus-Host PPI P-HIPSTer`, `GO`, `MGI Mammalian Phenotype`, `Human Phenotype Ontology`, etc.

# 4. Link to work script
None