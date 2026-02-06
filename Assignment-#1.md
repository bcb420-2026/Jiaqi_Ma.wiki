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
* [GSE209552](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/geo/query/acc.cgi) (Conditions: non-neurological deaths patient, traumatic brain injury)

Among them, both contain raw counts and sufficient amount of repeats. But [GSE256493](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/geo/query/acc.cgi?acc=GSE256493) seem to have too many detailed variable, including various age, location, and disease type of 118 samples that will be challenging to analyze in the scope of this assignment. Thus my final choice is [GSE256493](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/geo/query/acc.cgi?acc=GSE256493).

# Data download